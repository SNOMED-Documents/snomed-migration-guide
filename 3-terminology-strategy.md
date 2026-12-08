# Terminology Strategy

The first decision that shapes every SNOMED CT migration is how SNOMED CT will be used in clinical workflows - whether clinicians engage with it directly at the point of data entry, or whether it sits behind the scenes, attached to data after the fact. This is the terminology strategy decision.

## The reference-to-primary spectrum

**SNOMED CT as a reference terminology** means that clinicians continue using the familiar search boxes, pick lists, and templates they currently use. SNOMED CT codes are attached automatically - either at entry time via a pre-built mapping table, or applied in bulk to historical records. The clinician does not see SNOMED CT and their workflow does not change.

**SNOMED CT as a primary terminology** means that clinicians engage with SNOMED CT directly. When recording a clinical observation, a clinician types a term into a search box, sees a ranked list of SNOMED CT concepts, and selects the concept that best matches what they have observed. The stored record contains that specific SNOMED CT concept, with no translation layer in between.

{% hint style="info" %}
**A note on terms.** In terminology work, a _reference terminology_ is a formal, concept-based terminology - such as SNOMED CT - that the terms users see (an _interface terminology_) are mapped to. This guide uses "SNOMED CT as a reference terminology" in that sense: SNOMED CT sits behind the terms clinicians use, rather than being presented to them directly.
{% endhint %}

Most organisations sit somewhere between these two ends, and the right position varies by workflow. Different clinical processes within the same organisation often sit at different points on the spectrum - and that position can shift over time as clinical confidence and tooling mature.

## How SNOMED CT operates as a reference terminology

In a migration context, two reference-terminology mechanisms account for most of the practical work.

**Interface terminology binding.** Each clinician-facing term is pre-mapped to a SNOMED CT concept in a binding table embedded in the clinical system. When a clinician picks a familiar term, the corresponding SNOMED CT concept is stored automatically. The binding is authored in advance by a terminology team and expressed as a configuration table or a FHIR ValueSet. No real-time terminology lookup is involved.

**Batch mapping.** Historical records are converted from legacy code systems to SNOMED CT in bulk. The same kind of pre-built mapping applied in interface binding is applied systematically across a body of existing data. The result is that historical records carry SNOMED CT codes without any change to the system clinicians use.

Four further reference-terminology patterns apply in specific contexts:

* **At-exchange translation.** Local codes are converted to SNOMED CT only when data leaves the system - for exchange with partner organisations, national reporting, or FHIR APIs. The system continues to store local codes internally.
* **Decision support.** SNOMED CT's hierarchy defines which patients trigger alerts and order sets. A drug-allergy alert based on SNOMED CT hierarchy fires for all relevant descendants of the allergen concept, not just the codes explicitly listed.
* **Analytics and reporting.** SNOMED CT concepts are used to query and group data from mixed coding systems, enabling consistent population-level analysis.
* **Cross-map hub.** SNOMED CT bridges between two other code systems - for example, local or national codes are mapped to SNOMED CT, and SNOMED International's SNOMED CT to ICD-10 map is then used to derive ICD-10 codes for statistics or billing. Each source system needs only one map, to SNOMED CT, rather than a separate map to every other code system.

These patterns differ in where SNOMED CT is held. With at-exchange translation, SNOMED CT is added only to data leaving the system, so it cannot drive decision support, analytics or search inside the system. Those uses need SNOMED CT codes stored with the record, or looked up at run time, within the system itself.

### What reference terminology delivers - and what it does not

Reference terminology enables SNOMED CT-coded exchange, standards-based interoperability, analytics, and decision support without requiring clinicians to change how they work. The limitation is that coding granularity is constrained by the map: clinicians cannot record a more specific SNOMED CT concept than the map provides, and mapping errors produce silent coding errors in clinical data.

