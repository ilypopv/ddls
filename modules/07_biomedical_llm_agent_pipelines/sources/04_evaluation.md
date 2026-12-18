# Sources: Evaluation

Collection date: 2026-10-28

Covers plan topics: retrieval precision, recall, and ranking quality; extraction precision, recall,
and F1; citation correctness; groundedness and faithfulness; completeness; structured-output
validity; abstention behavior; consistency; latency and cost; expert-reviewed reference sets.

---

## Sources

### 1. LlamaIndex — Evaluating Module

- **URL:** https://developers.llamaindex.ai/python/framework/module_guides/evaluating/
- **Type:** official docs
- **Summary:** Describes LLM-as-judge evaluation metrics for RAG systems. Faithfulness checks
  whether the answer is grounded in the retrieved context (flags hallucinations). Answer relevance
  checks whether the response addresses the query. Context relevance checks whether retrieved
  passages are pertinent to the query. Also covers correctness, semantic similarity, and guideline
  adherence. Retrieval ranking metrics listed include MRR (Mean Reciprocal Rank), hit rate, and
  precision. Each evaluator is available as a Python class.
- **Use in lesson:** Provides a practical, runnable reference for faithfulness, relevance, MRR,
  and hit-rate metrics; directly usable in the evaluation step of the hands-on activity.

---

### 2. RAGAS — Available Metrics (landing page)

- **URL:** https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/
- **Type:** official docs
- **Summary:** Lists the metrics available in the RAGAS framework for evaluating RAG systems.
  Metrics include Faithfulness, Response Relevancy, Context Precision, and Context Recall (all
  under the "Retrieval Augmented Generation" category), each with its own linked documentation
  page. The RAGAS framework uses LLM-based automatic evaluation, enabling large-scale RAG testing
  without expert annotation for every example.
- **Use in lesson:** Covers faithfulness, context precision, and context recall—the core
  evaluation metrics for the hands-on activity's reference-set evaluation step. The Python
  library is directly installable.

---

### 3. Dense Passage Retrieval (Karpukhin et al., 2020)

- **URL:** https://arxiv.org/abs/2004.04906
- **Type:** paper
- **Summary:** Evaluates retrieval with top-k accuracy: for a given question, the fraction of
  top-k retrieved passages that contain the answer. DPR reports top-20 accuracy, beating BM25
  by 9–19 percentage points absolute across five open-domain QA datasets. Demonstrates that
  retrieval precision and recall can be measured independently of downstream generation quality,
  establishing a retrieval-specific evaluation regime.
- **Use in lesson:** Provides the conceptual basis and terminology for retrieval precision and
  recall; top-k accuracy is the simplest retrieval metric and the natural starting point before
  MRR and NDCG.

---

### 4. BEIR: A Heterogeneous Benchmark for Zero-Shot Evaluation of Information Retrieval

- **URL:** https://arxiv.org/abs/2104.08663
- **Type:** paper
- **Summary:** Proposes a 18-dataset zero-shot retrieval benchmark and evaluates BM25, dense,
  sparse, late-interaction, and reranking models. BM25 is a consistently strong baseline; dense
  models show variable generalization. Reports nDCG@10 (normalized Discounted Cumulative Gain)
  as the primary ranking-quality metric across datasets, providing empirical grounding for the
  claim that retrieval evaluation requires more than binary precision.
- **Use in lesson:** Covers "retrieval precision, recall, and ranking quality" by grounding the
  choice of nDCG alongside precision/recall; supports explaining when a reranker adds value over
  the base retriever.

---

### 5. RAG Abilities Benchmark — RGB (Chen et al., 2023)

- **URL:** https://arxiv.org/abs/2309.01431
- **Type:** paper
- **Summary:** Introduces four RAG evaluation dimensions: noise robustness, negative rejection
  (refusing when context is unhelpful), information integration, and counterfactual robustness.
  Tests six LLMs; models struggle most with negative rejection and counterfactual handling.
  The benchmark uses English and Chinese corpora and measures correct-answer rates per dimension.
  This is the only source found that measures abstention behavior (negative rejection) empirically.
- **Use in lesson:** Directly covers "abstention behavior" evaluation; provides a framework for
  testing whether the evidence assistant correctly abstains rather than hallucinating an answer.
  Also relevant to the adversarial testing step in the hands-on activity.

