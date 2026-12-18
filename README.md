# Data-Driven Life Sciences

A self-paced training program that gives practicing bioinformatics and cheminformatics engineers practical foundations in data analysis, statistics, machine learning, data engineering, and reproducible research.

Clinical-trial data is the primary applied domain. Chemical and biomedical-text examples provide additional perspectives without requiring deep specialization in genetics, protein modeling, or advanced molecular modeling.

## Course Overview

- **Format:** Self-paced
- **Length:** 10 lessons
- **Estimated effort:** 30–35 hours
- **Typical lesson duration:** 2.5–3.5 hours (Lessons 8–10 may take longer)
- **Primary language:** Python
- **Primary application:** Clinical-trial data engineering and analysis
- **Secondary applications:** Cheminformatics and biomedical literature
- **Level:** Intermediate technical course; no prior machine-learning experience required

The program follows a single learning journey: frame a life-sciences problem, create trustworthy analysis-ready data, apply sound statistical and machine-learning methods, evaluate results without leakage, build a bounded biomedical LLM workflow, apply the foundations to clinical-trial data, and deliver a reproducible end-to-end project.

## Learning Outcomes

By the end of the program, a participant will be able to:

1. Frame a life-sciences question as a descriptive, inferential, predictive, or information-retrieval task.
2. Build reproducible Python analyses using environments, version control, parameterization, testing, and structured reporting.
3. Validate, transform, join, and store scientific data using explicit schemas and provenance.
4. Apply foundational statistical concepts, including effect estimation, confidence intervals, missingness, multiplicity, and confounding.
5. Train and tune classical machine-learning models using reproducible pipelines.
6. Design defensible evaluations using subject, group, temporal, site, batch, or scaffold-aware data splits.
7. Recognize and prevent common forms of data leakage.
8. Assess discrimination, calibration, uncertainty, applicability, and dataset shift.
9. Build a bounded biomedical retrieval and LLM tool-use workflow with citations and structured outputs.
10. Understand the structure and purpose of clinical-trial data, including source-level and analysis-level datasets.
11. Perform a reproducible analysis of common clinical-trial endpoints.
12. Communicate assumptions, limitations, uncertainty, provenance, and responsible-use constraints.

## Course Index

| # | Lesson | Domain Focus | Status |
| ---: | --- | --- | --- |
| 1 | [Life-Sciences Data and Problem Framing](modules/01_life_sciences_data_and_problem_framing/README.md) | Cross-domain orientation | Scaffold, sources collected |
| 2 | [Reproducible Data Analysis in Python](modules/02_reproducible_data_analysis_in_python/README.md) | Domain-agnostic engineering foundations | Full draft, six role reviews |
| 3 | [Analysis-Ready Data Engineering](modules/03_analysis_ready_data_engineering/README.md) | Clinical and chemical tabular data | Scaffold, sources collected |
| 4 | [Statistics and Experimental Design for Life Sciences](modules/04_statistics_and_experimental_design/README.md) | General life-sciences statistical reasoning | Draft in [`LESSON.md`](modules/04_statistics_and_experimental_design/LESSON.md) (not yet merged into the blueprint) |
| 5 | [Classical Machine Learning](modules/05_classical_machine_learning/README.md) | Clinical and chemical-property modeling | Work-in-progress draft in [`LESSON.md`](modules/05_classical_machine_learning/LESSON.md) (practical part, case study, exercises pending) |
| 6 | [Evaluation, Leakage, and Uncertainty](modules/06_evaluation_leakage_and_uncertainty/README.md) | Clinical and chemical model evaluation | Scaffold |
| 7 | [Biomedical LLM Agent Pipelines](modules/07_biomedical_llm_agent_pipelines/README.md) | Biomedical literature and trial-record retrieval | Full draft, sources collected |
| 8 | [Clinical-Trial Data Foundations](modules/08_clinical_trial_data_foundations/README.md) | Clinical-trial data standards and transformation | Scaffold |
| 9 | [Clinical-Trial Data Analysis](modules/09_clinical_trial_data_analysis/README.md) | Clinical-trial endpoint analysis | Scaffold |
| 10 | [End-to-End Capstone](modules/10_end_to_end_capstone/README.md) | Integrated clinical-trial analysis or biomedical evidence agent | Scaffold |

## Target Audience

**Primary:** Bioinformatics and cheminformatics engineers who are comfortable analyzing and transforming scientific data, have practical Python experience, and need transferable data foundations rather than deep training in one biological modality.

**Secondary:** Data analysts, scientists, and engineers entering life sciences; clinical-data specialists seeking Python-based analytical foundations; life-sciences subject-matter experts moving toward computational work.

## Prerequisites

- Working knowledge of Python
- Basic use of Jupyter notebooks
- Familiarity with Git and the command line
- Basic SQL or relational-data concepts
- Experience with at least one scientific or life-sciences data type

No prior experience with machine learning, deep learning, distributed computing, clinical-data interchange standards, or LLM application development is assumed. Introductory statistics are helpful but not required.

## Technical Baseline

The course standardizes on a small toolset to minimize setup overhead: Python, a modern environment manager, JupyterLab, pandas/Polars, DuckDB, Pandera, SciPy/statsmodels, scikit-learn, a gradient-boosting library, a provider-neutral LLM interface, Pydantic/JSON Schema, pytest, Parquet, Quarto, Git, and a provided container image.

