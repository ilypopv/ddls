# Data-Driven Life Sciences

## Final Program Plan

A self-paced training program that gives practicing bioinformatics and cheminformatics engineers practical foundations in data analysis, statistics, machine learning, data engineering, and reproducible research.

Clinical-trial data is the primary applied domain. Chemical and biomedical-text examples provide additional perspectives without requiring deep specialization in genetics, protein modeling, or advanced molecular modeling.

## 1. Program overview

- **Format:** Self-paced
- **Length:** 10 lessons
- **Estimated effort:** 30–35 hours
- **Typical lesson duration:** 2.5–3.5 hours
- **Primary language:** Python
- **Delivery:** Presentation materials, guided notebooks, exercises, quizzes, and a capstone
- **Primary application:** Clinical-trial data engineering and analysis
- **Secondary applications:** Cheminformatics and biomedical literature
- **Level:** Intermediate technical course with no prior ML experience required

The program follows a single learning journey:

1. Frame a life-sciences problem.
2. Create trustworthy, analysis-ready data.
3. Apply sound statistical and machine-learning methods.
4. Evaluate results without leakage.
5. Build a bounded biomedical LLM workflow.
6. Apply the foundations to clinical-trial data.
7. Deliver a reproducible end-to-end project.

## 2. Target audience

### Primary audience

Bioinformatics and cheminformatics engineers who:

- Are comfortable analyzing and transforming scientific data
- Have practical Python experience
- Have limited formal exposure to statistics, classical ML, model evaluation, or modern data-engineering practices
- Need transferable data foundations rather than deep training in one biological modality

### Secondary audience

- Data analysts, scientists, and engineers entering life sciences
- Clinical-data specialists seeking Python-based analytical foundations
- Life-sciences subject-matter experts moving toward computational work

## 3. Prerequisites

Participants should have:

- Working knowledge of Python
- Basic use of Jupyter notebooks
- Familiarity with Git and the command line
- Basic SQL or relational-data concepts
- Experience with at least one scientific or life-sciences data type

The program assumes no previous experience with:

- Machine learning
- Deep learning
- Distributed computing
- CDISC standards
- LLM application development

Introductory statistics are helpful but not required.

## 4. Learning outcomes

By the end of the program, a participant will be able to:

1. Frame a life-sciences question as a descriptive, inferential, predictive, or information-retrieval task.
2. Build reproducible Python analyses using environments, version control, parameterization, testing, and structured reporting.
3. Validate, transform, join, and store scientific data using explicit schemas and provenance.
4. Apply foundational statistical concepts, including effect estimation, confidence intervals, missingness, multiplicity, and confounding.
5. Train and tune classical ML models using reproducible pipelines.
6. Design defensible evaluations using subject, group, temporal, site, batch, or scaffold-aware data splits.
7. Recognize and prevent common forms of data leakage.
8. Assess discrimination, calibration, uncertainty, applicability, and dataset shift.
9. Build a bounded biomedical retrieval and LLM tool-use workflow with citations and structured outputs.
10. Understand the structure and purpose of clinical-trial data, including SDTM-like source domains and ADaM-like analysis datasets.
11. Perform a reproducible analysis of common clinical-trial endpoints.
12. Communicate assumptions, limitations, uncertainty, provenance, and responsible-use constraints.

## 5. Program structure

| Lesson | Title | Main deliverable |
| ---: | --- | --- |
| 1 | Life-Sciences Data and Problem Framing | Problem-framing and data-risk assessment |
| 2 | Reproducible Data Analysis in Python | Reproducible, tested analysis project |
| 3 | Analysis-Ready Data Engineering | Validated analytical dataset and transformation pipeline |
| 4 | Statistics and Experimental Design | Statistical analysis with effect estimates and uncertainty |
| 5 | Classical Machine Learning | Reproducible predictive modeling pipeline |
| 6 | Evaluation, Leakage, and Uncertainty | Leakage-resistant evaluation report |
| 7 | Biomedical LLM Agent Pipelines | Grounded biomedical evidence assistant |
| 8 | Clinical-Trial Data Foundations | SDTM-like to ADaM-like transformation |
| 9 | Clinical-Trial Data Analysis | Reproducible endpoint analysis |
| 10 | End-to-End Capstone | Complete analysis or biomedical LLM project |