---

### 6. RAG Survey — Evaluation Framework (Gao et al., 2023)

- **URL:** https://arxiv.org/abs/2312.10997
- **Type:** paper
- **Summary:** Introduces a RAG evaluation framework across three components (retrieval,
  generation, augmentation). Identifies faithfulness, factual consistency, coherence,
  and relevance as generation-side metrics. Notes that current evaluation frameworks often
  measure retrieval and generation independently and that end-to-end assessment remains an
  open challenge. References RAGAS and other automated evaluation toolkits.
- **Use in lesson:** Situates individual metrics (faithfulness, relevance, consistency) within
  an overall evaluation framework; supports teaching that evaluation must cover retrieval quality,
  answer quality, and the interaction between them.

---

### 7. Context-Aware Decoding (Shi et al., 2023)

- **URL:** https://arxiv.org/abs/2305.14739
- **Type:** paper
- **Summary:** Addresses faithfulness: LLMs often underweight provided context and hallucinate
  from parametric memory. The authors propose Context-Aware Decoding (CAD), which contrasts output
  token probabilities with and without context to amplify the context's influence at inference
  time—no retraining needed. Tested on summarization; a 14.3% factuality gain is reported for
  LLaMA. Also shows that CAD helps models prefer retrieved context over conflicting prior knowledge.
- **Use in lesson:** Supports "groundedness and faithfulness"; CAD is a concrete technique for
  improving faithfulness, useful for explaining why faithfulness metrics matter and how they
  connect to model behavior.

---

## Topic map

| Plan topic | Source(s) |
|---|---|
| Retrieval precision and recall | Sources 1, 3, 4 (LlamaIndex, DPR, BEIR) |
| Retrieval ranking quality (MRR, nDCG) | Sources 1, 4 (LlamaIndex MRR; BEIR nDCG@10) |
| Extraction precision, recall, and F1 | See Gaps |
| Citation correctness | Sources 1, 2 (LlamaIndex answer relevance; RAGAS) |
| Groundedness and faithfulness | Sources 1, 2, 6, 7 (LlamaIndex, RAGAS, RAG Survey, CAD) |
| Completeness | Sources 2, 6 (RAGAS context recall; RAG Survey) |
| Structured-output validity | See Gaps |
| Abstention behavior | Source 5 (RGB negative rejection) |
| Consistency | Source 6 (RAG Survey coherence metric) |
| Latency and cost | See Gaps |
| Expert-reviewed reference sets | Source 5 (RGB human-annotated test cases) |
| Hands-on: evaluate against reference set | Sources 1, 2, 5 (LlamaIndex, RAGAS, RGB) |
| Hands-on: adversarial/prompt-injected document | Source 5 (RGB counterfactual robustness) |

## Gaps

- **Extraction precision, recall, and F1:** No verified source was found that specifically covers
  NER or relation extraction evaluation metrics (precision, recall, F1) in the biomedical domain
  within a RAG context. The BioBERT paper (arxiv 1906.08237) covers biomedical NER evaluation
  but its arxiv page could not be successfully fetched. A candidate source is the BLURB
  benchmark (Gu et al., https://microsoft.github.io/BLURB/) covering biomedical NLP benchmarks
  including named entity recognition F1.
- **Structured-output validity metrics:** No verified source covers metrics for measuring
  structured-output schema conformance rate. The Pydantic docs (Source 2 in Cluster 1) describe
  validation errors but not a benchmark or metric for tracking conformance across many runs.
  This gap can be addressed in lesson content by defining a simple conformance rate: (number of
  valid outputs) / (total outputs).
- **Latency and cost metrics:** No verified source covers latency or cost measurement
  methodology for LLM pipelines. The Anthropic token-cost table (Cluster 3, Source 4) provides
  pricing data but not a measurement methodology. A practical note in the lesson content should
  describe timing Python calls with `time.perf_counter` and computing token counts from API
  response `usage` fields.
- **RAGAS detailed metric descriptions:** The RAGAS metrics landing page (Source 2) lists metrics
  but links to per-metric pages that were not fetched. If the lesson uses RAGAS directly, the
  per-metric pages (faithfulness, answer_relevance, context_precision, context_recall) should be
  individually verified at docs.ragas.io.
