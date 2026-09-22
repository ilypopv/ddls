# Course Style Guide

This document is the style bible for **Data-Driven Life Sciences**. Every lesson, exercise, and reference page in this repository should read as if it were written by the same author, following the same pedagogical rhythm. Use this guide before writing new content and while reviewing content written by others.

## 1. Core Pedagogical Principles

The course rests on two principles held in tension, and every lesson should show evidence of both.

**Academic accuracy.** Claims about statistics, machine learning, or clinical-data standards must be technically correct and appropriately qualified. Do not simplify a concept into something misleading just to make it approachable. When a method has known limits (e.g., a metric that misbehaves under class imbalance, a test that assumes independence), say so explicitly rather than letting the reader discover it later.

**Engineering pragmatism.** Every concept must be connected to something a practitioner actually does: a decision made, a check run, a pipeline stage added. Theory is introduced only far enough to justify a concrete practice. If a topic cannot be tied to a hands-on action within the same lesson, it likely belongs in a "further reading" pointer, not in the core material.

In practice, this means:

- Open with the cost of getting something wrong before presenting the correct approach.
- Define terms precisely, once, and reuse the same term consistently afterward — never introduce a synonym for variety.
- Prefer the simplest method that is defensible for the stated goal; introduce complexity only when the simple method demonstrably fails.
- Treat every claim of "this is best practice" as needing a reason, not just an assertion.
- Make trade-offs visible. State when a rule has exceptions instead of presenting it as absolute.

## 2. Standard Lesson Blueprint

Every lesson file follows the same six-part shape, in this order. Section headings in actual lesson files may be phrased naturally, but the underlying structure below must be present.

### 2.1 Learning Objectives

Three to six bullet points, each starting with an action verb ("Validate," "Estimate," "Distinguish," "Build"), stating what the learner can *do* after the lesson — not what they will "understand" or "learn about." Objectives should be checkable: a learner (or an automated check) should be able to look at the finished exercise and confirm the objective was met.

### 2.2 Prerequisites

A short list of specific prior knowledge or completed lessons required before starting. If a prerequisite is a skill rather than a lesson (e.g., "basic SQL joins"), name the skill directly. Do not list vague prerequisites like "some programming experience."

### 2.3 Theoretical Foundations

Introduce the concept in this order:

1. **Motivating scenario.** One or two sentences describing a realistic situation where getting this wrong causes a real problem (a mis-joined table, an inflated accuracy score, an unblinded analysis).
2. **Formal definition.** A precise, self-contained definition, visually set apart (blockquote or bold lead-in), that could be dropped into a glossary without losing meaning.
3. **Mechanism.** How the concept works or is computed, broken into short labeled steps or a small formula, not a single dense paragraph.
4. **Boundaries and trade-offs.** When the concept applies, when it doesn't, and what commonly goes wrong.

### 2.4 Practical / Code Implementation

Show, not just tell. Prefer a **poor-practice vs. improved-practice** pairing over a single "correct" snippet in isolation — the contrast is what makes the lesson stick. Every code block must be preceded by one sentence stating what it demonstrates and followed by one or two sentences explaining what changed and why. See Section 4 for exact code formatting rules.

### 2.5 Real-World Life Sciences Case Study

A short applied scenario grounded in one of the course's domains (clinical-trial data, cheminformatics, or biomedical text/literature). The case study should:

- State a concrete, numbered or measurable outcome (a sample size, an effect size, a threshold), not just a vague narrative.
- Show the concept being applied to a decision a data professional would actually face.
- Avoid inventing named companies, brands, or fictional persona casts. Refer to roles ("the study statistician," "the data engineer reviewing the pipeline") rather than named characters, and refer to organizations generically ("the trial sponsor," "the research team") rather than by invented brand name.

### 2.6 Summary & Exercises

Close every lesson with:

- A **checklist-style summary** ("Before moving on, you should be able to...") of three to six items mirroring the learning objectives.
- One or more **exercises** that require producing an artifact (a script, a validated dataset, a short written interpretation) rather than only answering questions.
- Optionally, two to four **knowledge-check questions** (multiple-choice, multi-select, or true/false), each immediately followed by a one- or two-sentence rationale explaining why the answer is correct — the rationale should teach something even to a learner who answered correctly.

## 3. Markdown Formatting Rules

- Use ATX headings (`#`, `##`, `###`). One `#` H1 per file, matching the lesson title. Do not skip heading levels.
- Segment content aggressively: a new subheading should appear at least every few paragraphs. Long unbroken prose is a signal the section needs to be split.
- Use bullet lists for unordered or parallel items (benefits, risks, criteria). Use numbered lists only for strictly sequential steps.
- Use tables for any comparison across two or more options along multiple attributes (method vs. method, format vs. format). Do not narrate a comparison in prose if a table would make it scannable.
- Set apart formal definitions and key terms using a blockquote (`>`) or bold lead-in, not plain paragraph text.
- Use fenced code blocks with an explicit language tag for every snippet, command, and file excerpt.
- Keep line length reasonable for diffs; wrap prose naturally rather than forcing hard line breaks mid-sentence.

## 4. Code Snippet Conventions

- Every snippet must be runnable in spirit: minimal, self-contained, and using realistic variable and column names drawn from the course's datasets (e.g., `subject_id`, `visit_date`, `lab_value`) rather than placeholders like `foo`/`bar`.
- When contrasting poor and improved practice, label the blocks clearly (e.g., a heading or comment reading "Before" / "After," or "Fragile" / "Robust") and use inline comments to point at the specific flaw or fix — not a generic "# bad" but a comment naming the actual problem (e.g., `# fits the scaler on the full dataset, leaking test information`).
- Preprocessing, validation, and modeling steps shown in code must be reproducible: fixed seeds where randomness is involved, explicit dependencies, no hidden global state.
- Default to Python and the course's standardized toolset (pandas/Polars, DuckDB, Pandera, SciPy/statsmodels, scikit-learn, pytest, Parquet, Quarto) unless a lesson explicitly calls for another language (e.g., a note on SAS transport files).
- Every non-trivial code block is followed by prose explaining intent and outcome — never leave a snippet to speak entirely for itself.

## 5. LaTeX Math Equation Rules

- Use inline math (`$...$`) for short expressions referenced within a sentence, and display math (`$$...$$`) for standalone formulas the reader should pause on.
- Define every symbol the first time it appears, immediately after the equation, in a short list or sentence — never leave a variable unexplained.
- Prefer standard statistical notation (e.g., $\hat{\theta}$ for an estimate, $\alpha$ for significance level, $n$ for sample size) and keep it consistent across all lessons.
- Pair every formula with a one-sentence plain-language restatement of what it computes, so a reader who skips the notation does not lose the meaning.

## 6. Dataset Reference Conventions

- Refer to datasets by role and structure (e.g., "the synthetic clinical-trial dataset," "the subject-level analysis table," "the chemical-property dataset"), not by inventing a proprietary product name.
- The first time a lesson uses a dataset, state its shape: rough size, key entities, and unit of observation (e.g., "one row per subject per visit").
- State known limitations and intended educational use whenever introducing a dataset, consistent with the program's data strategy — every dataset is synthetic or openly licensed, and no real patient data is required or should be implied.
- When showing example rows or schemas, keep examples small enough to read at a glance (fewer than ten rows, fewer than eight columns) and representative rather than exhaustive.

## 7. Naming and Scope Discipline

- Never introduce a fictional company, product, or brand name to frame a scenario. Use role-based and function-based descriptions instead ("the review team," "the pipeline owner").
- Never reference any specific commercial training program, vendor course, or internal tool by name. If a concept was informed by external material, describe the *practice*, not its source.
- Keep scope boundaries explicit: if a lesson intentionally excludes an adjacent topic (e.g., deep learning inside the classical ML lesson), say so in one sentence so learners know it was a deliberate choice, not an oversight.