---

## 6. Lesson plans

### Lesson 1 — Life-Sciences Data and Problem Framing

#### Purpose

Introduce the characteristics of life-sciences data and establish a disciplined method for deciding whether a problem requires data engineering, statistical analysis, machine learning, or information retrieval.

#### Topics

- Major data domains:
  - Clinical trials
  - Observational healthcare data
  - Chemistry and bioactivity
  - Genomics and omics
  - Biomedical text
  - Imaging
- Structured, semi-structured, and unstructured data
- Units of observation and analysis
- Experimental versus observational data
- Descriptive, inferential, predictive, and retrieval tasks
- Labels, outcomes, endpoints, features, and estimands
- Small samples and high-dimensional data
- Imbalance, batch effects, site effects, and repeated measurements
- Multimodal data and entity alignment
- FAIR principles, provenance, privacy, and regulated-data awareness
- When not to use machine learning or an LLM

#### Hands-on activity

Learners examine small clinical, chemical, and biomedical-text examples and produce:

- A problem statement
- A unit-of-analysis definition
- A proposed data representation
- An analytical approach
- An evaluation strategy
- A list of leakage, privacy, and validity risks

---

### Lesson 2 — Reproducible Data Analysis in Python

#### Purpose

Establish a common project structure and reproducibility baseline for all later lessons.

#### Topics

- Organizing a scientific Python project
- Environment and dependency management with `uv`
- Version control with Git
- Separating notebooks from reusable source code
- Configuration and parameterization
- Random seeds and the limits of determinism
- Logging
- Unit tests and data tests
- Notebook hygiene
- Reproducible reporting with Quarto
- Container concepts and use of a provided Docker image
- Recording data, code, environment, and analysis provenance

#### Hands-on activity

Learners convert an exploratory notebook into a small project containing:

- A pinned environment
- Reusable Python functions
- Configuration
- Tests
- A parameterized notebook or report
- A reproducible execution command
- A documented project structure

#### Scope boundary

Advanced CI, distributed execution, model serving, and complex data-versioning platforms are introduced only as optional extensions.

---

### Lesson 3 — Analysis-Ready Data Engineering

#### Purpose

Teach practical patterns for converting raw life-sciences data into trustworthy analytical datasets.

#### Topics

- Tabular and relational data models
- Entities, observations, keys, and relationships
- Join cardinality and unintended row multiplication
- Referential integrity
- Missing-value representation
- Dates, timestamps, intervals, and partial dates
- Units and controlled terminology
- Wide versus long representations
- Schema validation
- Range, uniqueness, consistency, and cross-table checks
- Idempotent transformations
- Incremental-processing concepts
- Provenance and audit columns
- Parquet and Arrow
- Efficient local querying with DuckDB
- Partitioning and file-size basics
- Data contracts and schema evolution

#### Hands-on activity

Learners build a pipeline that:

1. Ingests several raw tables.
2. Validates their schemas.
3. Detects key and join problems.
4. Harmonizes units and terminology.
5. Produces an analysis-ready table.
6. Stores the result in Parquet.
7. Records validation results and provenance.

#### Tooling

- pandas or Polars
- DuckDB
- Pandera
- PyArrow
- pytest

---

### Lesson 4 — Statistics and Experimental Design for Life Sciences

#### Purpose

Build the statistical reasoning needed for responsible analysis and model evaluation.

#### Topics

- Populations, samples, variables, outcomes, and endpoints
- Descriptive statistics and visualization
- Effect sizes
- Confidence intervals
- Hypothesis testing and practical significance
- Multiple testing and false-discovery control
- Randomization, blocking, and stratification
- Confounding and selection bias
- Covariate adjustment
- Repeated measurements and clustered observations
- Batch and site effects
- Missing completely at random, missing at random, and informative missingness
- Exploratory versus confirmatory analysis
- Basic power and sample-size reasoning
- Communicating uncertainty and limitations

