# Lesson 1 sources — Case-study material: framing decisions, leakage failures, when-not-to-model

Collection date: 2026-10-16. All URLs below were opened and read on that date; final URLs after redirects are recorded.

## 1. Kapoor & Narayanan 2022 — Leakage and the Reproducibility Crisis in ML-based Science (arXiv:2207.07048)

- **URL:** https://arxiv.org/abs/2207.07048
- **Type:** preprint survey paper (abstract + metadata verified)
- **Summary:** Systematic survey finding data leakage a widespread cause of reproducibility failure: 17 fields, 329 papers affected, with 8-type leakage taxonomy from textbook errors to open problems. Proposes model info sheets for reporting ML-based claims. Reproduction study in civil-war prediction: every paper claiming complex-ML superiority over logistic regression failed to reproduce due to leakage; complex models did not substantively beat decades-old LR.
- **Use in lesson:** Core case-study source for leakage risk with concrete numbers (17 fields / 329 papers; civil-war-prediction null result). Cite the survey scale and the 8-type taxonomy pointer when learners list leakage risks in the hands-on; full taxonomy mechanics belong to Lesson 6.

## 2. Ginsberg et al. 2009 — Detecting influenza epidemics using search engine query data (Nature)

- **URL:** https://www.nature.com/articles/nature07634
- **Type:** peer-reviewed letter (full text verified)
- **Summary:** Google Flu Trends: 50M candidate queries over 5 years of logs aggregated to regional query fractions; top-45-query model fit CDC ILI percentages with mean correlation 0.90 in-sample (128 points/region) and 0.97 on 42 held-out weeks/region; estimates arrived 1–2 weeks ahead of CDC reports. Authors warn the system is not a replacement for traditional surveillance, is susceptible to false alerts (e.g., drug recalls), and behavior may shift in a pandemic.
- **Use in lesson:** Success-then-caution case for retrieval/surveillance framing: concrete numbers (50M queries → 45; r = 0.97 validation; 1–2-week lead) plus the authors' own stated limits (false alerts, behavior shift). Pairs with the failure postscript in Gaps for the "same question, three approaches" case study (descriptive report vs. predictive model vs. retrieval monitor).

## 3. Leek et al. 2010 — Batch effects review (Nature Reviews Genetics)

- **URL:** https://www.nature.com/articles/nrg2825
- **Type:** peer-reviewed review (preview + abstract verified readable)
- **Summary:** Documents batch-confounded high-throughput studies producing incorrect conclusions (ovarian-cancer proteomic patterns, gene-expression signatures), with 77k accesses and 2236 citations. Reviews experimental safeguards (randomization, blocking) and computational corrections; glossary formalizes confounding.
- **Use in lesson:** Second failure-account source with concrete downstream harm (spurious diagnostic signatures from processing-date confounding). Cite for the case-study beat where the study statistician must choose between re-analyzing with batch awareness vs. building a predictor on confounded data.

## 4. Google — Rules of Machine Learning (Rules 1–4, 12–14)

- **URL:** https://developers.google.com/machine-learning/guides/rules-of-ml
- **Type:** authoritative practitioner guide
- **Summary:** Rule 1: launch without ML when data is thin (heuristics capture ~half the gain); Rule 4: first model simple, infrastructure right; Rules 12–14: simple observable attributable objective, interpretable start. Frames the full pipeline cost (data → training → serving → monitoring) as the real price of ML.
- **Use in lesson:** Decision-criteria source for "when not to use ML/LLM": no labeled data, heuristic suffices, uninterpretable errors unacceptable, cost/monitoring exceeds value, evidence/citation required (retrieval instead). Cite Rules 1–4 for the case-study decision scene.

## 5. scikit-learn — Cross-validation guide (leakage-adjacent warnings)

- **URL:** https://scikit-learn.org/stable/modules/cross_validation.html
- **Type:** official library user guide
- **Summary:** Warns that tuning on the test set leaks knowledge into the model ("evaluation no longer reports generalization"), and that i.i.d.-violating splits (grouped subjects, time) inflate scores. Documents the remedy pattern: hold out a true test set, split by group/time, stratify rare classes.
- **Use in lesson:** Foreshadowing source connecting Lesson 1 risk-listing to Lesson 6 mechanics: learners name the risk now, fix it later. Cite the test-set-leakage warning and the grouped-data note for hands-on evaluation-strategy steps.

## Topic map

| Plan topic / hands-on step | Covering source(s) |
| --- | --- |
| Multimodal data and entity alignment (case context) | 2 (search logs + CDC surveillance alignment) |
| When not to use ML or an LLM | 4 (Rules 1–4) |
| Case-study: descriptive vs. predictive vs. retrieval decision | 2 (all three framings), 4 (decision criteria) |
| Case-study: concrete measurable outcomes | 1 (17 fields/329 papers), 2 (r = 0.97, 1–2-week lead), 3 (spurious signatures) |
| Hands-on: problem statement + analytical approach | 4, 2 |
| Hands-on: evaluation strategy | 5, 2 |
| Hands-on: leakage, privacy, validity risks | 1, 3, 5 |

## Gaps

- Google Flu Trends failure postscript (overprediction 2012–2013, ~2× overestimates; Lazer et al., Science 2014 "The parable of Google Flu") could not be verified: the Science DOI page returned HTTP 403 to the fetch tool and is excluded rather than cited unchecked. Lesson author may state the qualitative arc (initial success → later drift/overestimation → shutdown of the public product) as background, but concrete failure numbers need a verified alternative from the coverage pass.
- COVID-19-era prediction-model reviews (Wynants et al., BMJ 2020; Roberts et al., Nat. Mach. Intell. 2021) were attempted but the BMJ page returned HTTP 403 and the guessed Nature URL 404'd; excluded as unverifiable. They would have supplied clinical-prediction failure numbers (e.g., high risk-of-bias counts); list as a gap for Lesson 6/9 sources instead.
- No verified pharma/biotech-published framing-failure narrative with sample sizes found beyond the academic surveys above; the case study should therefore use role-based framing ("the study statistician") with the numbers from sources 1–3 rather than inventing company details (per style guide §7).
