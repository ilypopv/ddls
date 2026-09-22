---
title: Clinical-Trial Data Foundations
estimated_duration: "~3.5 hours"
prerequisites:
  - "Lesson 3: Analysis-Ready Data Engineering"
  - "Lesson 7: Biomedical LLM Agent Pipelines"
domain_focus: Clinical-trial data standards and transformation
---

# Lesson 8: Clinical-Trial Data Foundations

## Learning Objectives

- Describe how trial phases, protocols, arms, visits, and endpoints organize clinical-trial data.
- Explain the purpose and structure of SDTM and ADaM.
- Transform SDTM-like source domains into an ADaM-like subject-level analysis dataset with correct derived variables.
- Apply controlled terminology, unit, and date-handling rules consistently across domains.
- Produce a traceability record and a data-quality report for a derived analysis dataset.

## Prerequisites

- Completion of Lesson 3
- Completion of Lesson 7

## Theoretical Foundations

### Trial Phases and Study Designs

_Placeholder: define common trial phases and design types at an orientation level._

### Protocols, Arms, Visits, Treatments, and Endpoints

_Placeholder: define each term precisely, as they recur throughout Lessons 8 and 9._

### Subjects and Analysis Populations

_Placeholder: introduce the concept of an analysis population, expanded further in Lesson 9._

### Electronic Data Capture and Laboratory Data

_Placeholder: describe how trial data originates and is initially structured._

### Source Data Formats

_Placeholder: describe CSV, SAS transport, and related source-level file formats and their practical handling considerations._

### Overview of CDISC

_Placeholder: introduce the Clinical Data Interchange Standards Consortium (CDISC) and the role of standardized source-level and analysis-level data models in trial data._

### SDTM Purpose and Structure

_Placeholder: introduce the Study Data Tabulation Model (SDTM) as the standard for organizing source-level trial data._

### Selected SDTM Domains

_Placeholder: introduce representative SDTM-like source domains used in this course's exercises: Demographics, Disposition, Exposure, Adverse Events, Laboratory Tests, and Vital Signs._

### ADaM Purpose and Structure

_Placeholder: introduce the Analysis Data Model (ADaM) as the standard for organizing analysis-ready trial data derived from SDTM-like domains._

### Subject-Level and Analysis Datasets

_Placeholder: introduce subject-level and analysis-ready ADaM-like datasets derived from SDTM-like source domains._

### Controlled Terminology

_Placeholder: define controlled terminology and why consistent coding matters for downstream analysis._

### Dates, Study Days, Partial Dates, and Visit Windows

_Placeholder: cover study-relative date derivation and the handling of partial dates and visit windows._

### Baseline and Change-from-Baseline Definitions

_Placeholder: define baseline precisely and the common pitfalls in computing change from baseline._

### Units and Reference Ranges

_Placeholder: cover unit harmonization and reference-range interpretation for laboratory data._

### Source-to-Analysis Traceability

_Placeholder: define traceability and why every derived value should be traceable to its source._

### Data-Quality Rules

_Placeholder: define the categories of quality rules applied to clinical-trial data._

### De-identification and PHI Awareness

_Placeholder: cover de-identification principles and awareness of protected health information, connecting to Lesson 1's privacy discussion._

### Relationship Between Clinical-Trial Standards and OMOP

_Placeholder: describe conceptually how CDISC-based clinical-trial standards relate to the OMOP common data model, at an awareness level only._

## Practical / Code Implementation

_Placeholder: show a poor-practice transformation (implicit joins across SDTM-like domains, unvalidated dates, inconsistent terminology) alongside an improved-practice transformation into a validated ADaM-like subject-level analysis table, per the style guide's code conventions._

## Real-World Life Sciences Case Study

_Placeholder: a scenario where an incorrectly derived baseline value propagated into a downstream analysis, and the traceability check that would have caught it._

## Summary & Exercises

### Summary Checklist

- [ ] I can describe the relationship between SDTM-like source domains and an ADaM-like analysis dataset.
- [ ] I can derive a study-relative date and a baseline value correctly.
- [ ] I can apply a controlled-terminology check across two domains.
- [ ] I can produce a traceability record linking a derived value to its source.

### Exercises

_Placeholder: learners transform synthetic SDTM-like domains into an ADaM-like subject-level analysis dataset, including loading source domains, validating subject and visit relationships, deriving treatment and population flags, calculating study-relative dates, deriving baseline variables, applying terminology and unit checks, producing a traceability record, and generating a data-quality report._

### Scope Boundary

This lesson provides practical standards awareness, not formal CDISC implementation or regulatory-submission training.

### Knowledge Check

_Placeholder: 2-4 multiple-choice / true-false questions, each followed by a short rationale._
