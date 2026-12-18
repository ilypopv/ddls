# Lesson 1 sources — Data structures, units of analysis, experimental vs. observational design

Collection date: 2026-10-16. All URLs below were opened and read on that date; final URLs after redirects are recorded.

## 1. HL7 FHIR — Overview (R5)

- **URL:** https://www.hl7.org/fhir/overview.html
- **Type:** official interoperability standard documentation
- **Summary:** Defines FHIR Resources as the exchangeable content unit with shared representation (datatypes, XML/JSON), common metadata, and a human-readable narrative part. Documents composition-by-reference, StructureDefinition profiling, and the extension mechanism. Module map spans administration, clinical, medications, diagnostics, workflow, financial, and clinical reasoning.
- **Use in lesson:** Primary source for structured vs. semi-structured vs. unstructured: a FHIR Observation is structured data with coded elements, narrative text is the unstructured part, extensions/attachments are semi-structured. Cite the Resource characteristics list and the narrative-vs-coded distinction.

## 2. DICOM — Standard home page

- **URL:** https://www.dicomstandard.org/
- **Type:** official standards body page
- **Summary:** States DICOM's scope (transmit, store, retrieve, print, process, display imaging information) and its role integrating scanners, PACS, workstations, and printers across vendors. Notes active maintenance and working-group areas (AI, DICOMweb, security).
- **Use in lesson:** Second example for the structure spectrum: imaging objects combine binary pixels (unstructured) with rich metadata headers (structured). Cite the scope sentence when giving the imaging example of mixed structure.

## 3. Cochrane Handbook, Chapter 3 — Defining criteria for including studies (PICO)

- **URL:** https://training.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-03
- **Type:** authoritative methods guide (requested https://training.cochrane.org/handbook/current/chapter-03; final URL after redirect as recorded)
- **Summary:** Specifies that a review question is defined by population, interventions, comparators, outcomes (PICO), with eligibility criteria derived from these elements. Details how to define participant types (disease definition, population/setting, subgroup characteristics at participant vs. study level), intervention variants, and comparisons; stresses pre-specification and grouping plans for synthesis.
- **Use in lesson:** Core source for units of observation vs. analysis and for endpoint/outcome vocabulary: population definition maps to the analysis unit, participant-level vs. study-level characteristics map to observation vs. analysis levels, and outcomes sections map to endpoint definition. Cite §§3.2–3.2.4 for PICO framing and the participant-vs-study-level distinction.

## 4. FDA — E9 Statistical Principles for Clinical Trials (guidance page)

- **URL:** https://www.fda.gov/regulatory-information/search-fda-guidance-documents/e9-statistical-principles-clinical-trials
- **Type:** official regulatory guidance page
- **Summary:** E9 (ICH, September 1998) harmonizes statistical methodology for clinical trials submitted for marketing approval; efficacy/safety demonstration follows Good Clinical Practice with statistics acknowledged as essential. Docket FDA-1997-D-0508, issued by CDER/CBER.
- **Use in lesson:** Canonical experimental-data anchor: randomized trials with prespecified design/analysis as the experimental ideal. Cite when contrasting randomization/blinding/prespecification against observational designs.

## 5. FDA — Real-World Evidence program page

- **URL:** https://www.fda.gov/science-research/science-and-research-special-topics/real-world-evidence
- **Type:** official regulator overview
- **Summary:** Defines RWD (routinely collected EHR, claims, registry, digital-health-technology data) and RWE (clinical evidence on product usage/benefits/risks derived from RWD). Describes the 2018 Framework for evaluating RWE for new indications and post-approval requirements, plus guidance assessing EHR/claims and registry fitness.
- **Use in lesson:** Canonical observational-data anchor: what makes data observational (routine collection, no randomization), its sources, and its regulatory uses. Cite the RWD/RWE definitions and source list when contrasting with the experimental ideal in source 4.

## 6. OHDSI — OMOP Common Data Model documentation

- **URL:** https://ohdsi.github.io/CommonDataModel/
- **Type:** official open-community standard documentation
- **Summary:** OMOP CDM standardizes structure and content of observational data with agreed table/field conventions and centralized vocabularies; supports characterization, population-level effect estimation, and patient-level prediction with tools such as ATLAS, Data Quality Dashboard, and CohortDiagnostics.
- **Use in lesson:** Concrete illustration that observational analysis requires explicit unit/entity choices (person, visit, condition occurrence, drug exposure) enforced by a common model. Cite the CDM purpose and conventions pages for the entity/unit discussion.

## Topic map

| Plan topic / hands-on step | Covering source(s) |
| --- | --- |
| Structured, semi-structured, unstructured data | 1 (FHIR), 2 (DICOM) |
| Units of observation and analysis | 3 (Cochrane PICO), 6 (OMOP entities) |
| Experimental versus observational data | 4 (E9) vs. 5 (RWE) |
| Hands-on: unit-of-analysis definition | 3, 6 |
| Hands-on: proposed data representation | 1, 2, 6 |
| Hands-on: validity risks (confounding by design) | 4, 5 |

## Gaps

- No single fetched source formalizes "unit of observation vs. unit of analysis" as a standalone statistics definition; the mapping is constructed from Cochrane (PICO levels) plus OMOP (entity/table levels). Flag as a partial gap: lesson author should state the course's own one-sentence definitions and cite these two as supporting, not defining, sources.
- Confounding/causal-inference methods depth is intentionally excluded (full observational causal inference is a §11 exclusion for a future course); no methods sources collected beyond the design contrast.
