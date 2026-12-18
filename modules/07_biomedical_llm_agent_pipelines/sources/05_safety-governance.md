# Sources: Safety and Governance

Collection date: 2026-10-28

Covers plan topics: PII and PHI exposure; external model-provider risks; prompt injection in
retrieved documents; unsupported biomedical claims; access control and auditability; human review
for consequential uses; distinguishing evidence support from medical advice.

---

## Sources

### 1. OWASP Top 10 for LLM Applications (2025)

- **URL:** https://genai.owasp.org/llm-top-10/
- **Type:** guide (non-profit standard)
- **Summary:** Lists the 2025 OWASP Top 10 risks for LLM applications: (LLM01) Prompt Injection,
  (LLM02) Sensitive Information Disclosure, (LLM03) Supply Chain, (LLM04) Data and Model
  Poisoning, (LLM05) Improper Output Handling, (LLM06) Excessive Agency, (LLM07) System Prompt
  Leakage, (LLM08) Vector and Embedding Weaknesses, (LLM09) Misinformation, and (LLM10) Unbounded
  Consumption. Prompt injection (LLM01) covers unintended model behavior from user or retrieved
  content. Sensitive information disclosure (LLM02) covers PHI/PII exposure. Excessive agency
  (LLM06) covers systems granted more autonomy than needed.
- **Use in lesson:** Provides a comprehensive, citable taxonomy of LLM safety risks; directly
  covers prompt injection, PHI exposure, and excessive agency—three of the safety topics
  explicitly listed in the lesson plan.

---

### 2. Indirect Prompt Injection Attacks (Greshake et al., 2023)

- **URL:** https://arxiv.org/abs/2302.12173
- **Type:** paper
- **Summary:** Introduces "Indirect Prompt Injection," where adversaries hide instructions in
  data that an LLM-integrated application retrieves, enabling attacks without direct access to
  the system. Demonstrates attacks on Bing's GPT-4-powered Chat and code-completion engines,
  and on synthetic GPT-4 applications. Achieved actions include data theft, code execution,
  and contamination of retrieved information. A taxonomy of attack types (active, passive,
  user-driven, environment-driven) is provided. The abstract notes that "effective mitigations
  of these emerging threats are currently lacking" at the time of publication.
- **Use in lesson:** Provides the canonical source for "prompt injection in retrieved documents"
  —specifically the indirect injection scenario where malicious instructions arrive via the
  document corpus rather than the user prompt. Directly supports the adversarial testing step
  in the hands-on activity.

---

### 3. HIPAA Breach Notification Portal — HHS Office for Civil Rights

- **URL:** https://ocrportal.hhs.gov/ocr/breach/breach_report.jsf
- **Type:** official docs (U.S. government)
- **Summary:** The HHS Office for Civil Rights investigates HIPAA breaches of unsecured Protected
  Health Information (PHI) affecting 500 or more individuals. Under the HIPAA Breach Notification
  Rule, a breach is "the acquisition, access, use, or disclosure of protected health information
  in a manner not permitted" under the Privacy Rule. Breaches must be reported to OCR; smaller
  breaches may be investigated based on enforcement priorities. Records of 42 CFR Part 2
  (substance-use records) must be reported separately.
- **Use in lesson:** Covers "PII and PHI exposure"; provides the official regulatory definition
  of a HIPAA breach and the scope of the Privacy Rule's protections—essential context for
  teaching why biomedical LLM pipelines must not expose PHI.

---

### 4. Hugging Face Model Cards

- **URL:** https://huggingface.co/docs/hub/en/model-cards
- **Type:** official docs
- **Summary:** Describes model cards as documentation files encoding a model's intended uses,
  limitations, biases, training data, license (using SPDX identifiers or a custom license_name
  + license_link), and evaluation results. License metadata is displayed on the model page and
  enables license-based filtering across the Hub. The card specification is based on Mitchell et
  al. (2018). Model cards support discoverability, reproducibility, and responsible sharing.
- **Use in lesson:** Covers "external model-provider risks" and "access control"; teaches
  learners to check the license and intended-use sections before selecting a hosted or
  open-weight model for a biomedical application.

---

### 5. GPT-4 Technical Report (OpenAI, 2023)

- **URL:** https://arxiv.org/abs/2303.08774
- **Type:** paper (technical report)
- **Summary:** Reports that GPT-4 is a large multimodal Transformer pre-trained to predict the
  next token and then aligned with post-training. Post-training alignment improves factuality and
  adherence to desired behavior. The model reaches human-level performance on several professional
  and academic benchmarks. The report describes infrastructure for predictable scaling. Safety and
  high-stakes use cases (medicine) are mentioned in broad terms; the full details are in the
  companion system card rather than the arxiv abstract.
