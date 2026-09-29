# Lesson 4: Statistics and Experimental Design for Life Sciences

## Part 1 — Theoretical Foundations

> **Scope of this part.** This reading covers the conceptual and statistical foundations for working with clinical and biological data — the vocabulary, reasoning, and common failure modes. Practical/code implementation and a real-world case study are covered in later parts of this lesson.

## Introduction: The Reality of Biological Data

When we first learn statistics, we are usually handed pristine datasets. A coin is flipped, a die is rolled, or a perfectly normally distributed set of heights is analyzed. Working with clinical and biological data is fundamentally different: it is inherently noisy, expensive to collect, and heavily influenced by variables we cannot always see or control. A poorly designed trial or a mishandled missing-data pattern does not just produce a wrong number — it can make an ineffective drug look effective, or hide a real biological signal entirely.

Whether you are analyzing patient responses to a new therapeutic or looking at gene expression across thousands of cells, the underlying challenge is the same: **separating the true biological signal from the technical and environmental noise**. This reading equips you with the statistical reasoning needed to design robust experiments, interpret results responsibly, and handle the inevitable messiness of real-world data.

---

## 1. The Language of Clinical Trials

Before we can calculate a mean or a p-value, we have to define exactly what — and who — we are measuring.

### Populations vs. Samples

> **Population** — the entire group of individuals we want to draw conclusions about (e.g., all adults globally with Type 2 Diabetes).
> **Sample** — the specific, smaller group of patients actually enrolled in our study, drawn from that population because testing everyone is impossible.

The core tension in clinical statistics is determining whether our sample accurately represents our population. If our trial only enrolls patients from a single urban hospital, our sample might skew younger and have different baseline health characteristics than the global population. This discrepancy limits how well our findings generalize.

### Variables, Outcomes, and Endpoints

A trial can improve a measured variable without meeting its clinical endpoint — the two are related but not interchangeable. It is vital to distinguish between what we physically measure and how we define success:

| Term | Definition | Example |
|---|---|---|
| **Variable** | Any characteristic we measure | Heart rate, gene expression level, age |
| **Outcome** | The broad biological or clinical result we care about | Patient survival, tumor shrinkage |
| **Endpoint** | The specific, predefined, measurable criterion used to evaluate the outcome | "Progression-Free Survival at 12 months"; "Reduction in systolic blood pressure by ≥ 10 mmHg" |

---

## 2. Measuring and Inferring: Beyond the P-Value

Once we have our data, our first instinct is often to immediately test for statistical significance. Responsible data science requires a more nuanced approach.

### Descriptive Statistics and Visualization

Always look at your data before applying a model. Summary statistics (mean, median, standard deviation) are useful, but they can hide underlying distributions. Plotting histograms, box plots, or scatter plots lets you instantly spot skewed distributions, unexpected bimodal patterns, or severe outliers.

> In biological data, an outlier might be a sequencing error — or it might be the most interesting patient in the cohort. Deleting it without investigation risks discarding your most important finding.

### Effect Sizes and Confidence Intervals

A trial can report a "statistically significant" result that is clinically meaningless — for example, a multi-million dollar clinical trial proving a drug lowers blood pressure by 0.5 mmHg with a p-value of 0.001. The result is statistically significant, but practically worthless.

> **P-value** — the probability of observing data at least this extreme if there were, in reality, no difference between the treatment and control groups. It tells you *whether* an effect is likely real; it says nothing about *how large or clinically relevant* that effect is.

This is why modern life science emphasizes two additional quantities alongside the p-value:

- **Effect size** — how large is the difference? (e.g., the drug lowered blood pressure by 15 mmHg, or the gene was upregulated 4-fold)
- **Confidence interval (CI)** — how precise is our estimate? A 95% CI of $[12, 18]$ mmHg means we are highly confident the true effect lies in that range.

Reporting the effect size and its CI alongside the p-value is what turns "an effect exists" into "here is how big it is, and how sure we are."

---

## 3. Experimental Design and Bias

The best statistical analysis in the world cannot rescue a poorly designed experiment.