#### Hands-on activity

Using a synthetic life-sciences dataset, learners:

- Define an analysis question
- Specify the population and outcome
- Examine data quality and missingness
- Estimate an effect
- Calculate and interpret a confidence interval
- Address multiple comparisons
- Produce a concise results section

#### Scope boundary

The lesson develops practical statistical literacy. It does not attempt to replace a full biostatistics course.

---

### Lesson 5 — Classical Machine Learning

#### Purpose

Teach a compact set of durable ML methods and the workflow around them.

#### Topics

- Predictive task formulation
- Regression and classification
- Baselines
- Linear and logistic regression
- Regularization
- Decision trees and gradient-boosted trees
- Numerical and categorical preprocessing
- Feature engineering
- Missing-value handling
- Imbalanced classification
- Hyperparameter selection
- scikit-learn pipelines
- PCA and clustering as exploratory techniques
- Permutation importance
- Responsible interpretation of SHAP
- Limits of feature attribution
- When statistical analysis is preferable to prediction

#### Hands-on activity

Learners build and compare:

- A simple baseline
- A regularized linear model
- A gradient-boosted tree model

The complete workflow includes preprocessing, tuning, evaluation, and interpretation.

Examples use clinical and chemical-property data, demonstrating that the same workflow can be applied across domains.

#### Scope boundary

Deep neural architectures, molecular foundation models, and extensive algorithm surveys are not included.

---

### Lesson 6 — Evaluation, Leakage, and Uncertainty

#### Purpose

Teach evaluation as a distinct engineering and scientific discipline.

#### Topics

- Training, validation, and test-set roles
- Cross-validation
- Nested cross-validation
- Subject and patient grouping
- Temporal splits
- Site and batch splits
- Chemical scaffold splits
- Duplicate and near-duplicate leakage
- Leakage through preprocessing
- Future-information leakage
- Label and target leakage
- ROC-AUC and PR-AUC
- Sensitivity, specificity, precision, recall, and MCC
- Regression metrics
- Threshold selection
- Calibration
- Resampling-based confidence intervals
- Prediction intervals
- Introductory conformal prediction
- Dataset shift
- Applicability domain
- Reproducible model comparison

#### Hands-on activity

Learners receive a deliberately flawed modeling notebook. They must:

1. Detect leakage.
2. Identify an inappropriate split.
3. Rebuild preprocessing inside the pipeline.
4. Select suitable metrics.
5. Evaluate calibration.
6. Quantify uncertainty.
7. Document the corrected conclusions.

The exercise includes both subject-level clinical leakage and structure-related chemical leakage.

---

### Lesson 7 — Biomedical LLM Agent Pipelines

#### Purpose

Teach learners to build a bounded, evidence-grounded biomedical LLM workflow rather than an unconstrained autonomous agent.

An agent is presented as an LLM-controlled workflow with approved tools, explicit state, evaluation, budgets, and human oversight.

#### Topics

##### LLM application foundations

- Tokens and context windows
- Embeddings and generation
- Prompting and few-shot examples
- Structured outputs
- Schema validation
- Tool calling
- Hosted and locally deployed models
- Model and dataset licensing considerations

##### Biomedical retrieval

- Biomedical literature and trial records
- Document parsing
- Chunking and metadata
- Lexical and embedding retrieval
- Hybrid retrieval
- Reranking
- Citations and evidence excerpts
- Abstention when evidence is insufficient

##### Agent workflow design

- Router, retriever, extractor, verifier, and reporter stages
- Deterministic workflows versus open-ended agents
- Read-only tool interfaces
- State and provenance
- Token, time, and cost budgets
- Retry and termination limits
- Human approval checkpoints
- Logging and reproducibility

##### Evaluation

- Retrieval precision, recall, and ranking quality
- Extraction precision, recall, and F1
- Citation correctness
- Groundedness and faithfulness
- Completeness
- Structured-output validity
- Abstention behavior
- Consistency
- Latency and cost
- Expert-reviewed reference sets

##### Safety and governance

