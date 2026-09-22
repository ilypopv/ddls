---
title: Evaluation, Leakage, and Uncertainty
estimated_duration: "~3 hours"
prerequisites:
  - "Lesson 5: Classical Machine Learning"
domain_focus: Clinical and chemical model evaluation
---

# Lesson 6: Evaluation, Leakage, and Uncertainty

## Learning Objectives

- Choose a data split (subject, temporal, site, batch, or scaffold-aware) appropriate to the deployment or scientific context.
- Detect leakage introduced through preprocessing, duplicates, or label construction.
- Select evaluation metrics appropriate to the task and class balance.
- Quantify uncertainty in a model's performance estimate, including calibration.
- Correct a flawed evaluation and document the corrected conclusions.

## Prerequisites

- Completion of Lesson 5

## Theoretical Foundations

### Training, Validation, and Test-Set Roles

_Placeholder: define the purpose of each split and why conflating them invalidates an evaluation._

### Cross-Validation and Nested Cross-Validation

_Placeholder: define both and when nested cross-validation is required._

### Subject, Temporal, Site, Batch, and Chemical Scaffold Splits

_Placeholder: define each split strategy and the leakage it is designed to prevent._

### Duplicate and Near-Duplicate Leakage

_Placeholder: explain how near-duplicate records across splits inflate apparent performance._

### Leakage Through Preprocessing

_Placeholder: explain why preprocessing fit outside a pipeline leaks test information, connecting back to Lesson 5._

### Future-Information Leakage and Label/Target Leakage

_Placeholder: define both with a life-sciences example of each._

### Classification and Regression Metrics

_Placeholder: introduce ROC-AUC, PR-AUC, sensitivity, specificity, precision, recall, MCC, and standard regression metrics, with guidance on when each is appropriate._

### Threshold Selection

_Placeholder: define how a decision threshold should be chosen relative to the task's costs._

### Calibration

_Placeholder: define calibration and why a well-discriminating model can still be poorly calibrated._

### Resampling-Based Confidence Intervals and Prediction Intervals

_Placeholder: introduce resampling methods for quantifying uncertainty in performance estimates._

### Introductory Conformal Prediction

_Placeholder: introduce the concept at a practical, non-exhaustive level._

### Dataset Shift and Applicability Domain

_Placeholder: define both and their consequence for deployed or generalized models._

### Reproducible Model Comparison

_Placeholder: define what a fair, reproducible comparison between two models requires._

## Practical / Code Implementation

_Placeholder: present a deliberately flawed evaluation (leakage-prone split, preprocessing fit before splitting, uncorrected metric choice) alongside the corrected version, following the poor/improved contrast convention in the style guide._

## Real-World Life Sciences Case Study

_Placeholder: a scenario combining subject-level clinical leakage and structure-related chemical leakage in the same flawed notebook, and the steps taken to detect and correct each._

## Summary & Exercises

### Summary Checklist

- [ ] I can choose a split strategy appropriate to the deployment context.
- [ ] I can name at least two sources of leakage in a given pipeline.
- [ ] I can select a metric appropriate to class balance and task.
- [ ] I can report a performance estimate with a confidence interval and calibration assessment.

### Exercises

_Placeholder: learners receive a deliberately flawed modeling notebook and must detect leakage, identify an inappropriate split, rebuild preprocessing inside the pipeline, select suitable metrics, evaluate calibration, quantify uncertainty, and document the corrected conclusions._

### Knowledge Check

_Placeholder: 2-4 multiple-choice / true-false questions, each followed by a short rationale._
