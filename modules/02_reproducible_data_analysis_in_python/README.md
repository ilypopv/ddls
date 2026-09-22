---
title: Reproducible Data Analysis in Python
estimated_duration: "~3 hours"
prerequisites:
  - "Lesson 1: Life-Sciences Data and Problem Framing"
  - Working knowledge of Python and Git
domain_focus: Domain-agnostic engineering foundations
---

# Lesson 2: Reproducible Data Analysis in Python

## Learning Objectives

- Organize a scientific Python project into reusable source code, configuration, tests, and notebooks.
- Pin and reproduce a Python environment using `uv`.
- Distinguish what belongs in a notebook from what belongs in tested source code.
- Record data, code, environment, and analysis provenance for a small project.
- Produce a parameterized, reproducible report from a single command.

## Prerequisites

- Completion of Lesson 1
- Working knowledge of Python
- Familiarity with Git and the command line

## Theoretical Foundations

### Organizing a Scientific Python Project

_Placeholder: define a standard project layout (source package, notebooks, tests, config, data) and the rationale for each part._

### Environment and Dependency Management with `uv`

_Placeholder: explain pinned environments and lockfiles using `uv`, and why unpinned environments break reproducibility._

### Version Control with Git

_Placeholder: cover the minimum Git discipline expected for course exercises (commits, branches, ignoring generated artifacts)._

### Separating Notebooks from Reusable Source Code

_Placeholder: define the boundary and the risks of leaving logic only in notebook cells._

### Configuration and Parameterization

_Placeholder: show how to externalize parameters instead of hard-coding them._

### Random Seeds and the Limits of Determinism

_Placeholder: explain what seeding does and does not guarantee._

### Logging

_Placeholder: define the minimum logging expected in an analysis pipeline._

### Unit Tests and Data Tests

_Placeholder: distinguish testing code logic from testing data properties._

### Notebook Hygiene

_Placeholder: define practices that keep notebooks reviewable and re-runnable (clean restarts, ordered execution, minimal hidden state)._

### Reproducible Reporting with Quarto

_Placeholder: introduce parameterized, reproducible report generation from source-controlled documents using Quarto._

### Container Concepts and the Provided Docker Image

_Placeholder: explain why the course's provided Docker image is used and what problem it solves._

### Recording Provenance

_Placeholder: define what provenance should be captured for an analysis (data version, code version, environment, parameters, timestamp)._

## Practical / Code Implementation

_Placeholder: show a poor-practice example (an exploratory notebook with hard-coded paths, no tests, unpinned dependencies) alongside an improved-practice version (a small package with configuration, tests, and a reproducible entry point), per the style guide's code conventions._

## Real-World Life Sciences Case Study

_Placeholder: a scenario where an analysis could not be reproduced by a second reviewer, and the specific project-structure changes that would have prevented it._

## Summary & Exercises

### Summary Checklist

- [ ] I can lay out a project with separated source, config, tests, and notebooks.
- [ ] I can pin and restore an environment.
- [ ] I can write at least one data test and one unit test for an analysis step.
- [ ] I can produce a report from a single reproducible command.

### Exercises

_Placeholder: learners convert an exploratory notebook into a small project containing a pinned environment, reusable Python functions, configuration, tests, a parameterized notebook or report, a reproducible execution command, and a documented project structure._

### Scope Boundary

Advanced continuous-integration setups, distributed execution, model serving, and complex data-versioning platforms are introduced only as optional extensions, not core material.

### Knowledge Check

_Placeholder: 2-4 multiple-choice / true-false questions, each followed by a short rationale._