- PII and PHI exposure
- External model-provider risks
- Prompt injection in retrieved documents
- Unsupported biomedical claims
- Access control and auditability
- Human review for consequential uses
- Distinguishing evidence support from medical advice

#### Hands-on activity

Learners build a biomedical evidence assistant over an openly licensed or synthetic document collection.

The workflow:

1. Loads documents and metadata.
2. Builds a retrieval index.
3. Retrieves evidence for a question.
4. Produces a schema-validated answer.
5. Includes evidence excerpts and source identifiers.
6. Uses a controlled metadata or terminology tool.
7. Abstains when evidence is insufficient.
8. Logs model, prompt, retrieval, latency, and cost information.
9. Is evaluated against a small reference set.
10. Is tested against an adversarial or prompt-injected document.

#### Scope boundary

The lesson excludes:

- Autonomous diagnosis or treatment recommendations
- Autonomous web browsing
- Automatic execution of generated code
- Multi-agent simulations
- Training an LLM from scratch
- Production clinical deployment
- Regulatory qualification
- Unrestricted access to sensitive records

---

### Lesson 8 — Clinical-Trial Data Foundations

#### Purpose

Introduce the organization, standards, transformation patterns, and quality requirements of clinical-trial data.

#### Topics

- Trial phases and study designs
- Protocols, arms, visits, treatments, and endpoints
- Subjects and analysis populations
- EDC and laboratory data
- CSV, SAS transport, and related source formats
- Overview of CDISC
- SDTM purpose and structure
- Selected SDTM domains:
  - Demographics
  - Disposition
  - Exposure
  - Adverse events
  - Laboratory tests
  - Vital signs
- ADaM purpose and structure
- Subject-level and analysis datasets
- Controlled terminology
- Dates, study days, partial dates, and visit windows
- Baseline and change-from-baseline definitions
- Units and reference ranges
- Source-to-analysis traceability
- Data-quality rules
- De-identification and PHI awareness
- Relationship between clinical-trial standards and OMOP at a conceptual level

#### Hands-on activity

Learners transform synthetic SDTM-like domains into an ADaM-like subject-level analysis dataset.

The exercise includes:

- Loading source domains
- Validating subject and visit relationships
- Deriving treatment and population flags
- Calculating study-relative dates
- Deriving baseline variables
- Applying terminology and unit checks
- Producing a traceability record
- Generating a data-quality report

#### Scope boundary

This is practical standards awareness, not formal CDISC implementation or regulatory-submission training.

---

### Lesson 9 — Clinical-Trial Data Analysis

#### Purpose

Apply statistical and reproducibility foundations to common clinical-trial analyses.

#### Topics

- Analysis objectives and prespecification
- Intention-to-treat and per-protocol populations
- Estimands at a conceptual level
- Baseline summaries
- Continuous endpoints
- Binary endpoints
- Change from baseline
- Covariate-adjusted comparisons
- Repeated-measure concepts
- Missing data and sensitivity analysis
- Adverse-event summaries
- Time-to-event outcomes
- Kaplan–Meier estimation
- Cox proportional-hazards models
- Proportional-hazards assumptions
- Competing risks as an awareness topic
- Tables, listings, and figures
- Reproducible reporting
- Interpretation without overstating conclusions

#### Hands-on activity

Using the analysis-ready dataset from Lesson 8, learners:

1. Define an analysis population.
2. Produce baseline summaries.
3. Analyze a primary or illustrative endpoint.
4. Report the treatment effect and uncertainty.
5. Examine missingness.
6. Perform a sensitivity analysis.
7. Create a safety or time-to-event summary.
8. Generate a reproducible report.

#### Scope boundary

Propensity scores, inverse-probability weighting, difference-in-differences, and target-trial emulation are reserved for a future observational-data and RWE course.

---

### Lesson 10 — End-to-End Capstone

#### Purpose

Demonstrate that the learner can integrate data engineering, analysis, evaluation, reproducibility, and responsible reporting.

Learners choose one of two tracks.

### Track A — Clinical-trial data analysis

The project requires learners to:

1. Ingest synthetic trial data.
2. Define entities, populations, outcomes, and assumptions.
3. Validate schemas, keys, terminology, dates, and units.
4. Create analysis-ready tables.
5. Write a concise analysis specification.
6. Perform a statistical analysis or build a justified predictive model.
7. Report effect estimates or predictive performance with uncertainty.
8. Conduct at least one sensitivity or robustness analysis.
9. Produce a reproducible report.
10. Document provenance, limitations, and tests.

### Track B — Biomedical evidence agent

The project requires learners to:

1. Ingest a controlled biomedical document collection.
2. Validate document metadata.
3. Build a reproducible retrieval index.
4. Implement a bounded LLM workflow.
5. Connect one or two read-only tools.
6. Produce schema-validated answers with evidence and citations.
7. Support explicit abstention.
8. Evaluate retrieval and answer faithfulness.
9. Test an adversarial or prompt-injection case.
10. Document privacy, access, cost, limitations, and human-review requirements.

### Optional cheminformatics variant

A chemical activity or property-prediction dataset may be used for Track A. It must apply:

- Molecular-data validation
- Duplicate handling
- Scaffold-aware evaluation
- Baseline and classical ML models
- Applicability-domain analysis
- Uncertainty reporting

## 7. Standard lesson package

Every lesson should use the same structure.

### Core materials

- Concise slide deck
- Guided learner notebook
- Completed reference notebook
- Independent exercise
- Solution materials
- Short knowledge-check quiz
- Glossary and reference sheet
- Pinned Python environment
- Small synthetic or openly licensed dataset
- Automated checks where practical

### Recommended learner schedule

| Component | Estimated time |
| --- | ---: |
| Presentation and reading | 30–45 minutes |
| Guided notebook | 60–90 minutes |
| Independent exercise | 45–75 minutes |
| Quiz and reflection | 10–20 minutes |
| Optional extension | 30–60 minutes |

Most lessons should require approximately three hours. Lessons 8–10 may require additional time.

## 8. Assessment strategy

### Lesson-level assessment

Each lesson includes:

- A short knowledge quiz
- A practical notebook exercise
- Automated checks where feasible
- A brief written interpretation
- A checklist covering reproducibility and validity

### Capstone assessment

| Dimension | Weight |
| --- | ---: |
| Problem formulation | 10% |
| Data validation and engineering | 15% |
| Method selection | 15% |
| Evaluation and uncertainty | 20% |
| Reproducibility and testing | 15% |
| Provenance and documentation | 10% |
| Interpretation and limitations | 10% |
| Privacy and responsible-use considerations | 5% |

### Completion criteria

A participant completes the program by:

- Passing the lesson quizzes
- Completing at least eight of the nine lesson exercises
- Submitting one capstone
- Meeting minimum requirements for reproducibility, evaluation, and documentation

Certification, if offered, should assess the submitted work rather than attendance or notebook execution alone.

## 9. Technical baseline

To minimize development and maintenance effort, the core course should standardize on a small toolset.

| Area | Core choice |
| --- | --- |
| Language | Python |
| Environment management | `uv` |
| Notebook environment | JupyterLab |
| Tabular processing | pandas or Polars |
| Local analytical queries | DuckDB |
| Validation | Pandera |
| Statistical analysis | SciPy and statsmodels |
| Machine learning | scikit-learn |
| Gradient boosting | One selected library |
| LLM integration | Provider-neutral Python interface |
| Structured LLM output | Pydantic or JSON Schema |
| Testing | pytest |
| Storage | Parquet |
| Reporting | Quarto |
| Version control | Git |
| Container environment | Provided Docker image |

R and SAS should be acknowledged where relevant to clinical trials. Optional R companion materials may be added later, but maintaining two complete implementations is outside the initial scope.

## 10. Data strategy

The program should avoid reliance on restricted or proprietary datasets.

### Core datasets

Use a small number of reusable datasets:

- A synthetic clinical trial with demographics, treatment, visits, laboratory results, endpoints, adverse events, and disposition
- A small openly licensed chemical-property or bioactivity dataset
- An openly licensed collection of article abstracts or trial records
- Synthetic data dictionaries and controlled-terminology tables