- **Use in lesson:** Supports the discussion of "external model-provider risks"—the gap between
  benchmark performance and high-stakes deployment; illustrates why claimed model capabilities
  must be evaluated in the specific domain rather than trusted from general benchmarks.

---

### 6. NCBI BioNLP Research Group

- **URL:** https://www.ncbi.nlm.nih.gov/research/bionlp/
- **Type:** official docs
- **Summary:** Documents the NLM BioNLP group's TrialGPT tool for patient-to-trial matching using
  LLMs, alongside annotation tools (PubTator), entity recognition (TaggerOne), and embedding
  models (MedCPT). TrialGPT is an example of a bounded, task-specific biomedical LLM application
  deployed by a government research body with domain constraints and open code. The group provides
  open-access datasets including ChestX-ray14.
- **Use in lesson:** Provides a real-world example of a bounded biomedical LLM tool (TrialGPT)
  with domain constraints and human oversight, relevant to "human review for consequential uses"
  and "distinguishing evidence support from medical advice."

---

### 7. OWASP LLM Top 10 — Excessive Agency (LLM06)

- **URL:** https://genai.owasp.org/llm-top-10/
- **Type:** guide (non-profit standard)
- **Summary:** Excessive Agency (LLM06) occurs when an LLM-based system is granted more
  functionality, permissions, or autonomy than required for the task. The risk is that the model
  takes actions with unintended consequences. Mitigations include using the minimum necessary
  permissions (read-only by default), requiring human confirmation before consequential actions,
  limiting tool scope, and monitoring for unusual patterns.
- **Use in lesson:** Directly supports "access control," "human review for consequential uses,"
  and the lesson's core design principle of bounded rather than open-ended agents. The principle
  of least privilege (read-only tools) maps directly to the hands-on activity design.

Note: This is the same URL as Source 1. It is listed separately here because the lesson plan
explicitly separates excessive-agency controls from general prompt-injection risks. In the lesson,
Source 1 and Source 7 may be cited together from a single reference.

---

## Topic map

| Plan topic | Source(s) |
|---|---|
| PII and PHI exposure | Sources 1, 3 (OWASP LLM02; HHS HIPAA breach portal) |
| External model-provider risks | Sources 4, 5 (HuggingFace model cards; GPT-4 report) |
| Prompt injection in retrieved documents | Sources 1, 2 (OWASP LLM01; Indirect Prompt Injection) |
| Unsupported biomedical claims | Sources 1, 6 (OWASP LLM09 Misinformation; TrialGPT bounds) |
| Access control and auditability | Sources 3, 7 (HIPAA; OWASP Excessive Agency) |
| Human review for consequential uses | Sources 6, 7 (TrialGPT; OWASP Excessive Agency) |
| Distinguishing evidence support from medical advice | Sources 5, 6 (GPT-4 risks; TrialGPT design) |
| Hands-on: adversarial/prompt-injected document | Source 2 (Indirect Prompt Injection) |
| Hands-on: audit logging | Source 3 (HIPAA accountability requirement) |
| Hands-on: read-only tool interfaces | Source 7 (OWASP Excessive Agency — minimum permissions) |

## Gaps

- **HIPAA Privacy Rule full text:** The HHS HIPAA Privacy Rule page
  (https://www.hhs.gov/hipaa/for-professionals/privacy/index.html) and the HealthIT.gov HIPAA
  page both returned HTTP 403 or 404 during collection. The breach portal (Source 3) provides the
  regulatory definition of a breach but does not describe the full scope of PHI categories
  (18 HIPAA identifiers) or the Research Exception. A verified source for the 18 PHI identifiers
  should be added—a candidate is the NIH Research Privacy page at
  https://privacyruleandresearch.nih.gov/ (timed out during collection; retry recommended).
- **De-identification methods (Safe Harbor and Expert Determination):** The lesson scope includes
  PHI exposure risks; a source covering the two HIPAA de-identification standards would strengthen
  the mitigation discussion. The HHS guidance on de-identification
  (https://www.hhs.gov/hipaa/for-professionals/privacy/special-topics/de-identification/index.html)
  was not fetched; instructors should verify it.
- **Access control patterns for LLM applications:** No verified source covers concrete access
  control patterns (role-based access, audit logs, data segregation) specifically for LLM
  pipelines. The OWASP LLM Top 10 covers the principle but not implementation patterns.
  An application-level security guide (e.g., NIST AI RMF) would fill this gap.
- **Concrete case study of biomedical LLM safety failure:** No verified published account with
  concrete numbers (e.g., percentage of hallucinated citations, patient-impact counts) was found
  that documents a real biomedical LLM failure. The OWASP taxonomy and the Indirect Prompt
  Injection paper (Source 2) provide analytical frameworks but not a case study. The lesson plan
  calls for a real-world case study; one should be identified from the published literature or
  replaced with a well-documented synthetic scenario.
