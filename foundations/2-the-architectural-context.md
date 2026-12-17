# The Architectural Context

SNOMED CT is a clinical terminology. It defines the meaning of clinical information. The information standards, messaging protocols, and infrastructure surrounding it can take several forms - and the same SNOMED CT codes work inside all of them.

Understanding the architectural context matters for migration planning because it determines which standards a migration plan must address. Most real organisations run more than one architecture simultaneously.

{% hint style="info" %}
This page gives a brief introduction to each architecture and focuses on what it means for a migration. For how SNOMED CT is bound into information models in general - and openEHR and HL7 FHIR in detail - see [SNOMED CT and Information Models](https://app.gitbook.com/o/h8Z6qGxuQrzM9vbx5bPT/s/7ByEctonJjD6g7EI5HYU/).
{% endhint %}

## FHIR

HL7 FHIR (Fast Healthcare Interoperability Resources) is the most prominent modern interoperability standard, and most national digital-health programmes have published FHIR implementation guides as their recommended or mandated exchange format - for example US Core, NHS England's FHIR profiles, the Australian Digital Health Agency's guides and Canada Health Infoway's specifications. Open-source servers (HAPI, Firely) and managed cloud services make the FHIR stack relatively inexpensive to deploy.

FHIR is the interoperability layer: it defines what clinical data looks like when it moves between systems, not necessarily how it is stored inside them. SNOMED CT appears in FHIR resources as codes identified by `http://snomed.info/sct`, constrained by value sets and translated from legacy codes with `ConceptMap` resources. See [HL7 FHIR](https://app.gitbook.com/s/7ByEctonJjD6g7EI5HYU/information-model-examples/5.-hl7-fhir) and [HL7 FHIR in Practice](https://app.gitbook.com/s/7ByEctonJjD6g7EI5HYU/information-model-examples/5.-hl7-fhir/hl7-fhir-in-practice) in _SNOMED CT and Information Models_.

**Migration implications.** A migration plan needs to pin a FHIR version (R4 remains the baseline most national implementation guides target) and validate every converted resource against the applicable implementation guide's required SNOMED CT bindings, not just against base FHIR. Legacy-to-SNOMED CT translation is usually expressed as a `ConceptMap`, so that mapping decisions are inspectable and testable rather than buried in ETL code. Because SNOMED CT itself changes regularly - the International Edition is released every month, and national extensions may follow their own cycle, often twice a year - resources should reference a specific edition and version (via the module and version parameters in the code system URI) so that a record converted today remains correctly interpretable after later SNOMED CT releases.

**Specification:** [HL7 FHIR](https://www.hl7.org/fhir/) · [Using SNOMED CT with FHIR](https://www.hl7.org/fhir/snomedct.html)

## openEHR

openEHR is an open specification for storing electronic health records, built on reusable clinical models: Archetypes, which define clinical concepts such as a blood pressure measurement, combined into Templates for specific use cases. SNOMED CT is bound into these models as the terminology layer. openEHR has national deployments in Slovenia and Norway, and adoption in parts of the UK NHS, Spain, Australia and Asia.

A common mature pattern pairs openEHR for clinical persistence and modelling with FHIR for exchange, both bound to the same SNOMED CT edition through the same terminology infrastructure - they are complementary, not competing. See [openEHR](https://app.gitbook.com/s/7ByEctonJjD6g7EI5HYU/information-model-examples/4.-openehr), [openEHR in Practice](https://app.gitbook.com/s/7ByEctonJjD6g7EI5HYU/information-model-examples/4.-openehr/openehr-in-practice) and [openEHR and FHIR Together](https://app.gitbook.com/s/7ByEctonJjD6g7EI5HYU/information-model-examples/openehr-and-fhir-together) in _SNOMED CT and Information Models_.

**Migration implications.** A migration onto openEHR involves two largely independent decisions: which Archetypes and Templates to adopt (reusing internationally published ones from the Clinical Knowledge Manager (CKM) where possible, rather than authoring local equivalents), and which SNOMED CT bindings to apply at each coded node. Keeping the binding layer separate - typically managed through a terminology server - means SNOMED CT content updates do not require Template or software changes, but it also means binding governance needs its own review cycle aligned to the SNOMED CT releases the organisation adopts.

**Specification:** [openEHR specifications](https://specifications.openehr.org/) · [Clinical Knowledge Manager](https://ckm.openehr.org/)

## HL7 V2

HL7 V2 has been deployed in clinical systems since the late 1980s and still carries the majority of hospital interface messages worldwide. Integration engines routing V2 messages have decades of operational maturity. For most established organisations doing a SNOMED CT migration, V2 interfaces will coexist with newer FHIR infrastructure rather than being replaced by it.

V2 carries SNOMED CT natively in its CWE (Coded with Exceptions) and CE (Coded Element) data types. A SNOMED CT code in a V2 message looks like: `233604007^Pneumonia^SCT` - the concept ID, the display text, and the code-system identifier, separated by carets in a single field. Many integration engines already support terminology lookups at message-creation time, making it feasible to add SNOMED CT to outbound V2 messages without rearchitecting the interface layer.

**Migration implications.** Adding SNOMED CT to V2 traffic is usually an integration-engine change rather than a source-system change: the engine calls the terminology server or mapping table when constructing the outbound message and populates the CWE/CE field's SNOMED CT triplet alongside - not instead of - the existing local code, using the data type's alternate-coding components. This lets receiving systems that only understand local codes keep working unchanged during the transition, while systems that can consume SNOMED CT pick it up from the same message. `SCT` is a registered value in V2's external code system table (HL7 Table 0396), which is what makes this coexistence standards-conformant rather than a local convention.

**Specification:** [HL7 V2](https://www.hl7.org/implement/standards/product_brief.cfm?product_id=185)

## Other standards

**HL7 CDA** carries SNOMED CT in clinical documents - discharge summaries, referral letters, consultation notes - and remains widely used for cross-organisational document exchange. In the US C-CDA implementation, templates such as the Problem Observation require a SNOMED CT code as the primary coding, with an ICD-10 translation held alongside for billing - so a migration producing C-CDA documents needs the same legacy-to-SNOMED CT mapping used elsewhere in the migration, applied consistently at the document layer. Specification: [HL7 CDA](https://www.hl7.org/implement/standards/product_brief.cfm?product_id=7).

**DICOM** carries SNOMED CT for findings, procedures, anatomic regions, and structured reports in radiology and pathology, identified by the Coding Scheme Designator `SCT` in DICOM Structured Report (SR) content items. This matters for migrations that touch imaging or pathology systems: bringing radiology reports into a SNOMED CT-coded clinical record means mapping the DICOM SR coded entries into the same SNOMED CT edition used elsewhere, rather than treating imaging as a separate coding silo. Specification: [DICOM Standard](https://www.dicomstandard.org/).

**OMOP CDM** (Observational Medical Outcomes Partnership Common Data Model) uses SNOMED CT as its standard vocabulary for the Condition domain, and analytics-oriented migrations map source codes into OMOP standard concepts using OHDSI tooling - Usagi for candidate mapping, Athena for browsing the standardised vocabularies. Because the OMOP mapping and a clinical-system SNOMED CT mapping are produced independently, a migration that feeds both an operational EHR and a research/analytics platform should reconcile the two mappings rather than assume they agree. Specification: [OMOP Common Data Model](https://ohdsi.github.io/CommonDataModel/) · [Athena vocabulary browser](https://athena.ohdsi.org/).

**ISO 13606** is an ISO standard for EHR communication that is conceptually similar to openEHR - it uses the same Archetype-based approach and the same style of external terminology binding to SNOMED CT - and is used in some national programmes, often alongside or as a precursor to an openEHR deployment. Specification: [ISO 13606-1:2019](https://www.iso.org/standard/67868.html).

Real organisations typically run combinations of these alongside FHIR and V2. SNOMED CT is the shared terminology layer that gives coherent clinical meaning across all of them - the concept for _myocardial infarction_ is the same concept whether it arrives in a FHIR `Condition`, an openEHR-persisted Archetype, a V2 message, or a DICOM structured report, which is precisely what allows a migration to treat these as one clinical record rather than as separate, unreconciled systems.

<figure><img src="../.gitbook/assets/architectural-context.png" alt="FHIR, openEHR, HL7 V2, HL7 CDA, DICOM and OMOP CDM all draw on SNOMED CT as a shared terminology layer, supported by a terminology server or mapping tables"><figcaption><p>SNOMED CT as the shared terminology layer across the architectures described on this page. Each standard carries SNOMED CT in its own way - a FHIR CodeableConcept with the system http://snomed.info/sct, term bindings in openEHR archetypes, a V2 CWE field with the code system SCT, coded entries in CDA documents, DICOM structured reports with the coding scheme SCT, and OMOP's standard vocabulary for conditions - but the concept is the same in all of them. A terminology server or mapping tables (see Terminology Infrastructure) provide the lookup, value set expansion, code validation and translation from legacy codes that each of them relies on.</p></figcaption></figure>

For guidance on terminology servers and on running SNOMED CT without one, see [Terminology Infrastructure](2.1-terminology-infrastructure.md).

<a href="https://docs.google.com/forms/d/e/1FAIpQLScTmbZIf0UEQwYDkY27EEWBkaiYkHSbR0_9DmFrMLXoQLyL7Q/viewform?usp=pp_url&#x26;entry.1767247133=Migration+Guide&#x26;entry.670899847=The%20Architectural%20Context" class="button primary">Provide Feedback</a>