### Requirements

Every dataset should include:

- Source and license information
- A data dictionary
- Provenance
- Intended educational use
- Known limitations
- Stable versioning
- A small local version suitable for ordinary laptops

No real patient data should be required.

## 11. Content explicitly outside the initial program

The following topics are deferred to future specialist courses:

- Detailed GWAS methods
- Genotype imputation and fine-mapping
- Polygenic risk scores
- Hail, Glow, and genomics-scale distributed processing
- Protein structure prediction and design
- Protein language models
- Molecular generative design
- Advanced graph neural networks
- Single-cell and spatial-omics modeling
- Imaging and digital pathology
- Full observational causal inference
- Production MLOps platforms
- Feature stores and online model serving
- Multi-GPU training
- Enterprise lakehouse implementation
- Multi-agent systems
- Autonomous research agents
- LLM fine-tuning
- Autonomous clinical decision-making
- Formal regulatory or CDISC certification

These exclusions keep the program focused on transferable data foundations.

## 12. Development plan

### Stage 1 — Design the common course assets

- Finalize learning outcomes and assessment rubric.
- Design the capstone first.
- Create the synthetic clinical-trial dataset.
- Define the common project template and environment.
- Establish notebook, slide, quiz, and exercise templates.

### Stage 2 — Build the analytical backbone

Develop:

1. Analysis-Ready Data Engineering
2. Statistics and Experimental Design
3. Evaluation, Leakage, and Uncertainty
4. Clinical-Trial Data Foundations
5. Clinical-Trial Data Analysis

These lessons should share the same clinical dataset.

### Stage 3 — Complete the general foundations

Develop:

- Life-Sciences Data and Problem Framing
- Reproducible Data Analysis in Python
- Classical Machine Learning

Reuse appropriate material from the existing chemical-activity module.

### Stage 4 — Build the LLM lesson

Develop the biomedical evidence collection, retrieval baseline, structured-output schemas, evaluation set, and adversarial test cases.

The implementation should remain provider-neutral and support an approved local or hosted model.

### Stage 5 — Assemble and pilot the capstone

- Integrate components already used in earlier lessons.
- Pilot both capstone tracks.
- Record expected completion times.
- Correct unclear instructions and environment issues.
- Establish a maintenance and release process.

## 13. Reuse of existing materials

### Machine Learning for Chemical Activity Prediction

Reuse:

- Descriptor and fingerprint examples
- Baseline models
- Existing notebook components
- Domain-specific evaluation examples

Update:

- Reproducible pipelines
- Scaffold-aware splitting
- Leakage checks
- Calibration and uncertainty
- Applicability-domain discussion

Defer:

- GNN implementation
- Molecular foundation models
- Generative molecular design

### Genome-Wide Association Studies

Retain as a separate advanced module or future course. It is not part of the ten-lesson foundations program.

### Original introductory lectures

Combine them into Lesson 1. Domain-specific details should become concise examples rather than separate surveys of every LS technology.

### Clinical Trials Integration

Use its strongest material in Lessons 3 and 8.

### Clinical Trials Data Analysis

Develop it as Lesson 9 and connect it directly to the statistics, evaluation, and clinical-data lessons.

## 14. Program design principles

The course should consistently reinforce the following principles:

- Start with the scientific or operational question.
- Define the unit of analysis before selecting a method.
- Prefer simple, inspectable methods before complex ones.
- Validate data before analyzing it.
- Keep preprocessing inside reproducible pipelines.
- Choose evaluation splits that reflect real deployment or scientific use.
- Treat leakage prevention as a core competency.
- Report uncertainty, not only point estimates.
- Preserve provenance and traceability.
- Use the smallest computing tool that meets the requirement.
- Prefer bounded workflows over unconstrained agents.
- Require evidence and citations from biomedical LLM systems.
- Keep humans responsible for consequential interpretations and decisions.
- Treat notebooks as teaching interfaces, not as substitutes for tested software.

The result is a focused ten-lesson program that establishes durable data foundations while giving participants substantial practical experience in clinical-trial analysis and modern biomedical LLM pipelines.
