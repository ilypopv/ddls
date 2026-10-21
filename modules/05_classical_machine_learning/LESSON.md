# Lesson 5: Classical Machine Learning

> **Scope of this version (author note).** This is a work-in-progress draft. It contains the *Learning Objectives* and *Prerequisites*; the *Theoretical Foundations* section is still in progress. *Practical / Code Implementation*, the *Real-World Life Sciences Case Study*, and *Summary & Exercises* will be written in a later phase. Their placeholders below are intentionally left in place.

## Learning Objectives

- Formulate a life-sciences question as a regression or classification task with a defensible baseline.
- Build a preprocessing and modeling pipeline that handles numerical, categorical, and missing data correctly.
- Train and compare a regularized linear model and a gradient-boosted tree model.
- Interpret permutation importance and SHAP attributions without overstating what they show.
- Decide when a statistical analysis is preferable to a predictive model.

## Prerequisites

- **Python:** working knowledge of Python, including handling tabular data with the `pandas` library.
- **Lesson 1 (Problem Framing):** predictive vs. descriptive and inferential questions, and units of observation and analysis.
- **Lesson 2 (Reproducible Data Analysis):** environments and random seeds.
- **Lesson 3 (Analysis-Ready Data Engineering):** working with validated, analysis-ready tables.
- **Lesson 4 (Statistics and Experimental Design):** missing-data mechanisms (MCAR, MAR, MNAR), confounding, and batch and site effects.

No prior machine-learning experience is assumed.

## Theoretical Foundations

In Lesson 4 we used statistics to compare groups. For example, we estimated how much a treatment lowers blood pressure compared with a control, and how precise that estimate is. Many life-science questions are about individual cases instead. Which participant is likely to respond? Which compound is worth synthesizing? Answering questions like these is the job of machine learning.

> **Machine learning (ML)** — methods that learn patterns from data (e.g., participants with known outcomes or compounds with measured properties) and use them to predict outcomes or properties for new, unseen cases.

This lesson covers *classical* ML: a small set of well-established methods that work well on everyday tabular data, with one row per participant, sample, or compound, and that are relatively easy to inspect and explain. Deep learning is outside its scope.

### Predictive Task Formulation

Before we pick any model, we need to be clear about what we're actually asking it to do. That sounds obvious, but a surprising number of failed models go wrong right here, long before any code is written.

Imagine a team that wants to predict, at enrollment, which participants in a trial will respond to a new treatment. Their first model looks excellent. Then someone notices that one of its inputs is "number of dose reductions during treatment." That information only exists *after* treatment has started. At enrollment, when the prediction is needed, it's simply not available, so the model can't be used in practice and its impressive score means nothing.

Every predictive question is built from the same few ingredients:

> **Target** — the thing we want to predict, for example whether a participant responds to treatment by week 12.

> **Features** — the information we use to make the prediction, for example age, baseline lab values, or treatment arm. Features must be known at the moment the prediction is made.

> **Unit of observation** — what a single example is: one participant, one blood sample, one compound.

Spelling out these three, plus *when* the prediction will be made, is what we mean by **formulating the predictive task**. The model then learns from past examples where the target is already known (this is called *supervised learning*) and applies what it learned to new examples where the target isn't known yet.

A useful question to ask early on: are we predicting something that is *already true* but not yet measured (for example, whether a participant has a condition, a *diagnostic* question), or something that *will happen* later (for example, whether a participant will respond to treatment, a *prognostic* question)? The answer tells you when the prediction is made, and so which information you're allowed to use.

#### Regression or classification?

The kind of target we have decides the kind of task:

> **Regression** — predicting a number, for example how much a participant's blood pressure will drop, or how soluble a compound is in water.

> **Classification** — predicting a category, for example responder vs. non-responder, or active vs. inactive in an assay.

| Domain | Question | Target | Task type |
| --- | --- | --- | --- |
| Clinical | How much will systolic blood pressure drop by week 12? | A number (mmHg) | Regression |
| Clinical | Will the participant respond by week 12? | Yes / No | Classification |
| Chemical | How soluble in water is this compound? | A number (solubility) | Regression |
| Chemical | Is this compound active in the assay? | Active / Inactive | Classification |

Most classification models don't just say "yes" or "no". They give a probability, such as "this participant has a 30% chance of responding." Deciding where to draw the line between "yes" and "no" is a separate decision, which Lesson 6 covers.

#### Things to watch out for

