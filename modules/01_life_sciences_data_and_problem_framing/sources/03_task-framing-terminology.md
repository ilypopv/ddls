# Lesson 1 sources — Task framing and analysis terminology

Collection date: 2026-10-16. All URLs below were opened and read on that date; final URLs after redirects are recorded.

## 1. EMA — ICH E9 statistical principles page (with E9(R1) estimand addendum)

- **URL:** https://www.ema.europa.eu/en/ich-e9-statistical-principles-clinical-trials-scientific-guideline
- **Type:** official regulatory guideline index
- **Summary:** Describes ICH E9 (design, conduct, analysis, evaluation of trials) and the E9(R1) addendum's framework: clarity in trial objectives, explicit handling of intercurrent events when describing the treatment effect of interest at planning, and sensitivity analysis aligned to the same estimand to probe assumption/data-limitation impact. Effective dates: E9 1998, E9(R1) 2020.
- **Use in lesson:** Authoritative anchor for "estimand" (treatment effect of interest defined at planning, accounting for intercurrent events) and for sensitivity analysis as robustness exploration. Cite the addendum summary paragraph; keep to the conceptual five-attribute idea without formal implementation (out of scope).

## 2. FDA — E9 Statistical Principles for Clinical Trials (guidance page)

- **URL:** https://www.fda.gov/regulatory-information/search-fda-guidance-documents/e9-statistical-principles-clinical-trials
- **Type:** official regulatory guidance page
- **Summary:** E9 harmonizes statistical methodology for clinical trials; efficacy/safety demonstration follows GCP with statistics as essential. Establishes the trial-estimation mindset: prespecified design, conduct, and analysis toward marketing-application evidence.
- **Use in lesson:** Supports inferential-task framing (estimation with uncertainty from a designed experiment) and the "endpoint" concept (prespecified efficacy/safety measures). Cite for the inferential pole of the four-task taxonomy.

## 3. Cochrane Handbook, Chapter 3 — PICO and outcomes

- **URL:** https://training.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-03
- **Type:** authoritative methods guide (requested https://training.cochrane.org/handbook/current/chapter-03; final URL after redirect as recorded)
- **Summary:** Defines review questions via Population, Interventions, Comparators, Outcomes; §§3.2.4 covers selecting, prioritizing and grouping outcomes (critical/important vs. trivial, beneficial and adverse). Stresses prespecification of eligibility and grouping for synthesis.
- **Use in lesson:** Enables "outcomes/endpoints" terminology and the descriptive-vs-inferential distinction (what is measured vs. what is estimated/compared). Cite §3.2.4 for outcome selection discipline that transfers to endpoint prespecification.

## 4. scikit-learn — Cross-validation: evaluating estimator performance

- **URL:** https://scikit-learn.org/stable/modules/cross_validation.html
- **Type:** official library user guide
- **Summary:** Defines the prediction-function setup (learn parameters, test on held-out data), overfitting, train/test/validation roles, and k-fold cross-validation mechanics (split into k folds, train on k−1, validate on the remainder, average). Documents group-aware (GroupKFold), stratified, and time-series splitters, with the warning that i.i.d. assumptions fail for grouped/temporal data.
- **Use in lesson:** Primary source for the predictive-task pole: prediction = learn mapping from features to labels, evaluate on unseen data. Cite the overfitting definition and the train/test/validation roles when defining predictive tasks and foreshadowing Lesson 6 evaluation splits.

## 5. NCBI — About PubMed

- **URL:** https://pubmed.ncbi.nlm.nih.gov/about/
- **Type:** official database documentation
- **Summary:** PubMed = 40M+ citations/abstracts over MEDLINE (MeSH-indexed), PMC, Bookshelf; free search/retrieval resource without full text (links out). Search is the interface; MeSH and curated metadata are the ranking/organization substrate.
- **Use in lesson:** Anchor for the retrieval-task pole: information need → query → ranked citations, judged by relevance rather than by estimation or prediction accuracy. Cite the MEDLINE/MeSH description when defining retrieval tasks and the biomedical-text hands-on example.

## 6. Google — Rules of Machine Learning (best practices)

- **URL:** https://developers.google.com/machine-learning/guides/rules-of-ml
- **Type:** authoritative practitioner guide
- **Summary:** Rule 1 ("don't be afraid to launch without ML": heuristics get ~half the gain before data justifies ML); Rules 2–3 (instrument metrics first; prefer ML over complex heuristics once data exists); Rules 12–14 (don't overthink the first objective; choose a simple observable attributable metric; start interpretable). Defines instance/label/feature/objective/metric/pipeline terminology.
- **Use in lesson:** Supplies the "labels/features" vocabulary (instance/label/feature/example definitions) and the when-not-to-use-ML decision criteria for the hands-on analytical-approach step. Cite the terminology box and Rules 1–3 for the ML-vs-heuristic decision.

## Topic map

| Plan topic / hands-on step | Covering source(s) |
| --- | --- |
| Descriptive, inferential, predictive, retrieval tasks | 2 (inferential), 4 (predictive), 5 (retrieval); descriptive via 3 (summarizing characteristics) |
| Labels, outcomes, endpoints, features, estimands | 6 (labels/features), 3 (outcomes), 2 (endpoints), 1 (estimands) |
| When not to use ML or an LLM | 6 (Rules 1–3) |
| Hands-on: analytical approach | 1, 2, 4, 5, 6 |
| Hands-on: evaluation strategy | 4 (held-out evaluation), 3 (prespecified outcomes) |

## Gaps

- No single fetched source defines all four task types (descriptive/inferential/predictive/retrieval) together; the taxonomy is assembled across sources 2–5. Lesson author must give the course's own one-line example question per type and cite these as supporting instances.
- Descriptive-task coverage is the thinnest (via Cochrane's "summarizing characteristics" only); consider this a minor gap — the Lesson 4 statistics sources will deepen it.
- LLM-specific abstention/retrieval depth belongs to Lesson 7; only retrieval-task framing is covered here.
