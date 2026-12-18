# Lesson 1 sources — Small samples, imbalance, batch/site effects, repeated measurements

Collection date: 2026-10-16. All URLs below were opened and read on that date; final URLs after redirects are recorded.

## 1. Leek et al. 2010 — Tackling batch effects (Nature Reviews Genetics)

- **URL:** https://www.nature.com/articles/nrg2825
- **Type:** peer-reviewed review (preview + abstract verified readable)
- **Summary:** Landmark review arguing batch effects (lab conditions, reagent lots, personnel, processing date) are widespread and critical in high-throughput data. Shows batches correlated with outcomes produce incorrect conclusions; reviews experimental (randomization, blocking) and computational (e.g., empirical-Bayes adjustment, surrogate variable analysis) approaches. 77k accesses / 2000+ citations; glossary defines confounding, normalization, linear models.
- **Use in lesson:** Core source for "batch effects": definition, mechanism (technical variation confounded with biology), and the consequence (spurious signatures). Cite the abstract's causal claim and Figure 4's analysis-steps framing; defer adjustment methods to Lessons 4–6.

## 2. imbalanced-learn — documentation home

- **URL:** https://imbalanced-learn.org/stable/
- **Type:** official open-source library docs (MIT, scikit-learn-compatible)
- **Summary:** Library home for classification with imbalanced classes (imported as `imblearn`); user guide covers resampling concepts, API reference, and example gallery. Positions imbalance as a distinct problem class requiring deliberate strategy rather than default accuracy optimization.
- **Use in lesson:** Enables the "imbalance" topic at framing level: rare positives (e.g., adverse events, active compounds) break accuracy as a metric and motivate stratified evaluation. Cite the problem framing; mark resampling techniques as non-standard preview (belongs to Lessons 5–6).

## 3. scikit-learn — Cross-validation user guide (stratified, group, time-series sections)

- **URL:** https://scikit-learn.org/stable/modules/cross_validation.html
- **Type:** official library user guide
- **Summary:** Documents why rare classes break naive splitting (folds with zero positives → undefined metrics), motivating StratifiedKFold/StratifiedShuffleSplit; group-aware splitters (GroupKFold, LeaveOneGroupOut) for dependent samples from the same subject/site; and TimeSeriesSplit for autocorrelated temporal data. Explicitly warns i.i.d. assumptions rarely hold and stratification can mask real variability.
- **Use in lesson:** Bridges imbalance → site effects → repeated measurements into evaluation design: stratified splits for imbalance, group splits for subject/site clustering, time splits for temporal structure. Cite §§3.1.2.2–3.1.2.6 when listing which later lesson addresses each risk (Lessons 4–6).

## 4. Google — Rules of Machine Learning (Rule 21: data-proportional complexity)

- **URL:** https://developers.google.com/machine-learning/guides/rules-of-ml
- **Type:** authoritative practitioner guide
- **Summary:** Rule 21 states learnable feature-weight count scales with data volume (1k examples ≈ a dozen engineered features; 1M ≈ 100k features with regularization; billions ≈ 10M features). Surrounding rules warn against deep/factored models first (non-convexity, instability) and for simple interpretable starts.
- **Use in lesson:** Enables "small samples and high-dimensional data": plain-language consequence that p >> n (e.g., genomics, fingerprints) forbids complex models and demands simple, regularized, interpretable starts. Cite Rule 21 + Rule 17 for the method-choice consequence.

## Topic map

| Plan topic / hands-on step | Covering source(s) |
| --- | --- |
| Small samples and high-dimensional data | 4 (Rule 21) |
| Imbalance | 2 (problem class), 3 (stratified evaluation) |
| Batch effects | 1 (definition, mechanism, consequences) |
| Site effects | 3 (group-aware splits as the evaluation answer) |
| Repeated measurements | 3 (group/time splits); mechanism depth deferred |
| Hands-on: leakage, privacy, validity risks (validity subset) | 1, 2, 3 |
| Hands-on: evaluation strategy (risk-aware splits) | 3 |

## Gaps

- No verified source for the repeated-measurements statistical mechanism (mixed models, within-subject correlation): the statsmodels mixed-linear-models example URL returned HTTP 404 and is excluded. Lesson 4 sources should supply the modeling depth; here only the evaluation consequence (group splits) is covered.
- No verified source for formal site-effect estimation (multi-center modeling); covered only as an evaluation-split risk pointing to Lessons 6/9.
- Small-sample inference theory (power, regularization math) is intentionally deferred to Lessons 4–5; only the practical method-choice consequence is sourced here.
