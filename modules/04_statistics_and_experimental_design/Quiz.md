# Lesson 4 Knowledge Check: Statistics and Experimental Design

Test your understanding of the concepts from this lesson — statistical vs. practical significance, missing-data mechanisms, multiple-testing correction, confounding, and experimental design. Each question is followed by a collapsible answer with feedback on **every** option, including the incorrect ones, so you learn something even from a wrong guess.

---

### Question 1

A clinical trial demonstrates that a new weight-loss drug reduces patient weight by an average of 0.1 kg over six months, with a p-value of $p < 0.001$. How should this result be interpreted?

- **A)** It has practical significance but lacks statistical significance.
- **B)** It has statistical significance but lacks practical significance.
- **C)** It is a highly successful clinical endpoint and the drug should be universally prescribed.
- **D)** The p-value is too high to draw any conclusions about the drug's effect.

<details>
<summary>Show answer & rationale</summary>

**Correct answer: B**

- **A)** Backward! A 0.1 kg loss is tiny (not practical), but the low p-value means it's statistically significant.
- **B)** ✅ Spot on. We are very confident ($p < 0.001$) that the drug does almost nothing (0.1 kg).
- **C)** Not quite. 100 grams of weight loss over six months wouldn't meet any meaningful clinical endpoint.
- **D)** Actually, $p < 0.001$ is very low, meaning the result is highly statistically significant — just not clinically useful.

</details>

---

### Question 2

In a longitudinal study for a severe asthma treatment, several patients drop out of the trial because their breathing difficulties worsen to the point of hospitalization. What missing data mechanism does this represent?

- **A)** Missing Completely at Random (MCAR)
- **B)** Missing at Random (MAR)
- **C)** Missing Not at Random (MNAR)
- **D)** Informative Covariate Adjustment

<details>
<summary>Show answer & rationale</summary>

**Correct answer: C**

- **A)** Incorrect. MCAR means the missingness has nothing to do with the patient. Here, it is directly tied to their health.
- **B)** Close, but MAR implies the missingness can be fully explained by other *observed* variables. Here, patients drop out because of the very thing we are trying to measure (breathing difficulty).
- **C)** ✅ Correct! The missingness depends on the unobserved data itself (their worsening asthma). This is the hardest type of missingness to deal with.
- **D)** That's a made-up term! Covariate adjustment is an analysis technique, not a missing-data mechanism.

</details>

---

### Question 3

An analyst is assessing 20,000 genes to see which ones are upregulated after administering a therapeutic. They decide to apply the Benjamini-Hochberg procedure instead of the Bonferroni correction. What is the primary advantage of this choice?

- **A)** It strictly eliminates all false positives by dividing the p-value by 20,000.
- **B)** It mathematically controls for known confounding variables like patient age and weight.
- **C)** It controls the false discovery rate without being so conservative that it discards true signals.
- **D)** It automatically imputes missing gene expression values.

<details>
<summary>Show answer & rationale</summary>

**Correct answer: C**

- **A)** That describes the Bonferroni correction, which is often too strict for large datasets like genomics.
- **B)** No, that's covariate adjustment. Benjamini-Hochberg deals with multiple testing, not confounding variables.
- **C)** ✅ Exactly. It accepts a small, known proportion of false positives to ensure we don't throw away real biological discoveries.
- **D)** Imputation is for missing data, whereas this procedure is for correcting p-values after running multiple tests.

</details>

---

### Question 4

A digital health survey experiences a 15% dropout rate. The data science team discovers that patients over the age of 70 — a demographic fully recorded in the dataset — are the ones missing from the final follow-up. What type of missingness is this?

- **A)** Missing Completely at Random (MCAR)
- **B)** Missing at Random (MAR)
- **C)** Missing Not at Random (MNAR)
- **D)** Selection Bias

<details>
<summary>Show answer & rationale</summary>

**Correct answer: B**

- **A)** If it were MCAR, the dropouts would be evenly distributed across all ages. Here, there's a clear demographic pattern.
- **B)** ✅ Right! Because the missingness is tied to a variable we do have fully recorded (age), we can statistically adjust for it.
- **C)** Not quite. It would be MNAR if patients dropped out because of the health metric we *failed* to record, rather than a known demographic trait like age.
- **D)** Selection bias usually happens during the initial enrollment phase. This is a specific missing-data problem during follow-up.

</details>

---

### Question 5

In a study of a new hypertension drug, older patients are both more likely to have higher baseline blood pressure and more likely to be prescribed the standard treatment over the new drug. What role does patient age play in this analysis?

- **A)** The clinical endpoint.
- **B)** A confounding variable.
- **C)** A random batch effect.
- **D)** The primary biological outcome.

<details>
<summary>Show answer & rationale</summary>

**Correct answer: B**

