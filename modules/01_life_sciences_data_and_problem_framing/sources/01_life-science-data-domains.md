# Lesson 1 sources — Life-science data domains

Collection date: 2026-10-16. All URLs below were opened and read on that date; final URLs after redirects are recorded.

## 1. EMA — ICH E9 statistical principles for clinical trials (guideline page, links E9 and E9(R1) addendum)

- **URL:** https://www.ema.europa.eu/en/ich-e9-statistical-principles-clinical-trials-scientific-guideline
- **Type:** official regulatory guideline index
- **Summary:** EMA landing page for ICH E9 (CPMP/ICH/363/96, effective 1998) and the E9(R1) addendum on estimands and sensitivity analysis (EMA/CHMP/ICH/436221/2017, effective 2020). It states that E9 covers design, conduct, analysis and evaluation of trials of an investigational product, and that the addendum adds a structured framework aligning planning, design, conduct, analysis and interpretation around a precisely defined estimand, with sensitivity analysis exploring robustness of the main analysis. Links to full PDFs are provided.
- **Use in lesson:** Enables the "Clinical trials" domain topic: trial phases/design context, what a trial is for (efficacy/safety demonstration), and the plan's "endpoints" and "estimands" vocabulary at awareness level. Cite the page's description of E9 scope and the addendum's purpose (estimand + sensitivity analysis); do not teach formal implementation (excluded by course plan §11).

## 2. FDA — E9 Statistical Principles for Clinical Trials (guidance page)

- **URL:** https://www.fda.gov/regulatory-information/search-fda-guidance-documents/e9-statistical-principles-clinical-trials
- **Type:** official regulatory guidance page
- **Summary:** FDA guidance page for ICH E9 (September 1998, docket FDA-1997-D-0508), issued by CDER/CBER. It states that efficacy and safety should be demonstrated by trials following Good Clinical Practice, and that the guidance harmonizes statistical methodology principles for marketing applications across regions. Identifies statistics as essential to trial design and analysis.
- **Use in lesson:** Supports the "Clinical trials" domain and the experimental-data framing: randomized trials as the canonical experimental design, with harmonized statistical principles. Cite for the role of statistics in trial design/analysis and for pointing learners to the authoritative source without reproducing submission detail.

## 3. CDISC — CDASH standard page

- **URL:** https://www.cdisc.org/standards/foundational/cdash
- **Type:** official standards documentation
- **Summary:** Describes the Clinical Data Acquisition Standards Harmonization (CDASH) model and implementation guides (CDASHIG v2.x, cumulative and backward compatible). Key point: CDASH standardizes data collection across studies/sponsors using the same observation classes and domains as SDTMIG, so collection formats provide traceability into SDTM tabulations. Page lists versions, the eCRF portal of annotated forms, and guiding principles (shared domains, traceable variable names, shared terminology).
- **Use in lesson:** Enables "Clinical trials" data-structure awareness (collection → tabulation traceability) and the structured-data topic. Cite the principle that collection uses SDTMIG domains to build in traceability; keep to awareness level since formal CDISC certification is excluded (§11).

## 4. OHDSI — OMOP Common Data Model documentation

- **URL:** https://ohdsi.github.io/CommonDataModel/
- **Type:** official open-community standard documentation
- **Summary:** Home of the OMOP CDM, an open community standard for structuring the content of observational data to enable reliable evidence generation. Documents CDM versions (current v5.5 at collection), table/field conventions, the central role of standardized vocabularies (via ATHENA), and the tooling ecosystem (Data Quality Dashboard, Achilles, ATLAS, WhiteRabbit/Rabbit-in-a-Hat, CohortDiagnostics). Content under CC BY-SA 4.0.
- **Use in lesson:** Core source for the "Observational healthcare data" domain: what observational data looks like standardized, why vocabularies matter, and which conventions/tables exist. Cite the CDM purpose statement and the conventions/vocabulary sections when contrasting observational vs. trial data.

## 5. FDA — Real-World Evidence program page

- **URL:** https://www.fda.gov/science-research/science-and-research-special-topics/real-world-evidence
- **Type:** official regulator overview
- **Summary:** Defines real-world data (RWD) as routinely collected health-status/delivery data from EHRs, claims, registries, and digital health technologies, and real-world evidence (RWE) as clinical evidence on usage/benefits/risks derived from RWD analysis. Summarizes the 21st Century Cures Act mandate, the 2018 RWE Framework, and guidance on EHR/claims data, registries, and non-interventional studies.
- **Use in lesson:** Enables "Observational healthcare data" and the experimental-vs-observational contrast: definitions of RWD/RWE, example sources (EHR, claims, registries), and the regulatory framing. Cite the RWD/RWE definitions verbatim when defining observational data.

## 6. EBI — ChEMBL database

- **URL:** https://www.ebi.ac.uk/chembl/
- **Type:** official database documentation
- **Summary:** ChEMBL is a manually curated database of bioactive, drug-like molecules bringing together chemical, bioactivity and genomic data to translate genomic information into new drugs. Provided under CC BY-SA 3.0; cites the 2023 NAR database paper (Zdrazil et al., doi:10.1093/nar/gkad1004) and the web-services paper. Links to schema, FAQs, and associated resources (UniChem, SureChEMBL, ChEMBL-NTD).
- **Use in lesson:** Core source for the "Chemistry and bioactivity" domain: what a bioactivity record contains (compound + target + measured activity), curation model, and license. Cite for chemical data-structure examples (compound/activity tables) in the hands-on chemical example.

