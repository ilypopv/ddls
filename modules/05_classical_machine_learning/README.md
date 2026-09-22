---
title: Classical Machine Learning
estimated_duration: "~3 hours"
prerequisites:
  - "Lesson 4: Statistics and Experimental Design for Life Sciences"
domain_focus: Clinical and chemical-property predictive modeling
---

# Lesson 5: Classical Machine Learning

## Learning Objectives

- Formulate a life-sciences question as a regression or classification task with a defensible baseline.
- Build a preprocessing and modeling pipeline that handles numerical, categorical, and missing data correctly.
- Train and compare a regularized linear model and a gradient-boosted tree model.
- Interpret permutation importance and SHAP attributions without overstating what they show.
- Decide when a statistical analysis is preferable to a predictive model.

## Prerequisites

- Completion of Lesson 4

## Theoretical Foundations

### Predictive Task Formulation

_Placeholder: define regression and classification framing for a life-sciences question._

### Baselines

_Placeholder: define why a naive baseline must be reported alongside any model._

### Linear and Logistic Regression

_Placeholder: introduce both as interpretable baselines, with the formal definitions set apart per the style guide._

### Regularization

_Placeholder: explain the purpose of regularization and its effect on model behavior._

### Decision Trees and Gradient-Boosted Trees

_Placeholder: introduce tree-based models and why boosting improves on a single tree._

### Numerical and Categorical Preprocessing

_Placeholder: cover the standard preprocessing steps required before model fitting._

### Feature Engineering

_Placeholder: define feature engineering at a practical level for tabular life-sciences data._

### Missing-Value Handling

_Placeholder: connect to Lesson 4's missingness mechanisms and their modeling implications._

### Imbalanced Classification

_Placeholder: define the problem and the categories of mitigation available._

### Hyperparameter Selection

_Placeholder: introduce tuning within a reproducible pipeline, not as a manual trial-and-error process._

### scikit-learn Pipelines

_Placeholder: define why preprocessing and modeling steps must be chained inside a single reproducible scikit-learn `Pipeline` object._

### PCA and Clustering as Exploratory Techniques

_Placeholder: introduce both as exploratory, not confirmatory, tools._

### Permutation Importance and Responsible Interpretation of SHAP

_Placeholder: introduce permutation importance and SHAP-based feature attribution, with explicit limits on what each does and does not show._

### When Statistical Analysis Is Preferable to Prediction

_Placeholder: give concrete criteria distinguishing an inferential question from a predictive one._

## Practical / Code Implementation

_Placeholder: show a poor-practice pipeline (preprocessing fit outside the pipeline, no baseline, untuned model) alongside an improved-practice pipeline (baseline, regularized linear model, gradient-boosted model, all inside one reproducible scikit-learn `Pipeline`)._

## Real-World Life Sciences Case Study

_Placeholder: a scenario applying the same modeling workflow to both a clinical outcome and a chemical-property prediction task, demonstrating the workflow's domain-transferability._

## Summary & Exercises

### Summary Checklist

- [ ] I can state a baseline before training any model.
- [ ] I can build a single pipeline that chains preprocessing and modeling.
- [ ] I can compare a linear model and a gradient-boosted model on the same task.
- [ ] I can state one limitation of SHAP or permutation importance that I used.

### Exercises

_Placeholder: learners build and compare a simple baseline, a regularized linear model, and a gradient-boosted tree model, with a complete workflow including preprocessing, tuning, evaluation, and interpretation, using clinical and chemical-property data._

### Scope Boundary

Deep neural architectures, molecular foundation models, and exhaustive algorithm surveys are outside this lesson's scope.

### Knowledge Check

_Placeholder: 2-4 multiple-choice / true-false questions, each followed by a short rationale._