- **Using information from the future.** Any feature that's only known after the moment of prediction will make a model look better than it really is. This is one form of *data leakage*, a problem Lesson 6 covers in depth.
- **Turning numbers into yes/no too early.** Often the same question could be either kind of task: "drop in blood pressure (mmHg)" vs. "responder yes/no", or "assay potency" vs. "active/inactive". Cutting a number into two groups throws information away. Keep the number unless the decision really needs a category, and if you do need a cut-off, agree on it in advance.
- **Counting the same participant twice.** A participant with ten visits is still one participant. Treating each visit as an independent example quietly inflates how much data we think we have. Lesson 6 explains how this distorts evaluation.

### Baselines

Suppose a model that predicts treatment response is reported to have 85% accuracy, meaning 85% of its predictions are correct. That sounds good, until we learn that only 15% of participants responded. A "model" that simply calls *everyone* a non-responder, without looking at any data at all, is also 85% accurate. The same trap appears in drug discovery: if 95% of compounds in a screen are inactive, the rule "always predict inactive" is 95% accurate, and it never finds a single active compound.

A score on its own tells us very little. We need something to compare it against.

> **Baseline** — the result of the simplest reasonable prediction rule, measured the same way and on the same data as our model. It tells us what "good" actually means for this particular problem.

There are two kinds of baseline worth reporting:

- **Naive baseline:** ignore all the information and always give the same answer. For classification, that's always predicting the most common category. For regression, it's always predicting the average value. This shows how much of a score comes "for free" from the make-up of the data.
- **Domain baseline:** what experts already use today. In clinical work, that could be an established risk score, or a single key measurement, such as using a participant's blood pressure at the start of the trial to predict how much it will drop. In chemistry, it could be an established rule of thumb. For example, the General Solubility Equation estimates how well a compound dissolves in water from just its lipophilicity (how much it prefers fat to water) and its melting point.

For regression, results are often reported as **$R^2$** ("R-squared"): the share of the variation in the target that a model explains, compared with simply predicting the average every time. Predicting the average scores 0, and perfect predictions score 1. A model that does *worse* than predicting the average gets a negative $R^2$. So an $R^2$ close to zero means the model has learned almost nothing beyond the average.

> A baseline answers a modest but essential question: not "is my model good?", but "is my model better than the obvious thing?"

#### Things to watch out for

- **Beating the baseline is the minimum, not the finish line.** It shows the features carry *some* useful signal, but not that the model is good enough to support a real decision.
- **Compare like with like.** A baseline and a model are only comparable if they were measured on the same participants or compounds, using the same score. Lesson 6 explains why accuracy is a misleading score when one outcome is rare, and what to use instead.
- **If a model barely beats the domain baseline, that's a useful finding.** It suggests the extra complexity may not be worth it. The existing rule, or a statistical analysis (see *When Statistical Analysis Is Preferable to Prediction*), might be the better tool.

### Linear and Logistic Regression

Once we know how a simple baseline performs, the next step is to try a model that uses the features. For many tabular problems in life sciences, a linear model is a natural starting point.

Imagine predicting how much a participant's systolic blood pressure will drop by week 12. A linear model works a bit like a clinician's mental arithmetic: start from a typical value, then adjust it for each piece of information. A higher starting blood pressure might mean a larger drop, a higher dose adds a little more, and older age takes a little away. Each feature gets its own weight, and the prediction is the sum.

> **Linear regression** — a regression model that predicts a number by adding up the features, each multiplied by its own weight, plus a starting value (the *intercept*).

> **Coefficient** — the weight a linear model gives a feature: how much the prediction changes when that feature goes up by one unit, with all other features held the same.

During training, the model chooses the coefficients that bring its predictions as close as possible to the observed outcomes in the training data. Linear regression typically does this by minimizing the *squared prediction errors*, that is, the squared differences between its predictions and the observed values.

#### Logistic regression: the same idea for yes/no questions

For a category, such as responder vs. non-responder or active vs. inactive, a plain weighted sum doesn't work, because it can produce any number, not a probability between 0 and 1. Logistic regression passes the same weighted sum through an S-shaped curve that squeezes it into that range.

> **Logistic regression** — despite its name, a *classification* model. It combines features in a weighted sum, like linear regression, and turns the result into the probability of one of two outcomes, for example the probability that a participant responds.

Logistic regression typically minimizes *log loss*, which measures how well its predicted probabilities match the observed outcomes.

To read its coefficients, it helps to know about odds. The **odds** of an outcome are its probability divided by the probability that it doesn't happen. A participant with a 75% chance of responding has odds of 75 to 25, or 3 to 1. The **log-odds** is simply the logarithm of the odds. It's the internal scale on which logistic regression adds up its weighted features, before the S-shaped curve turns the result into a probability. A coefficient is the change in log-odds for a one-unit increase in that feature, and it can be converted into an **odds ratio**, which many readers know from medical papers. An odds ratio of 2 means that each one-unit increase in that feature doubles the odds of the outcome.