## Repository Structure

```
.
├── README.md             # This file: course overview and index
├── STYLE_GUIDE.md        # The course "bible": pedagogy, structure, and formatting rules
├── 01_course_plan.md     # Authoritative per-lesson topics, scope, and exclusions
├── AGENTS.md             # Contributor and agent instructions
├── LICENSE               # MIT
├── .agents/course/       # Canonical subagent prompts (single source of truth)
├── .opencode/ .claude/ .github/   # Frontmatter-only subagent wrappers
└── modules/
    ├── 01_life_sciences_data_and_problem_framing/
    ├── 02_reproducible_data_analysis_in_python/   # README.md + sources/ + reviews/
    ├── ...
    └── 10_end_to_end_capstone/
```

Each module directory contains a lesson file (`README.md`) with metadata frontmatter and the standard lesson blueprint. Some modules also hold `sources/` (verified research material collected by the researcher subagent; draft material, not part of the lesson package) and, for Lesson 2, `reviews/` (role reviews and their synthesis).

## Writing New Lesson Content

Before drafting or editing any lesson:

1. **Read [`STYLE_GUIDE.md`](STYLE_GUIDE.md) first.** It defines the pedagogical principles, the six-part lesson blueprint (Learning Objectives, Prerequisites, Theoretical Foundations, Practical/Code Implementation, Real-World Life Sciences Case Study, Summary & Exercises), and the formatting rules for Markdown, code, math, and dataset references.
2. **Fill in placeholders in structural order.** Each lesson file already contains the correct headings, drawn from the authoritative course plan. Replace each `_Placeholder: ..._` block with real content; do not remove or reorder the surrounding headings without updating this index.
3. **Keep the poor-practice/improved-practice contrast in code sections.** This is the course's primary teaching device for practical sections — do not replace it with a single "correct" snippet shown in isolation.
4. **Use role-based, generic framing for scenarios.** Do not invent fictional company or brand names for case studies; refer to roles and functions (e.g., "the study statistician," "the pipeline owner") instead.
5. **Keep every dataset synthetic or openly licensed.** No real patient data should be required or implied anywhere in the course.
6. **Update this index** if you add, remove, or rename a lesson file.

## Authoring with Subagents

The repo ships role agents that work in OpenCode, Claude Code, and Copilot CLI.
Run them from the repo root so the tool discovers its agent directory
(`.opencode/agents/`, `.claude/agents/`, `.github/agents/`).

| Agent | OpenCode | Claude Code / Copilot CLI | What it does |
| --- | --- | --- | --- |
| Researcher | `course/researcher` | `course-researcher` | Collects verified web sources into `modules/NN_*/sources/` |
| Coverage | `course/coverage` | `course-coverage` | Audits plan-topic coverage, reports gaps (writes nothing) |
| Reviewers (×6) | `course/review-intern // junior // middle // senior // lead // cto` | `course-review-*` | Independent role review: scores 1–10, simulated reading time, verdict |
| Synthesis | `course/review-synthesis` | `course-review-synthesis` | Merges the six reviews into a prioritized fix list |

Copy-paste invocations (`5` = your lesson number):

**Researcher** — collects verified sources into `modules/NN_*/sources/`:

```text
opencode:  Use the course/researcher subagent to collect sources for lesson 5.
claude:    claude -p "Use the course-researcher subagent to collect sources for lesson 5." --permission-mode acceptEdits
copilot:   copilot --agent=course-researcher -p "Collect sources for lesson 5."
```

**Coverage** — read-only audit, writes nothing:

```text
opencode:  Use the course/coverage subagent to audit lesson 5 coverage.
claude:    claude -p "Use the course-coverage subagent to audit lesson 5 coverage."
copilot:   copilot --agent=course-coverage -p "Audit lesson 5 coverage."
```

**Reviewers** — run all six with ONE message so they work in parallel without seeing each other:

```text
opencode (one message):
Use the course/review-intern subagent to review lesson 5. Also use the course/review-junior
subagent to review lesson 5. Also use the course/review-middle subagent to review lesson 5.
Also use the course/review-senior subagent to review lesson 5. Also use the
course/review-lead subagent to review lesson 5. Also use the course/review-cto
subagent to review lesson 5.

claude (one message, same pattern with dashed names):
Use the course-review-intern subagent to review lesson 5. Also use the course-review-junior
subagent ... (repeat for middle, senior, lead, cto).

copilot: /agent → pick each reviewer, or: copilot --agent=course-review-senior -p "Review lesson 5."
```

**Synthesis** — paste the six reports into the request:

```text
opencode:  Use the course/review-synthesis subagent to merge these six reviews: <paste reports>
claude:    Use the course-review-synthesis subagent to merge these six reviews: <paste reports>
copilot:   /agent → course-review-synthesis, then paste the reports.
```

Typical flow: researcher → review `sources/` → coverage audit → draft the lesson →
all six reviewers in one parallel batch → paste their reports into the synthesizer.
Agent behavior lives in `.agents/course/` (single source of truth); tool folders
hold frontmatter-only wrappers — edit the canonical files, never the wrappers.
