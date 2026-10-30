---
title: Biomedical LLM Agent Pipelines
estimated_duration: "~3.5 hours"
prerequisites:
  - "Lesson 6: Evaluation, Leakage, and Uncertainty"
domain_focus: Biomedical literature and trial-record retrieval
---

# Lesson 7: Biomedical LLM Agent Pipelines

## Learning Objectives

- Explain why a bounded, evidence-grounded workflow is preferred over an unconstrained autonomous agent for biomedical use cases.
- Build a retrieval pipeline over a biomedical document collection with citations back to source passages.
- Produce schema-validated, structured outputs from a language model, including explicit abstention when evidence is insufficient.
- Evaluate a retrieval-and-generation workflow for groundedness, faithfulness, and citation correctness.
- Identify safety and governance risks specific to biomedical language-model applications.

## Prerequisites

- Completion of Lesson 6

## Theoretical Foundations

### LLM Application Foundations

A biomedical research team feeds a 50-page clinical-trial report into their literature assistant and asks it to summarize adverse-event rates. The model produces a confident, well-structured answer — but the data table it "cites" appears nowhere in the retrieved text. What happened is invisible to anyone reading the output: the relevant table occupied pages 31–34, and by the time those pages were included in the prompt, the model had silently discarded the earlier sections to stay within its limit. The citation looks authoritative; the underlying number is fabricated.

To understand why this happens — and design a pipeline that prevents it — you need five building blocks: the **context window** (what the model can see), the **generation loop** (how it processes that input), **structured outputs** (how to make results reliable enough to traverse a pipeline), **tool calling** (how to give the model access to information outside its context), and the **deployment decision** (where the model runs, and why that matters for biomedical data).

#### The context window is a hard budget

> **Context window:** The maximum number of tokens a language model can attend to in a single forward pass. Tokens are the model's unit of computation — roughly 0.75 words on average in English biomedical text, though chemical names and clinical codes tokenize less efficiently. Everything the model knows at inference time — system prompt, retrieved passages, conversation history, and the query — must fit within this budget. Content that exceeds the limit is truncated, never flagged.

A model with a 200,000-token context window can hold roughly 150,000 words of prose — about the length of this entire course. That sounds generous until you consider that a single clinical study report can exceed 100 pages, that a retrieval pipeline may retrieve several such documents simultaneously, and that the system prompt, output schema, and conversation history all compete for the same budget. Every design decision downstream — how many documents to retrieve, how large a chunk to pass, whether to include few-shot examples — is ultimately a token-budget decision.

Knowing that the budget is hard and silent tells us *why* the fabricated citation happened. But to know *how* to prevent it, we need to understand what actually happens inside that budget — how the model turns tokens into output.

#### Tokenization and the generation loop

Language models do not read characters or words. They read **tokens** — variable-length byte sequences produced by a learned tokenizer. The same surface text tokenizes very differently: "aspirin" is typically one token; "acetylsalicylic acid" is four. This matters for two concrete reasons:

1. **Cost and latency** are proportional to token count, not word count. A prompt containing a full 200-record abstract list may cost twenty times more than a prompt containing only the top-5 retrieved passages.
2. **Truncation is silent.** Most inference APIs truncate input to the context limit without raising an error. A retrieval pipeline that does not count tokens before sending a request may silently lose the very evidence it was built to surface.

The generation loop itself follows a simple sequence:

1. The full prompt (system message + retrieved context + user query) is tokenized into a sequence of integer IDs.
2. The model computes attention over this sequence and produces a probability distribution over the next token.
3. One token is sampled, appended to the sequence, and the process repeats until a stop token is produced.

One architectural consequence deserves emphasis: nothing in this loop distinguishes "retrieved evidence" from "system instruction" from "user query." The model attends to all of them as a single flat sequence. This is the root cause of prompt injection vulnerabilities covered in the Safety section — and it is also why what the model generates can look completely different from one run to the next, depending on what patterns it has seen in training.

That variability is the next problem to solve. If the model can return a JSON object on one call, a markdown table on the next, and a paragraph on a third — all for the same query — the rest of the pipeline has no stable surface to parse. Structured outputs fix this.

#### Structured outputs and schema enforcement

**Structured output** constrains generation so the model must produce tokens that form a valid instance of a declared schema. Two mechanisms are in common use:

- **JSON Schema enforcement** (available in most hosted APIs): the model is constrained at the token-sampling level. The response is guaranteed to parse as valid JSON matching the schema, or the API raises an error.
- **Pydantic model validation**: a `BaseModel` subclass declares field names, types, and constraints; the model's text output is parsed and validated on receipt. If validation fails, an exception is raised and can be caught for retry.

```python
from pydantic import BaseModel

class ClinicalExtraction(BaseModel):
    primary_endpoint: str
    p_value: float | None
    abstained: bool
    abstention_reason: str | None
```

Schema enforcement trades a modest latency increase — roughly 10–30% in common implementations — for a large reliability gain: downstream code can reference `.p_value` without defensive parsing. It also makes the pipeline's contract explicit: if you change the schema, every caller that depends on it breaks loudly at the boundary, not silently somewhere downstream.

Structured output solves the *form* problem — the model now reliably returns something the pipeline can parse. But it does not solve the *knowledge* problem: a model with a fixed context window can only reason about what is already in its prompt. If the answer requires a live lookup — a current MeSH term, a passage from an index, a regulatory definition — the model needs a way to request it. That is what tool calling provides.

#### Tool calling

A language model cannot query a database, retrieve a document, or look up a controlled term on its own — it can only generate text. **Tool calling** extends this by giving the model a declared set of external functions it can request. The round-trip:

1. The developer declares tools with JSON schemas describing names and parameters.
2. The model, when it determines a tool is needed, emits a structured tool-call request rather than a response.
3. The caller executes the function and returns the result as a new message.
4. The model incorporates the result and continues generating.

In a biomedical evidence pipeline, the tool set might include:

- `retrieve_passages(query: str, top_k: int) → list[Passage]` — the retrieval index
- `lookup_mesh(term: str) → MeshEntry` — controlled vocabulary lookup
- `validate_citation(claim: str, passage_id: str) → bool` — citation grounding check

The model orchestrates these tools; the developer controls what they can access. This matters: a tool that can read only a curated index behaves very differently from one that can execute arbitrary web searches. The bounded scope is a safety choice, not just an engineering one.

Together, the context window, generation loop, structured outputs, and tool calling define *how* the model behaves. There is one more question: *where* it runs — and for any application touching biomedical data, that question has compliance implications that must be answered before any of the above is implemented.

#### Hosted API versus locally deployed model

| Dimension | Hosted API | Local deployment |
|---|---|---|
| Query privacy | Queries and context leave the organization | Queries stay on-premises |
| Licensing | Provider controls weights; no parameter access | Open-weight licenses vary — audit before use |
| Reproducibility | Provider may update the model without notice | Model version is pinned and auditable |
| Compute cost | Pay-per-token; no hardware investment | Upfront hardware cost; low marginal cost at scale |
| Context window | Provider sets the limit | Limit depends on available GPU memory |
| Maintenance | Provider handles infrastructure | Team owns runtime, updates, and security patches |

For biomedical applications handling any data derived from patient records, the "queries leave the organization" row is the first compliance question — before model selection, before pipeline design. The practical implication for code: keep the model call behind a thin interface so the hosted-vs.-local decision stays a configuration choice and not something baked into every function that touches the model. In the code section, we will build and run a real working pipeline using this pattern — small enough to run locally, but representative of what a production evidence assistant does at each stage.

#### Boundaries and trade-offs

- **Context-window limits drive chunking design.** How a document is split determines whether the evidence a question needs lands in the same retrievable unit. Getting this wrong is a retrieval failure, not a model failure — the next section covers it directly.
- **Schema constraints reduce hallucination risk but add latency.** For pipelines with strict response-time budgets, this trade-off must be measured, not assumed.
- **Token cost is a first-class output.** A pipeline retrieving 20 passages per query may cost 10× more than one retrieving 5, with similar quality. Evaluation must include cost per query alongside accuracy.
- **Provider-neutral interfaces enable compliance flexibility.** Hardcoding a specific provider's SDK makes it difficult to switch to a locally deployed model when data-handling requirements change.

This section intentionally excludes LLM fine-tuning and training from scratch — both require resources and evaluation methodology outside the scope of a bounded evidence-retrieval workflow.

### Biomedical Retrieval

_Placeholder: cover biomedical literature and trial records as source material, document parsing, chunking and metadata, lexical and embedding retrieval, hybrid retrieval, reranking, citations and evidence excerpts, and abstention when evidence is insufficient._

### Agent Workflow Design

_Placeholder: define a bounded workflow using router, retriever, extractor, verifier, and reporter stages; contrast deterministic workflows with open-ended agents; cover read-only tool interfaces, state and provenance, token/time/cost budgets, retry and termination limits, human approval checkpoints, and logging for reproducibility._

### Evaluation

_Placeholder: cover retrieval precision/recall/ranking quality, extraction precision/recall/F1, citation correctness, groundedness and faithfulness, completeness, structured-output validity, abstention behavior, consistency, latency and cost, and the use of expert-reviewed reference sets._

### Safety and Governance

_Placeholder: cover PII/PHI exposure, external model-provider risks, prompt injection in retrieved documents, unsupported biomedical claims, access control and auditability, human review for consequential uses, and the distinction between evidence support and medical advice._

## Practical / Code Implementation

_Placeholder: show a poor-practice retrieval-augmented workflow (no citations, no abstention, unstructured output) alongside an improved-practice workflow (schema-validated output, evidence excerpts, explicit abstention, budgets and logging), per the style guide's code conventions._

## Real-World Life Sciences Case Study

_Placeholder: a scenario in which a biomedical evidence assistant is tested against an adversarial or prompt-injected document, and how the bounded workflow's safeguards respond._

## Summary & Exercises

### Summary Checklist

- [ ] I can explain why this workflow is bounded rather than open-ended.
- [ ] I can produce a schema-validated answer with evidence excerpts and citations.
- [ ] I can make the workflow abstain when evidence is insufficient.
- [ ] I can name at least two safety risks specific to biomedical LLM use and their mitigations.

### Exercises

_Placeholder: learners build a biomedical evidence assistant over an openly licensed or synthetic document collection that loads documents and metadata, builds a retrieval index, retrieves evidence for a question, produces a schema-validated answer with evidence excerpts and source identifiers, uses a controlled metadata or terminology tool, abstains when evidence is insufficient, logs model/prompt/retrieval/latency/cost information, is evaluated against a small reference set, and is tested against an adversarial or prompt-injected document._

### Scope Boundary

This lesson excludes autonomous diagnosis or treatment recommendations, autonomous web browsing, automatic execution of generated code, multi-agent simulations, training a language model from scratch, production clinical deployment, regulatory qualification, and unrestricted access to sensitive records.

### Knowledge Check

_Placeholder: 2-4 multiple-choice / true-false questions, each followed by a short rationale._