Both models are fast, work reasonably well with a few hundred participants or compounds, and have coefficients that a domain expert can read and question. That makes them a natural **interpretable baseline**: if a more complex model can't clearly beat them, the simpler model usually wins.

#### Things to watch out for

- **They assume steady, straight-line effects.** In linear regression, each extra unit of a feature shifts the prediction by the same amount, whatever the other features are. Logistic regression makes the same assumption on the log-odds scale, so the effect on the probability itself flattens out near 0% and 100%. If a dose's effect depends on kidney function, or solubility drops sharply above a certain molecular size, these models miss the pattern unless we add features that describe it, such as a combined dose-and-kidney-function feature (see *Feature Engineering*).
- **Coefficient size depends on units.** A coefficient per milligram looks tiny next to one per gram, even for the same effect. Compare coefficients only when features are on comparable scales (see *Numerical and Categorical Preprocessing*).
- **Related features share the credit.** If both body weight and BMI are included, the model can split their influence between them unpredictably, so their individual coefficients are hard to trust.
- **A coefficient is not a causal effect.** It's an association the model found useful, and as Lesson 4 showed with confounding, an association can be driven by a third factor. Statistical analyses use these same models to *estimate* effects with careful design. Here we use them only to *predict* (see *When Statistical Analysis Is Preferable to Prediction*).

### Regularization

Imagine a chemistry team with measured solubility for 200 compounds and over 1,000 molecular descriptors for each one, or a clinical team with 150 participants and hundreds of lab values. With that many features, a linear model can tune its coefficients until it matches the training data almost perfectly, noise included. On new compounds or participants, it then does much worse than its training performance suggested.

> **Overfitting** — when a model learns the noise and quirks of its training data instead of the real pattern. It looks excellent on data it has seen and disappointing on new data.

Overfitting is most likely when there are many features compared with the number of examples, or when features are strongly related to each other. Both are common in life sciences.

> **Regularization** — a penalty added during training that discourages large coefficients, so the model prefers simpler explanations that are more likely to hold for new data.

Think of it as a tug-of-war: one side pulls the coefficients towards whatever fits the training data best, and the other pulls them back towards zero. The *regularization strength* decides who wins: the stronger it is, the simpler the model. This strength isn't learned from the data. We choose it (see *Hyperparameter Selection*).

#### Three common types

| Type | What it does to coefficients | When it's useful |
| --- | --- | --- |
| **Ridge** | Shrinks all coefficients towards zero, but keeps every feature | Many related features that each contribute a little, such as a panel of correlated lab values |
| **Lasso** | Can shrink some coefficients exactly to zero, removing those features | Only a handful of features are expected to matter |
| **Elastic net** | A mix of both: removes some features but tends to keep strongly related ones together | Many correlated features, such as overlapping molecular descriptors |

> Regularization trades a slightly worse fit on data we've already seen for more reliable predictions on data we haven't.

#### Things to watch out for

- **Features must be on comparable scales.** The penalty treats every coefficient alike, so features in large units are penalized differently from features in small units. Scaling first keeps it fair (see *Numerical and Categorical Preprocessing*).
- **Features dropped by lasso aren't proof of irrelevance.** When two descriptors carry similar information, lasso often keeps one and drops the other somewhat arbitrarily, and slightly different data could flip the choice. Treat the kept features as one useful set, not as "the" biomarkers.
- **Shrunken coefficients aren't effect estimates.** Regularization pulls coefficients towards zero on purpose. That helps prediction but distorts their size, so estimating how big an effect really is belongs to statistical analysis.

### Decision Trees and Gradient-Boosted Trees

Linear models add up steady effects, but many patterns in life sciences don't work that way. The risk of a side effect might stay low until kidney function falls below a certain level, and then rise sharply, but only for participants on the higher dose. A compound's solubility might hardly change with size until it passes a threshold. Clinicians often reason through cases like these with flowcharts: "if this, then check that." A decision tree learns exactly that kind of flowchart from data.

> **Decision tree** — a model that predicts by asking a sequence of yes/no questions about the features, such as "is eGFR (a standard measure of kidney function) below 60?" and then "is the dose above 20 mg?". Each final branch, called a *leaf*, gives a prediction: the average outcome of the training examples that ended up there (regression), or the share of each category among them (classification).

The tree learns its questions one at a time. At each step it picks the feature and cut-off that best split the examples into groups that are more alike in their outcome, then repeats the process inside each group.