### Controlling the Environment

To isolate the effect of a treatment, we have to ensure our treatment and control groups are as identical as possible.

- **Randomization** — assigning patients to groups randomly ensures that unmeasured traits (like underlying genetics or diet) are evenly distributed between groups.
- **Blocking and stratification** — sometimes pure randomization isn't enough. If we know gender heavily impacts our disease model, we might stratify our random assignment so both groups end up with the exact same male-to-female ratio.

### Confounding and Selection Bias

Suppose older patients are more likely to be prescribed a standard treatment, and older patients also have naturally higher blood pressure. Analyzed naively, the data would falsely suggest that the *treatment* causes higher blood pressure — when age is actually driving both.

> **Confounding variable** — an unmeasured (or unadjusted-for) third factor that influences both the treatment assignment and the clinical outcome, creating a false correlation between the two.

When we know a confounder exists, we can apply **covariate adjustment** — using statistical models (such as multiple regression) to mathematically hold the confounder constant, isolating the true effect of the drug.

---

## 4. When Data Gets Messy

Biological data is prone to structural artifacts. Knowing how to adjust for them is what separates a good analyst from a great one.

### Multiple Testing and False-Discovery Control

Imagine testing 20,000 genes in a single-cell RNA-sequencing dataset to see which respond to a drug. At a standard significance threshold of $p < 0.05$, you are accepting a 5% false-positive rate *per test*. Across 20,000 independent tests, that means roughly **1,000 "significant" genes will emerge by chance alone** — before any real biology is involved.

Correcting for this requires false-discovery control. The two standard approaches trade strictness for statistical power:

| Method | Approach | Behavior | Best suited for |
|---|---|---|---|
| **Bonferroni correction** | Divides the significance threshold by the number of tests | Very conservative; strongly controls false positives | Small numbers of tests, or when a single false positive is very costly |
| **Benjamini-Hochberg (BH) procedure** | Controls the expected proportion of false positives among all findings called significant | Less conservative; preserves more true signals | Genomics and broad exploratory screens with thousands of tests |

The quantity BH controls is the **False Discovery Rate (FDR)** — ensuring that among all results we claim are significant, only a small, known percentage (e.g., 5%) are actually false positives.

### Batch and Site Effects

In large-scale studies, data is rarely collected all at once — samples may be processed on different days, sequenced on different machines, or collected across multiple hospitals. If Hospital A calibrates its blood tests slightly differently than Hospital B, an analysis can end up clustering patients by *which hospital they visited* rather than by their actual disease state.

> **Batch effect (or site effect)** — non-biological variance introduced by logistical or technical differences in how and where samples were collected or processed, which can masquerade as a biological signal if left unadjusted.

Recognizing and statistically adjusting for batch effects is a critical step in data preprocessing, before any biological interpretation of the results.

---

## 5. The Missing Data Problem

In a perfect world, our datasets are complete rectangles. In clinical reality, patients miss appointments, sensors run out of battery, and people drop out of trials. Missing data isn't just an empty cell in a dataframe — it is a **mechanism you have to decode**, because the wrong handling can silently bias your conclusions.

There are three mechanisms of missingness, in order of increasing risk:

- **Missing Completely at Random (MCAR)** — the missingness has nothing to do with the patient (e.g., a blood sample was accidentally dropped on the lab floor). You can safely drop these rows without biasing your results, though you lose statistical power.
- **Missing at Random (MAR)** — the missingness is related to a variable you *did* measure. For example, older patients might be less likely to complete a digital follow-up survey. Because age is recorded, you can use statistical imputation or adjust your model to account for this demographic skew.
- **Missing Not at Random (MNAR)** — the most dangerous case: the missingness depends on the *unobserved value itself*. In a depression-medication trial, patients experiencing the most severe episodes may be the ones who drop out and stop reporting data. Simply deleting those rows makes the drug look artificially effective, because the worst outcomes have vanished from the dataset.

> Handling MNAR requires deep clinical context and advanced modeling — a reminder that data science in the life sciences is never just about code. It is about deeply understanding the biology and the human reality behind the numbers.