## 7. RDKit — Getting Started with the RDKit in Python

- **URL:** https://www.rdkit.org/docs/GettingStartedInPython.html
- **Type:** official open-source tool documentation
- **Summary:** Introductory docs for the RDKit cheminformatics toolkit: reading molecules from SMILES/Mol/SDF via suppliers, canonical SMILES generation, 2D/3D coordinate handling, substructure search with SMARTS, and writing sets of molecules. Emphasizes supplier patterns (including context managers and None-checks) and canonical representations.
- **Use in lesson:** Supports the chemistry-domain example: how chemical structures become computable rows (SMILES → mol object → descriptors/fingerprints downstream). Cite supplier/None-check practice and canonical SMILES as the entity-identity basis. Non-standard for the course toolset (flag as chemistry-specific, used only for the chemical example).

## 8. NHGRI — The Human Genome Project

- **URL:** https://www.genome.gov/human-genome-project
- **Type:** official institute overview
- **Summary:** Overview of the Human Genome Project (1990–2003): first human genome sequence as the signature accomplishment, accelerating biology and medicine. Links to fact sheets, timelines, and oral histories. Establishes the genome as the complete set of DNA and sequencing as the foundational high-throughput readout.
- **Use in lesson:** Enables the "Genomics and omics" domain at survey level only: what a genome is, why sequencing output is high-dimensional, and why detailed GWAS/imputation/PRS methods are out of scope (§11 exclusion). Cite for one-paragraph domain context, not methods.

## 9. NCBI — About PubMed

- **URL:** https://pubmed.ncbi.nlm.nih.gov/about/
- **Type:** official database documentation
- **Summary:** PubMed is a free biomedical/literature search resource with 40M+ citations/abstracts (no full text; links out to publishers/PMC). Content: MEDLINE (MeSH-indexed, curated metadata) as the largest component, plus PMC and Bookshelf citations. Maintained by NCBI/NLM since 1996.
- **Use in lesson:** Core source for the "Biomedical text" domain: what a literature record is (citation + abstract + MeSH/metadata), corpus scale, and the retrieval framing (search over citations). Cite the MEDLINE/MeSH indexing point when introducing text as semi-structured retrievable data.

## 10. DICOM — Standard home page

- **URL:** https://www.dicomstandard.org/
- **Type:** official standards body page
- **Summary:** DICOM is the international standard to transmit, store, retrieve, print, process and display medical imaging information, integrating acquisition devices, PACS, workstations and printers across manufacturers. The standard is free to download; actively maintained working groups cover areas including AI/DICOMweb/security.
- **Use in lesson:** Enables the "Imaging" domain at survey level only: what an imaging record is (pixels + metadata + workflow objects) and why interoperability needs a standard. Cite for one-paragraph context; imaging/digital-pathology modeling is excluded (§11), so no analysis methods are drawn from here.

## 11. HL7 FHIR — Overview (R5)

- **URL:** https://www.hl7.org/fhir/overview.html
- **Type:** official interoperability standard documentation
- **Summary:** Overview of FHIR R5: the basic building block is a Resource (e.g., Patient, Observation, DiagnosticReport) with common representation (XML/JSON), metadata, and human-readable narrative; modeling composes resources via references with StructureDefinition profiles and an extension mechanism. Covers the module map (foundation through clinical/medications/diagnostics/workflow) and implementation entry points.
- **Use in lesson:** Supports structured/semi-structured healthcare data and entity framing (patients, observations, reports as resources with references). Cite the Resource definition and composition-by-reference pattern when contrasting relational tables vs. nested clinical documents.

## Topic map

| Plan topic / hands-on step | Covering source(s) |
| --- | --- |
| Clinical trials domain | 1 (EMA E9/E9(R1)), 2 (FDA E9), 3 (CDASH) |
| Observational healthcare data domain | 4 (OMOP CDM), 5 (FDA RWE) |
| Chemistry and bioactivity domain | 6 (ChEMBL), 7 (RDKit) |
| Genomics and omics domain (survey only) | 8 (HGP) |
| Biomedical text domain | 9 (PubMed) |
| Imaging domain (survey only) | 10 (DICOM) |
| Structured / semi-structured / unstructured data | 11 (FHIR), 10 (DICOM), 9 (PubMed) |
| Hands-on: proposed data representation (clinical/chemical/text examples) | 3, 4, 6, 9, 11 |
| Hands-on: problem statement (domain context) | 1, 4, 5, 6, 9 |
| Scope exclusions respected | 8, 10 (survey-only; no deep methods) |

## Gaps

- No adequate citable source found for regulated-data handling specifics beyond awareness (HIPAA de-identification guidance pages returned HTTP 403 to the fetch tool and are excluded rather than listed unchecked). Privacy/de-identification depth is covered in file 05 only via GDPR; list HIPAA specifics as a gap.
- Genomics and imaging intentionally have survey-level coverage only; per §11 no sources were collected for GWAS, imputation, PRS, protein modeling, or digital pathology.
