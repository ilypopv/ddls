# Sources: Agent Workflow Design

Collection date: 2026-10-28

Covers plan topics: router, retriever, extractor, verifier, and reporter stages; deterministic
workflows vs. open-ended agents; read-only tool interfaces; state and provenance; token, time, and
cost budgets; retry and termination limits; human approval checkpoints; logging for reproducibility.

---

## Sources

### 1. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (Lewis et al., 2020)

- **URL:** https://arxiv.org/abs/2005.11401
- **Type:** paper
- **Summary:** Introduces the RAG architecture pairing a pre-trained seq2seq model (parametric
  memory) with a dense vector index of Wikipedia (non-parametric memory). Two variants are
  compared: RAG-Sequence (same retrieved passages for the whole output) and RAG-Token (different
  passages per token). After fine-tuning on knowledge-intensive NLP tasks, RAG sets state-of-the-
  art on three open-domain QA benchmarks, producing more specific, diverse, and factual text than
  parametric-only baselines.
- **Use in lesson:** Provides the canonical academic foundation for the RAG pipeline architecture;
  establishes the retriever → generator decomposition that maps to the lesson's staged workflow.

---

### 2. Retrieval-Augmented Generation for Large Language Models: A Survey (Gao et al., 2023)

- **URL:** https://arxiv.org/abs/2312.10997
- **Type:** paper
- **Summary:** Surveys RAG across three paradigms: Naive RAG (retrieve-then-read), Advanced RAG
  (pre-retrieval and post-retrieval optimization steps), and Modular RAG (pipeline composition
  with pluggable components). The three core components—retrieval, generation, augmentation—are
  analyzed with current techniques for each. Introduces an evaluation framework and benchmark.
  Identifies robustness, faithfulness, and scalability as open challenges.
- **Use in lesson:** Supports the router/retriever/extractor/verifier/reporter stage model;
  describes Modular RAG, which maps closely to the bounded workflow design the lesson advocates.

---

### 3. ReAct: Synergizing Reasoning and Acting in Language Models (Yao et al., 2022)

- **URL:** https://arxiv.org/abs/2210.03629
- **Type:** paper
- **Summary:** Proposes interleaving reasoning traces with actions in a single LLM prompt.
  Reasoning traces help the model track and update plans; actions fetch information from external
  sources. Evaluated on HotpotQA and FEVER using a Wikipedia search API, ReAct reduces
  hallucination compared to chain-of-thought alone. On ALFWorld and WebShop decision tasks,
  it beats imitation and reinforcement-learning methods by 34% and 10% respectively with only
  one or two in-context examples. Trajectories are more interpretable than baselines.
- **Use in lesson:** Supports "deterministic workflows vs. open-ended agents"; the ReAct
  reasoning-trace design is a building block for explaining why read-only tool interfaces and
  explicit state tracing matter.

---

### 4. Anthropic Tool Use — Overview

- **URL:** https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview
- **Type:** official docs
- **Summary:** Explains the client-tool / server-tool distinction and the multi-turn `tool_use` →
  developer execution → `tool_result` loop. Setting `tool_choice` to `"auto"` lets the model
  decide when to call a tool; `"any"` or a named tool forces a call. The `strict: true` flag
  ensures schema-conformant tool inputs. System-prompt instructions can steer tool-calling
  frequency. Includes a token-cost table for each model at different tool-choice settings.
- **Use in lesson:** Covers "read-only tool interfaces" and "token, time, and cost budgets";
  the token-cost table directly informs budget tracking in the hands-on activity.

---

### 5. Lost in the Middle: How Language Models Use Long Contexts (Liu et al., 2023)

- **URL:** https://arxiv.org/abs/2307.03172
- **Type:** paper
- **Summary:** Tests LLMs on multi-document question answering and key-value retrieval tasks that
  require finding relevant information in long inputs. Performance is highest when the relevant
  information appears at the beginning or end of the context; it drops significantly for content
  placed in the middle, even in models designed for long contexts. The authors conclude that
  current models do not robustly use information throughout long inputs and propose new evaluation
  protocols for long-context models.
- **Use in lesson:** Informs workflow design decisions around context placement and retrieval chunk
  ordering; relevant to the verifier and reporter stages, where evidence excerpts should be
  positioned at the start or end of the prompt rather than buried in the middle.

---

### 6. RAG Abilities Benchmark — RGB (Chen et al., 2023)

- **URL:** https://arxiv.org/abs/2309.01431
- **Type:** paper
- **Summary:** Defines four RAG abilities: noise robustness, negative rejection (refusing to
  answer when the retrieved context contains no useful information), information integration
  (combining across multiple passages), and counterfactual robustness (discarding retrieved
  information that conflicts with established facts). Tests six LLMs on English and Chinese
  corpora. Models handled noise reasonably well but struggled with negative rejection,
  integration, and counterfactual handling.
- **Use in lesson:** Directly supports "retry and termination limits" (negative rejection is the
  counterpart to returning an answer) and "human approval checkpoints" (counterfactual robustness
  failure is a case requiring human review); also supports the hands-on adversarial testing step.

---

## Topic map

| Plan topic | Source(s) |
|---|---|
| Router/retriever/extractor/verifier/reporter stages | Sources 2, 3 (RAG Survey Modular RAG; ReAct) |
| Deterministic workflows vs. open-ended agents | Sources 1, 3 (RAG; ReAct) |
| Read-only tool interfaces | Source 4 (Anthropic tool use — client tools) |
| State and provenance | Sources 2, 3 (RAG Survey; ReAct trajectory logging) |
| Token, time, and cost budgets | Source 4 (Anthropic token-cost table) |
| Retry and termination limits | Source 6 (RGB negative rejection) |
| Human approval checkpoints | Source 6 (RGB counterfactual robustness failures) |
| Logging and reproducibility | Sources 2, 3 (Modular RAG; ReAct trace) |
| Hands-on: retrieve evidence for a question | Sources 1, 2 (RAG, RAG Survey pipeline) |
| Hands-on: abstain when evidence insufficient | Source 6 (RGB negative rejection) |
| Hands-on: log model/prompt/retrieval/latency/cost | Source 4 (Anthropic cost table + tool_use blocks) |
| Hands-on: adversarial/prompt-injected document | Source 6 (RGB robustness testing) |
| Context placement in prompt | Source 5 (Lost in the Middle) |

## Gaps

- **Human-in-the-loop approval patterns:** No verified source covers concrete patterns (e.g.,
  a review queue, a confirmation step, an interrupt signal) for implementing human approval
  checkpoints in an LLM pipeline. The ReAct paper (Source 3) describes interpretable trajectories
  but not approval gates. An industry blog post or framework documentation (LangGraph human-
  in-the-loop, or LlamaIndex workflow review nodes) would fill this gap.
- **Deterministic vs. probabilistic workflow orchestration:** The plan distinguishes bounded
  deterministic workflows from open-ended agents. No verified source provides a clear technical
  definition of this boundary. The RAG Survey (Source 2) describes Naive vs. Modular RAG but
  does not use the deterministic/probabilistic framing. A definitional source should be added.
- **Retry and back-off logic:** No specific source covers retry budgets, exponential back-off, or
  circuit-breaker patterns for LLM API calls. These are standard engineering patterns not
  specific to LLMs; a link to the relevant section of the Anthropic or OpenAI API error-handling
  docs would fill this gap.