- **A)** An endpoint is the ultimate goal metric of the trial, not a demographic trait that skews the results.
- **B)** ✅ Spot on. Age influences both the treatment assignment and the outcome, muddying the waters if we don't control for it in our models.
- **C)** Batch effects come from technical or logistical differences (like different lab equipment), not intrinsic patient demographics.
- **D)** The outcome would be the change in blood pressure, not the patient's age.

</details>

---

### Question 6

A research team defines their goal as "reduction in systolic blood pressure by ≥ 10 mmHg at 12 weeks." What specific element of clinical trial design does this represent?

- **A)** The biological variable.
- **B)** The covariate adjustment.
- **C)** The clinical endpoint.
- **D)** The missingness mechanism.

<details>
<summary>Show answer & rationale</summary>

**Correct answer: C**

- **A)** Blood pressure is the variable being measured, but this specific, time-bound target is something else.
- **B)** Covariate adjustment is a statistical fix for confounders, not a study goal.
- **C)** ✅ Yes! It's the strict, predefined criteria used to declare the trial a success or failure.
- **D)** This describes the goal of the study, not why data might be missing from the final dataset.

</details>

---

### Question 7

A multi-site clinical trial processes blood samples across three different hospitals. During exploratory analysis, the data clusters cleanly into three groups corresponding exactly to the hospital where the blood was drawn. What is the most likely cause?

- **A)** Missing Completely at Random (MCAR).
- **B)** Proper statistical stratification.
- **C)** A strong, unified biological treatment effect.
- **D)** A batch effect.

<details>
<summary>Show answer & rationale</summary>

**Correct answer: D**

- **A)** MCAR refers to random missing data, whereas this is about non-biological clustering in the existing data.
- **B)** Stratification would distribute traits evenly. Here, the hospital site is artificially dominating the results.
- **C)** If the effect were biological, the data would cluster by treatment vs. control, not by which hospital drew the blood!
- **D)** ✅ Exactly. Technical differences between the sites (like machine calibration or handling times) are overpowering the true biological signal.

</details>

---

### Question 8

Researchers want to ensure that their treatment and control groups have the exact same ratio of male to female participants before the trial begins. Which technique should they utilize?

- **A)** Single-blind randomization.
- **B)** Stratification.
- **C)** The Benjamini-Hochberg procedure.
- **D)** Covariate extraction.

<details>
<summary>Show answer & rationale</summary>

**Correct answer: B**

- **A)** Blinding prevents patients from knowing their treatment, but pure randomization could still accidentally result in uneven gender splits.
- **B)** ✅ Perfect. Stratifying ensures that specific sub-groups are evenly balanced across treatment arms before the trial even starts.
- **C)** That's used at the end of the study to correct p-values for multiple tests, not during initial trial setup.
- **D)** While you might statistically adjust for covariates later, stratification fixes the balance physically at the design stage.

</details>

---

### Question 9

A data scientist drops a vial in the laboratory, completely destroying the sample and creating a missing row in the final dataset. Which missing-data classification does this event fall under?

- **A)** Missing Completely at Random (MCAR)
- **B)** Missing at Random (MAR)
- **C)** Missing Not at Random (MNAR)
- **D)** Intentional Dropout

<details>
<summary>Show answer & rationale</summary>

**Correct answer: A**

- **A)** ✅ You got it. Gravity doesn't care about the patient's health status. The missingness is truly random.
- **B)** MAR means the missingness is tied to another recorded variable (like older patients missing surveys). This was just a clumsy accident.
- **C)** MNAR means the data is missing because of its unobserved value (e.g., a patient was too sick to come in). The vial dropping had nothing to do with what was inside it.
- **D)** Unless the scientist really hated that specific vial, this was definitely an accident!

</details>

---

### Question 10

A model estimates that a new medication reduces cholesterol by a mean of 12 mg/dL, with a 95% confidence interval of $[8, 16]$ mg/dL. Which of the following is the most accurate interpretation of this interval?

- **A)** The p-value of the statistical test falls somewhere between eight and sixteen.
- **B)** 95% of the patients in the trial reduced their cholesterol by exactly 12 mg/dL.
- **C)** The true population mean reduction is highly likely to fall within this range.
- **D)** The drug is 95% more effective than the standard of care.

<details>
<summary>Show answer & rationale</summary>

**Correct answer: C**

- **A)** Confidence intervals measure the estimated range of the effect size itself, not the p-value.
- **B)** A common misconception! The interval applies to our confidence in the population mean, not the spread or variance of individual patients.
- **C)** ✅ Correct. We can be highly confident that if we treated the entire population, the average reduction would land in this window.
- **D)** The "95%" refers to our level of statistical confidence in the estimate, not a ratio of how effective the drug is compared to something else.

</details>