Trees handle thresholds and combinations of features naturally, and a small tree is easy to read and discuss with a clinician or chemist. They also don't care about the units or scale of a feature. Only the order of the values matters, because every question is just "above or below this value?". A single tree has two big weaknesses, though. If it's allowed to grow deep, it keeps splitting until it has memorized the training data (overfitting). And it's *unstable*: a few changed examples can produce a completely different tree.

#### Gradient boosting: many small trees working together

Gradient boosting keeps the strengths of trees and fixes most of their weaknesses. Instead of one large tree, it builds many small ones *in sequence*. The first tree makes rough predictions. The second tree is trained on the errors the first one made, the third on the errors that still remain, and so on. The final prediction is the sum of all the trees' small contributions. It's a bit like editing a draft many times, where each round fixes some of the mistakes left over from the last one.

> **Gradient-boosted trees** — a model built from many small decision trees added one after another, each trained to correct the errors that the trees before it still make.

A few settings control how this goes:

- **Learning rate:** how much each new tree is allowed to change the prediction. Smaller steps learn more slowly but usually give more reliable models.
- **Number of trees and their size:** more and larger trees can capture more complex patterns, but also make overfitting easier.
- **Early stopping:** stop adding trees once performance on data held back from training stops improving.

Because each tree is small and only nudges the prediction a little, the combined model can capture thresholds and interactions without memorizing noise as easily as one big tree would. On tables of participants or compounds, gradient-boosted trees are among the strongest classical methods available.

#### Things to watch out for

- **They're harder to look inside.** One small tree is readable. Hundreds of trees added together are not. Understanding what drives their predictions needs the tools in *Permutation Importance and Responsible Interpretation of SHAP*.
- **They can still overfit.** The settings above have to be chosen carefully (see *Hyperparameter Selection*), especially with a few hundred examples.
- **They don't extrapolate.** Tree predictions change in steps and level off beyond the values seen in training. For a compound much larger than any training compound, or a dose above the studied range, the model simply repeats predictions from the edge of its experience.
- **Always compare them with the linear baseline.** If gradient-boosted trees don't clearly beat a regularized linear model, the simpler, more interpretable model is usually the better choice.

### Numerical and Categorical Preprocessing

_Placeholder: cover the standard preprocessing steps required before model fitting._

### Feature Engineering

_Placeholder: define feature engineering at a practical level for tabular life-sciences data._

### Missing-Value Handling

_Placeholder: connect to Lesson 4's missingness mechanisms and their modeling implications._

### Imbalanced Classification

_Placeholder: define the problem and the categories of mitigation available._

### Hyperparameter Selection

_Placeholder: introduce tuning within a reproducible pipeline, not as a manual trial-and-error process._

### scikit-learn Pipelines

_Placeholder: define why preprocessing and modeling steps must be chained inside a single reproducible scikit-learn `Pipeline` object._

### PCA and Clustering as Exploratory Techniques

_Placeholder: introduce both as exploratory, not confirmatory, tools._

### Permutation Importance and Responsible Interpretation of SHAP

_Placeholder: introduce permutation importance and SHAP-based feature attribution, with explicit limits on what each does and does not show._

### When Statistical Analysis Is Preferable to Prediction

_Placeholder: give concrete criteria distinguishing an inferential question from a predictive one._

## Practical / Code Implementation

_Placeholder: show a poor-practice pipeline (preprocessing fit outside the pipeline, no baseline, untuned model) alongside an improved-practice pipeline (baseline, regularized linear model, gradient-boosted model, all inside one reproducible scikit-learn `Pipeline`)._

## Real-World Life Sciences Case Study

_Placeholder: a scenario applying the same modeling workflow to both a clinical outcome and a chemical-property prediction task, demonstrating the workflow's domain-transferability._

## Summary & Exercises

### Summary Checklist

- [ ] I can state a baseline before training any model.
- [ ] I can build a single pipeline that chains preprocessing and modeling.
- [ ] I can compare a linear model and a gradient-boosted model on the same task.
- [ ] I can state one limitation of SHAP or permutation importance that I used.

### Exercises

_Deferred — exercise style guidelines are still being decided._

_Placeholder: learners build and compare a simple baseline, a regularized linear model, and a gradient-boosted tree model, with a complete workflow including preprocessing, tuning, evaluation, and interpretation, using clinical and chemical-property data._

### Scope Boundary

Deep neural architectures, molecular foundation models, and exhaustive algorithm surveys are outside this lesson's scope.

### Knowledge Check

_Placeholder: 2-4 multiple-choice / true-false questions, each followed by a short rationale._
