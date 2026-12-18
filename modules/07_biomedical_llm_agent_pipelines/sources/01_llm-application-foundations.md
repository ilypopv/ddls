# Sources: LLM Application Foundations

Collection date: 2026-10-28

Covers plan topics: tokens and context windows, embeddings and generation, prompting and few-shot
examples, structured outputs, schema validation, tool calling, hosted vs. locally deployed models,
model and dataset licensing considerations.

---

## Sources

### 1. OpenAI Embeddings Guide

- **URL:** https://developers.openai.com/api/docs/guides/embeddings
- **Type:** official docs
- **Summary:** Explains text embeddings as vectors of floating-point numbers that measure semantic
  relatedness. Covers the input token limit (8,192 tokens) for current embedding models,
  vector dimensionality (1,536 for `text-embedding-3-small`; 3,072 for `text-embedding-3-large`),
  the `dimensions` parameter for shortening vectors, billing per input token, and cosine similarity
  as the recommended distance measure. Use cases listed include search, clustering, recommendations,
  anomaly detection, and classification.
- **Use in lesson:** Directly supports the "tokens and context windows" and "embeddings and
  generation" sub-topics; provides concrete numbers for context-window limits and embedding sizes
  that learners can reference when building the retrieval index in the hands-on activity.

---

### 2. Pydantic Data Validation Docs — Get Started

- **URL:** https://pydantic.dev/docs/validation/latest/get-started/
- **Type:** official docs
- **Summary:** Describes Pydantic as a widely used Python data validation library that uses
  type-annotated `BaseModel` classes. The Rust-based core validates and coerces incoming data,
  raises a `ValidationError` that lists every problem, and can export a JSON Schema from any
  model. Explains the lax/strict distinction (lax coerces compatible types; strict does not).
  Pydantic is the course's standard tool for structured LLM output validation.
- **Use in lesson:** Covers "structured outputs" and "schema validation"; directly supports the
  hands-on step that requires a schema-validated answer.

---

### 3. OpenAI Structured Outputs Guide

- **URL:** https://developers.openai.com/api/docs/guides/structured-outputs
- **Type:** official docs
- **Summary:** Describes how Structured Outputs constrains a model's JSON response to a
  developer-supplied JSON Schema. Setting `strict: true` enforces that required keys are present
  and enum values are valid—unlike JSON mode, which only guarantees valid JSON syntax without
  schema adherence. Covers the `text.format` parameter and function-calling integration. Worked
  examples include data extraction, UI generation, and moderation.
- **Use in lesson:** Supports "structured outputs" and "schema validation"; illustrates the
  distinction between valid JSON and schema-validated output—a key conceptual point in the lesson.

---

### 4. Anthropic Tool Use — Overview

- **URL:** https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview
- **Type:** official docs
- **Summary:** Explains tool use (function calling) as a mechanism for Claude to call
  developer-defined or Anthropic-provided functions. Covers client tools (run in the developer's
  application, returning `tool_use` and `tool_result` blocks) vs. server tools (run on Anthropic's
  infrastructure). Shows the full round-trip: tool definition with `input_schema`, `tool_use`
  response block, developer execution, and `tool_result` submission. Includes token-cost tables
  per model and guidance on steering tool-calling frequency via system prompts.
- **Use in lesson:** Directly covers "tool calling"; provides a practical reference for wiring the
  controlled terminology or metadata tool in the hands-on activity.

---

### 5. Anthropic Prompt Engineering Best Practices

- **URL:** https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- **Type:** official docs
- **Summary:** Comprehensive model-specific guide covering prompt clarity, few-shot examples,
  XML structuring, role prompting, chain-of-thought / extended thinking, and agentic system
  design patterns. Organized into model-specific guidance for current Claude models, general
  techniques, and migration notes. Links to an interactive tutorial and a metaprompt generator.
- **Use in lesson:** Supports "prompting and few-shot examples"; gives learners a practical
  reference for prompt design when building the evidence assistant in the hands-on activity.

---

### 6. Prompting Guide — Few-Shot Prompting

- **URL:** https://www.promptingguide.ai/techniques/fewshot
- **Type:** guide
- **Summary:** Defines few-shot prompting as placing a small number of demonstrations in the
  prompt so the model can learn a task in context. Cites Brown et al. (2020) GPT-3 results;
  notes that label space, input distribution, and format all affect performance. Shows that
  even random labels with a consistent format can still guide output. Flags the key limitation:
  few-shot prompting fails on multi-step reasoning, where chain-of-thought is preferred.
- **Use in lesson:** Supports "prompting and few-shot examples"; provides the canonical definition
  and caveat (not effective for complex reasoning) that learners need to know when designing
  prompts for the evidence assistant.

---

### 7. Hugging Face Hub — Model Cards

- **URL:** https://huggingface.co/docs/hub/en/model-cards
- **Type:** official docs
- **Summary:** Describes model cards as Markdown files that accompany models on the Hub.
  Required sections include intended use and limitations, training parameters, training datasets,
  and evaluation results. YAML metadata encodes license (standard SPDX identifiers or a custom
  `license_name` + `license_link`), dataset references, pipeline tags, and CO₂ emissions.
  The license field is displayed on the model page and enables Hub-wide license filtering.
- **Use in lesson:** Covers "model and dataset licensing considerations"; teaches learners how to
  read a model card to assess whether a model is licensed for the intended use before deploying
  it in the evidence assistant.

---

## Topic map

| Plan topic | Source(s) |
|---|---|
| Tokens and context windows | Source 1 (OpenAI Embeddings Guide) |
| Embeddings and generation | Source 1 (OpenAI Embeddings Guide) |
| Prompting and few-shot examples | Sources 5, 6 (Anthropic best practices; Prompting Guide) |
| Structured outputs | Sources 2, 3 (Pydantic; OpenAI Structured Outputs) |
| Schema validation | Sources 2, 3 (Pydantic; OpenAI Structured Outputs) |
| Tool calling | Source 4 (Anthropic Tool Use) |
| Hosted vs. locally deployed models | Sources 1, 4 (token limits; server vs. client tools) |
| Model and dataset licensing | Source 7 (Hugging Face Model Cards) |
| Hands-on: schema-validated answer | Sources 2, 3 (Pydantic; OpenAI Structured Outputs) |
| Hands-on: controlled terminology tool | Source 4 (Anthropic Tool Use) |
| Hands-on: log model and cost info | Source 4 (token-cost tables) |

## Gaps

- **Token counting specifics for open-weight models:** Sources 1 and 4 cover token limits for
  hosted APIs (OpenAI, Anthropic). There is no verified source explaining how to count tokens
  for locally deployed models (e.g., Llama, Mistral). The lesson should flag this as model-
  specific and refer learners to each model's documentation.
- **Locally deployed models (Ollama, llama.cpp):** No verified source covers deployment of
  open-weight models locally. Instructors may want to add a source from Ollama docs
  (https://ollama.com/docs) once verified.
- **OpenAI Structured Outputs source is provider-specific:** The lesson is intended to be
  provider-neutral (course plan section 9). The Pydantic source (Source 2) is provider-neutral;
  Sources 3 and 4 are vendor docs included for concreteness. Instructor should add equivalent
  structured-output documentation from at least one other provider.