Where a local catalogue stays in operational use and is mapped to SNOMED CT, the same map can code both new and historical records. SNOMED CT is then used mainly for secondary use and decision support - see [A special case: a local catalogue that stays in use](4.1-looking-forward-and-looking-back.md#a-special-case-a-local-catalogue-that-stays-in-use).

Reference terminology also requires ongoing maintenance. Maps age - the SNOMED CT International Edition is released every month (national extensions may follow their own cycle, often twice a year), legacy code systems evolve independently, and value sets added after the map was authored are not covered. Map governance is as important as map creation.

### What it means for your data

Three things determine how useful reference-terminology data will be, and each should be decided before the first map is applied.

**Keep the original code alongside the SNOMED CT code.** Store the local code and term together with the SNOMED CT concept it was mapped to, rather than replacing one with the other. The original shows what the clinician actually recorded, carries stronger medico-legal standing, and is what allows records to be re-mapped when a map error is found or the map improves. See also [data storage](4.1-looking-forward-and-looking-back.md#looking-forward-ready-for-snomed-ct-from-now-on) under looking forward.

**Expect maps that are not one-to-one.** A local term does not always have a single exact SNOMED CT equivalent, and each situation has a different effect on the data:

| Map situation | What is stored | Effect |
| --- | --- | --- |
| Exact match | The equivalent SNOMED CT concept | The SNOMED CT code carries the full meaning of the local term |
| Broader match only | A more general SNOMED CT concept | Detail is lost: a query or alert that depends on the more specific meaning will miss the record |
| Several possible matches | One concept, chosen by a rule or by a reviewer | The choice needs a documented rule, or the same local term will be coded inconsistently |
| No match | No SNOMED CT code | The record is invisible to SNOMED CT-based queries, decision support and exchange - track these and request new content where needed |

**Record how each code arrived.** In the stored data, a code a clinician chose and a code added through a map look the same. Recording which is which - for example with FHIR's `Coding.userSelected` flag, or provenance that names the map and its version - lets analysts and decision support judge how far to rely on each code, and makes it possible to find and correct the records affected by a map error.

## How SNOMED CT operates as a primary terminology

When SNOMED CT is used as a primary terminology, the clinical workflow centres on SNOMED CT concept search and selection. Clinicians develop SNOMED CT fluency over time. The stored record carries the exact concept the clinician selected, with no mapping layer.

This delivers higher clinical granularity - the difference between _chest pain_ and _unstable angina_ is recorded, not lost. It enables more precise decision support, richer semantic search, and data that is directly usable by AI tools without pre-processing. The trade-off is that it requires clinical training, change management, and typically a longer path to go-live than reference terminology.

## Choosing the right position for each workflow

The strategic question is not "reference or primary for our whole organisation?" It is "which workflows benefit most from the granularity and precision of primary terminology, and which workflows are better served by the stability and lower change-management cost of reference terminology?" The answer is different for different workflows and will likely evolve over the life of the implementation.

A typical pattern in a mid-sized general hospital: problem lists and allergy capture at primary terminology (where clinical specificity directly affects decision support quality); medications at reference terminology (where clinicians use familiar drug pickers and SNOMED CT codes are added in the background); encounter diagnoses at reference terminology in the coding workflow with downstream mapping to ICD-10 for billing.

<figure><img src=".gitbook/assets/terminology-strategy-spectrum.png" alt="A spectrum from SNOMED CT as a reference terminology to SNOMED CT as a primary terminology, with medications and encounter diagnoses towards the reference end and problem lists and allergies at the primary end"><figcaption><p>Not one size fits all: the position on the reference-to-primary spectrum is chosen for each use case, and implementations vary from one use case to another. This example uses the mid-sized general hospital described above. With SNOMED CT as a reference terminology, clinicians keep their familiar terms and pick lists, and SNOMED CT codes are attached behind the scenes through maps: here, medications (a familiar drug picker) and encounter diagnoses (a familiar diagnosis list, with the SNOMED CT code then mapped on to ICD-10 for billing). With SNOMED CT as a primary terminology, clinicians search for and select SNOMED CT concepts directly: here, problem lists and allergies, where clinical specificity drives decision support. Most organisations use both, and a workflow can move towards primary over time as clinical confidence and tooling mature.</p></figcaption></figure>






<a href="https://docs.google.com/forms/d/e/1FAIpQLScTmbZIf0UEQwYDkY27EEWBkaiYkHSbR0_9DmFrMLXoQLyL7Q/viewform?usp=pp_url&entry.1767247133=Migration+Guide&entry.670899847=Terminology%20Strategy" class="button primary">Provide Feedback</a>
