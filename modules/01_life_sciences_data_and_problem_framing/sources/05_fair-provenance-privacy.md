# Lesson 1 sources — FAIR, provenance, privacy, regulated-data awareness

Collection date: 2026-10-16. All URLs below were opened and read on that date; final URLs after redirects are recorded.

## 1. Wilkinson et al. 2016 — The FAIR Guiding Principles (Scientific Data)

- **URL:** https://www.nature.com/articles/sdata201618
- **Type:** peer-reviewed foundational paper (open access, full text verified)
- **Summary:** Original FAIR publication: Findable, Accessible, Interoperable, Reusable as machine- and human-actionable guidelines for data and for the algorithms/tools/workflows that produced it. Details 15 sub-principles (F1–F4 persistent identifiers/metadata/indexing; A1–A2 retrievability/authentication/metadata persistence; I1–I3 shared languages/vocabularies/qualified references; R1–R1.3 rich attributes/licensing/provenance/community standards). Notes sensitive-data pattern: rich public metadata with controlled data access still counts as FAIR.
- **Use in lesson:** Definitive source for "FAIR principles": quote the four foundations and the machine-actionability rationale. Cite Box 2 sub-principles and the sensitive-data paragraph for the regulated-data bridge.

## 2. GO FAIR Foundation — FAIR Principles reference

- **URL:** https://www.go-fair.org/fair-principles/
- **Type:** authoritative community reference (final URL after redirect: https://www.gofair.foundation/fair-principles/)
- **Summary:** Lists each FAIR sub-principle with community interpretations (F1 identifiers through R1.3 community standards), plus a machine-actionable ontology encoding. Frames FAIRification as improving findability/accessibility/interoperability/reusability of digital resources for humans and computers.
- **Use in lesson:** Companion quick-reference to source 1 for the lesson's FAIR checklist/table. Cite individual sub-principle wordings (e.g., A1.2 authentication, R1.1 license, R1.2 provenance).

## 3. W3C — PROV-O: The PROV Ontology (Recommendation 2013)

- **URL:** https://www.w3.org/TR/prov-o/
- **Type:** official standards recommendation (full text verified)
- **Summary:** OWL2 encoding of the PROV data model for provenance interchange: core classes Entity/Activity/Agent with relations (wasGeneratedBy, wasDerivedFrom, wasAttributedTo, used, wasAssociatedWith, actedOnBehalfOf), expanded terms (collections, plans, locations, revision/quotation), and qualified-influence patterns for elaborated attribution. Positions PROV-O as both directly usable and a reference model for domain ontologies.
- **Use in lesson:** Authoritative source for "provenance": entity/activity/agent vocabulary and the wasGeneratedBy/used/attribution relations. Cite the Starting Point terms (§3.1) for the lesson's provenance-column concept (what/when/who derived each value).

## 4. GDPR full text — gdpr-info.eu

- **URL:** https://gdpr-info.eu/
- **Type:** regulatory text reference (Regulation (EU) 2016/679, applicable May 2018)
- **Summary:** Complete GDPR chapter/article index with recitals: Chapter 2 principles (Art. 5–6 lawfulness), Art. 9 special-category (health/genetic/biometric) data with heightened conditions, Art. 25 data protection by design/default, Art. 35 impact assessments, Chapter 5 transfer rules, Art. 89 research safeguards/derogations.
- **Use in lesson:** Enables "privacy and regulated-data awareness" for EU data: health data as special-category, design-by-default obligations, and research-use safeguards. Cite Art. 9 (special categories), Art. 25 (by design/default), Art. 89 (research) at awareness level; no compliance advice.

## Topic map

| Plan topic / hands-on step | Covering source(s) |
| --- | --- |
| FAIR principles | 1 (foundations), 2 (sub-principle reference) |
| Provenance | 3 (PROV-O vocabulary) |
| Privacy | 4 (GDPR health-data rules) |
| Regulated-data awareness | 1 (sensitive-data FAIR pattern), 4 (research safeguards) |
| Multimodal data and entity alignment (identifier substrate) | 1 (F1 identifiers), 2 (F1–F3) |
| Hands-on: leakage, privacy, validity risks (privacy subset) | 4, 1 |

## Gaps

- HIPAA de-identification: the HHS guidance pages returned HTTP 403 to the fetch tool and relevant NCBI Bookshelf pages required browser checks, so no HIPAA source is listed (excluded as unverifiable rather than cited unchecked). Lesson should note US de-identification (Safe Harbor/expert determination) as awareness-only without a citation, or the coverage pass can supply a verified alternative.
- No verified source for hands-on provenance implementation (audit columns, logging patterns); that implementation depth belongs to Lessons 2–3.
