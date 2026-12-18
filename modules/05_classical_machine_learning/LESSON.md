# Lesson 5: Classical Machine Learning

> **Scope of this version (author note).** This is a work-in-progress draft. It contains the *Learning Objectives* and *Prerequisites* and *Theoretical Foundations*. *Practical / Code Implementation*, the *Real-World Life Sciences Case Study*, and *Summary & Exercises* will be written in a later phase. Their placeholders below are intentionally left in place.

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

#### Practical considerations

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

#### Practical considerations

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

#### Practical considerations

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

#### Practical considerations

- **Features must be on comparable scales.** The penalty treats every coefficient alike, so features in large units are penalized differently from features in small units. Scaling first keeps it fair (see *Numerical and Categorical Preprocessing*).
- **Features dropped by lasso aren't proof of irrelevance.** When two descriptors carry similar information, lasso often keeps one and drops the other somewhat arbitrarily, and slightly different data could flip the choice. Treat the kept features as one useful set, not as "the" biomarkers.
- **Shrunken coefficients aren't effect estimates.** Regularization pulls coefficients towards zero on purpose. That helps prediction but distorts their size, so estimating how big an effect really is belongs to statistical analysis.

### Decision Trees and Gradient-Boosted Trees

Linear models add up steady effects, but many patterns in life sciences don't work that way. The risk of a side effect might stay low until kidney function falls below a certain level, and then rise sharply, but only for participants on the higher dose. A compound's solubility might hardly change with size until it passes a threshold. Clinicians often reason through cases like these with flowcharts: "if this, then check that." A decision tree learns exactly that kind of flowchart from data.

> **Decision tree** — a model that predicts by asking a sequence of yes/no questions about the features, such as "is eGFR (a standard measure of kidney function) below 60?" and then "is the dose above 20 mg?". Each final branch, called a *leaf*, gives a prediction: the average outcome of the training examples that ended up there (regression), or the share of each category among them (classification).

The tree learns its questions one at a time. At each step, it chooses the feature and cut-off that make the resulting groups as alike as possible in their outcome. For regression, that means the values within each group vary as little as possible. For classification, it means each group is dominated by one category as much as possible. It then repeats the process inside each group.

Trees handle thresholds and combinations of features naturally, and a small tree is easy to read and discuss with a clinician or chemist. They are also largely insensitive to the units or scale of a feature. Only the order of the values matters, because every question is just "above or below this value?". A single tree has two big weaknesses, though. If it's allowed to grow deep, it keeps splitting until it has memorized the training data (overfitting). And it's *unstable*: small changes in the training data can produce a substantially different tree.

#### Gradient boosting: many small trees working together

Gradient boosting keeps the flexibility of decision trees while usually predicting better than a single tree, especially on new data. The price is a model that is harder to interpret. Instead of one large tree, it builds many small ones *in sequence*. The first tree makes rough predictions. The second tree learns to correct the mistakes the first one made, the third corrects the mistakes that still remain, and so on. When predicting a number, such as a drop in blood pressure, these mistakes are simply the *residuals*: the differences between the observed and predicted values. More generally, each new tree is fitted in the direction that reduces the model's overall error fastest, which is where the "gradient" in the name comes from. The final prediction is the sum of all the trees' small contributions. It's a bit like editing a draft many times, where each round fixes some of the mistakes left over from the last one.

> **Gradient-boosted trees** — a model built from many small decision trees added one after another, each trained to correct the errors that the trees before it still make.

A few settings control how this goes:

- **Learning rate:** how much each new tree is allowed to change the prediction. Smaller steps learn more slowly but usually give more reliable models.
- **Number of trees and their size:** more and larger trees can capture more complex patterns, but also make overfitting easier.
- **Early stopping:** stop adding trees once performance on data held back from training stops improving.

Because each tree is small and only nudges the prediction a little, the combined model can capture thresholds and interactions without memorizing noise as easily as one big tree would. On tables of participants or compounds, gradient-boosted trees are often among the strongest classical methods, especially when thresholds and interactions between features matter.

#### Practical considerations

- **They're harder to look inside.** One small tree is readable. Hundreds of trees added together are not. Understanding what drives their predictions needs the tools in *Permutation Importance and Responsible Interpretation of SHAP*.
- **They can still overfit.** The settings above have to be chosen carefully (see *Hyperparameter Selection*), especially with a few hundred examples.
- **They don't extrapolate.** Tree predictions change in steps and level off beyond the values seen in training. For a compound much larger than any training compound, or a dose above the studied range, the model can't continue a trend. Its predictions stay close to those it makes at the edge of the data it has seen.
- **Always compare them with the linear baseline.** If gradient-boosted trees don't clearly beat a regularized linear model, the simpler model is often preferable, especially when interpretability matters.

### Numerical and Categorical Preprocessing

Choosing the right model is only part of the work—what the data feeding into it looks like matters just as much, and that is what the next few sections cover.

Most algorithms used in this lesson work by doing arithmetic: multiplying weights, comparing values, adding up contributions. That means every feature must be expressed as a number, and many algorithms also care about the *scale* of those numbers.

Consider a model predicting treatment response that uses both age (typically 20–80 years) and a lab value measured in nanomoles per litre (typically 0.001–0.05). Both carry useful information, but a one-unit increase in age and a one-unit increase in that lab value are not comparable—the model treats them identically unless we adjust. Regularization is especially sensitive to scale: features measured in different units need differently sized coefficients to represent comparable effects, so regularization can end up penalizing some features more than others based on units alone.

> **Standardization** — rescaling a numeric feature so it has a mean of zero and a standard deviation of one, making a one-unit change in any feature correspond to one standard deviation and putting all features on a comparable footing.

Standardization isn't essential for tree-based methods, which only ask "above or below a threshold?", but it matters for linear models, regularization, and any method that compares distances between examples.

#### Encoding categories

A categorical feature—a clinical site, a compound class, a sex category—has no natural numeric ordering, so it can't be used directly. The standard approach is **one-hot encoding**: create one new column for each category, marking it 1 for examples that belong to that category and 0 for all others. A feature with three trial sites becomes three columns, and each row has exactly one 1 among them.

Two situations require extra care:

- **High cardinality.** If a feature takes many values—fifty hospital sites, or hundreds of compound classes—one-hot encoding creates many columns, most populated by very few examples. Models trained on them often overfit.
- **Unseen categories.** A trial site added after training ended has no column in the fitted encoder. A robust setup maps unknown categories to a reserved "other" bucket rather than failing silently.

#### Practical considerations

- **Standardize using training-data statistics only.** Computing the mean or standard deviation on the combined training and test data leaks information about the test set. The same scaler fitted on training data is applied unchanged to new data. Lesson 6 covers why this matters.
- **Ordinal features need different treatment.** A dose category of "low, medium, high" has a natural order. Treating it like a nominal category discards that order; treating it as a plain integer implies equal spacing between levels. Encoding it as an ordered integer often works better than one-hot encoding alone, provided that equal spacing is a reasonable assumption for the feature in question.

### Feature Engineering

Raw data rarely arrives in the form most useful to a model. A participant's eGFR at week 4 is informative, but the change from their baseline eGFR—the difference between the two—captures exactly what a clinician cares about. Creating that new column is an example of feature engineering.

> **Feature engineering** — constructing new features from existing data, guided by domain knowledge, to give a model a more direct representation of what is likely to be predictive.

The core benefit is efficiency: a domain expert who knows that a change from baseline matters can add that column directly, rather than waiting for the model to discover the relationship on its own from limited data. Thoughtful feature engineering often makes a bigger difference to performance than the choice of algorithm.

#### Life-sciences examples

In clinical work, common transformations include:

- **Change from baseline.** A follow-up measurement minus the corresponding baseline measurement. Lesson 8 covers its formal definition; here it is used informally as a practically motivated feature.
- **Normalised exposure.** A total drug dose divided by body weight, because the same milligram dose has different effects at different body sizes.
- **Composite features.** Kidney function and drug dose interact: combining them—for example, dose divided by eGFR—can capture a clinically meaningful relationship that neither feature captures alone.

In chemistry, raw molecular structure must first be converted into numbers a model can use. These are called **molecular descriptors**: they include continuous-valued properties such as molecular weight, lipophilicity, or the number of hydrogen-bond donors, and also binary encodings. A widely used binary type is the **molecular fingerprint**, a string encoding which structural patterns are present in a compound, making it possible to model solubility or biological activity from structure alone.

#### Practical considerations

- **Use only pre-prediction-time information.** Every engineered feature must represent information that is genuinely available when the prediction is made (see *Predictive Task Formulation*). A change from baseline computed at week 4 is unavailable for a prediction made at enrollment—building it in silently converts an enrollment model into a week-4 model.
- **More features can hurt.** Domain knowledge guides which features to add. Generating large numbers of automated combinations amplifies noise and makes overfitting more likely, especially with a few hundred examples.

### Missing-Value Handling

Alongside deciding which features to include and how to engineer them is a related question: what to do when some feature values are simply absent.

Missing values are routine in life-science data. A lab test may not be ordered for every participant. A participant may miss a visit. A physical property may not have been measured for a particular compound. Most algorithms cannot accept a missing value directly, so handling this before model fitting is essential.

Lesson 4 introduced three mechanisms that explain why values go missing:

- **MCAR** (missing completely at random): the absence is unrelated to any variable in the study—a sample dropped during transport, for example.
- **MAR** (missing at random): the absence is associated with other observed variables, but not directly with the missing value itself—older participants skipping a questionnaire item more often is one possible example.
- **MNAR** (missing not at random): the absence is related to the value itself—participants stopping to report pain scores when their pain is highest.

The mechanism matters because it affects which approaches are defensible.

> **Imputation** — replacing a missing value with an estimated substitute: the observed mean or median (simple imputation), or a value predicted from the other features using a model (model-based imputation).

Simple imputation is quick and often sufficient when only a small fraction of values are missing and the mechanism is MCAR or MAR. Model-based imputation draws on patterns in the observed features to estimate what a missing value is likely to be, and can perform better when missingness is more systematic.

#### When the gap itself is informative

With MNAR data, the fact that a value is missing carries signal. Consider a participant who stops reporting pain scores: if the reason for stopping is tied to their pain level, then the absence itself is informative—and imputing a value quietly erases that signal. A straightforward fix is to add a separate missing-value indicator—a 1/0 flag for "was this value missing?"—alongside the imputed one, so the model can learn that the absence itself may predict the outcome.

Some algorithms, in particular gradient-boosted trees, can route training examples with missing values in the direction that best reduces the model's error, without any imputation. When this native support is available, it can match or outperform imputation, though which approach works better depends on the dataset and missingness pattern.

#### Practical considerations

- **Impute from training data only.** If the mean or a model for imputation is fitted on the full dataset, information about the test set leaks into training. Lesson 6 explains why this matters.
- **MNAR calls for investigation, not just imputation.** High missing rates or a pattern in which participants' data are absent can reflect a data-collection problem or a reporting bias worth understanding before choosing a strategy.
- **Report missing rates.** Noting which features have many missing values, and in which subgroups, helps later readers evaluate the model's reliability.

### Imbalanced Classification

The *Baselines* section showed why a high accuracy score can be meaningless when one outcome is rare. Class imbalance is the structural version of that problem: not just a reason to report a baseline, but a property of the data that can cause a model to learn the wrong thing from the start.

> **Class imbalance** — when one category of the target is much rarer than the others, so a model that ignores the features and always predicts the majority category scores high on simple accuracy while failing entirely at its actual task.

Rare adverse events in clinical trials and the small fraction of active compounds in a high-throughput screen are two common examples. In both cases, a model has to be pushed to pay attention to the minority class, because the training signal for it is weak.

Three broad categories of mitigation exist:

- **Class reweighting.** Tell the model to treat mistakes on the rare class as more costly during training. The model is penalized more for missing a minority-class example, so it learns to pay more attention to them.
- **Resampling.** Adjust the training data directly: either oversample the minority class (repeat or synthesize minority-class examples) or undersample the majority class until the classes are more balanced.
- **Threshold adjustment.** Classification models typically output a probability and then apply a cut-off (often 0.5 by default) to decide the final label. Lowering the cut-off makes the model more willing to predict the rare class, at the cost of more false positives. This shifts the precision–recall trade-off but does not retrain the model or improve its underlying probability estimates. Lesson 6 covers how to choose this cut-off carefully.

Each approach has a different effect on the model's behaviour, and they are not equivalent.

#### Practical considerations

- **Resampling may distort probability estimates.** Oversampling or undersampling changes the effective class prevalence seen during training. A model trained on artificially balanced data may output probabilities that no longer reflect the true rate in deployment data. If risk estimates matter—not just the final label—calibration should be evaluated on data reflecting the real prevalence. Lesson 6 covers calibration.
- **Class reweighting is often a reasonable starting point.** It corrects the training incentive without altering the data distribution, making its probability outputs easier to interpret than resampling—though calibration should still be checked.
- **Imbalance is partly a metric problem.** Accuracy is misleading when classes are unequal in size. Lesson 6 introduces metrics that account for this.

### Hyperparameter Selection

Every model we have seen has settings that aren't learned from data: the regularization strength in a linear model, the learning rate and number of trees in a gradient-boosted model. These are different from the model's internal *parameters* (its coefficients or split values), which the training algorithm finds automatically.

> **Hyperparameters** — settings that control how a model trains, rather than what it learns. They are chosen before training begins and are not updated during it.

Choosing them well matters. A regularization strength that is too small allows overfitting; one that is too large shrinks everything towards zero and underfits. The natural impulse is to try a few values by hand, pick whichever looks best on the test data, and move on. The problem is that this effectively fits the hyperparameters to the test set, making the test-set score optimistic. It no longer tells us reliably how the model will perform on genuinely new cases.

The standard remedy is **cross-validation**: divide the training data into several equal parts called *folds*, then let each fold take a turn as the validation set while the remaining folds are used for fitting. Averaging performance across all folds gives a more reliable estimate than a single hold-out. We then try many combinations of hyperparameter values and select whichever performed best on average across validation splits—without touching the test set. In practice, the full workflow is: use the training data for cross-validation search, fit the final pipeline with the chosen settings on all available training data, then evaluate on the test set once.

Searching over all combinations of a fixed grid is straightforward but can be slow. **Random search**—sampling combinations at random from the possible ranges—can find equally good results in fewer trials, especially for larger search spaces where not every hyperparameter influences performance equally and a grid wastes evaluations on the less important ones.

#### Practical considerations

- **Tune on validation data, evaluate on test data—once.** This applies to any model-selection decision: hyperparameter choices, feature selection, and pipeline comparisons made by inspecting test results all inflate the final evaluation. Reserve the test set for the final honest assessment.
- **Start with a small number of settings.** A few well-chosen hyperparameters (regularization strength, learning rate, number of trees) usually matter far more than an exhaustive grid.
- **Record the chosen values.** Hyperparameters are part of the model specification and should be reported alongside results so the experiment can be reproduced.

### scikit-learn Pipelines

Choosing good hyperparameters, as the previous section described, is one way to inadvertently use the test set too early. A second, equally common source of leakage is subtler: applying preprocessing—scaling, encoding, imputing—to the full dataset before splitting. The scaler fitted on all the data has seen the test examples, so it carries their information into training. This can happen silently and is easy to miss.

The principle that prevents it is straightforward: preprocessing steps are *part of the model*. A scaler fitted on training data, an encoder built from training categories, an imputer using training-data statistics—all of these should be fitted once, on training data only, and then applied unchanged to new data. They travel with the model as a single unit.

> **Modeling pipeline** — a chain of preprocessing and modeling steps treated as one object: the preprocessing is fitted on training data only, and the same fitted object transforms both training and new data identically.

The `scikit-learn` library is a widely used, standard Python library for classical machine learning. It provides implementations of the models and preprocessing steps covered in this lesson—linear models, decision trees, gradient-boosted trees, scalers, encoders, and imputers—along with tools for cross-validation and hyperparameter search. It implements the pipeline principle through a class called `Pipeline`, which chains any sequence of preprocessing steps and a final model into one object that can be fitted, evaluated, and stored as a unit. The practical sections of this lesson use it as the standard modeling tool.

Packaging everything into one object has benefits beyond correctness. A single artifact can be stored, versioned, and shared. When applied to new data, it automatically repeats the same transformations in the same order. If the pipeline is refitted on a new training set, its included preprocessing steps are automatically refitted too—nothing is left to manual re-application.

#### Practical considerations

- **Every transformation that uses the data must be inside the pipeline.** A `Pipeline` guarantees that its included steps are fitted on training data only—it does not protect against leakage from transformations applied beforehand, outside the pipeline. The full chain—from raw features to prediction—should be contained in a single refittable object.
- **The pipeline is what you deploy, audit, and compare.** Comparing two models fairly means comparing two complete pipelines on the same evaluation splits, using the same metric, with each pipeline's preprocessing fitted independently on the training data.
- **Column selection and feature engineering are also pipeline steps.** Decisions about which columns to include, or how to compute a feature such as change from baseline, belong in the pipeline rather than in ad-hoc preprocessing scripts run beforehand.

### PCA and Clustering as Exploratory Techniques

All the tools discussed so far assume a known target outcome. PCA and clustering are different: they are used to explore the structure of the data itself, without one.

When a dataset has dozens or hundreds of features, it is hard to understand its structure by looking at one variable at a time. Two complementary tools help with this kind of exploration before—or alongside—model fitting.

Imagine a clinical study with 150 participants and 50 lab values each. Rather than scanning all 50 variables separately, you want to know: are there a few dominant patterns in the data? Where do the outliers sit? Do participants from different sites look systematically different? These are questions for principal component analysis.

> **PCA (principal component analysis)** — a method that finds the directions of greatest *linear* variation in the features and projects the data onto a smaller number of combined variables called *principal components*, making structure in high-dimensional data visible.

The first component captures as much variation as possible, the second captures what is left, and so on. Plotting participants or compounds in this reduced space can reveal natural groupings, outliers, or dominant sources of structure. Lesson 4 noted that batch and site effects can dominate the variation in a dataset—a PCA plot colored by site or batch makes this visible at a glance. Note that high-variance directions are not necessarily the most biologically or clinically informative ones—a feature with small variance can still be predictive.

Sometimes the question is more open still: do certain participants naturally fall into subgroups, even without a labelled outcome? Do certain compounds separate into structurally distinct families? This is where clustering is useful.

> **Clustering** — an unsupervised method that partitions examples into groups based on similarity, without using a known outcome. In a clinical dataset it might reveal participant subgroups with similar profiles; in chemistry, it might separate structurally distinct compound families.

Both tools generally benefit from having features on comparable scales: without standardization, features with large numeric ranges tend to dominate, and the structure that appears can reflect measurement units rather than information content.

#### Exploratory, not confirmatory

The key limitation of both tools is that their outputs are always exploratory, never confirmatory. Many clustering algorithms will partition the data into groups even when no meaningful structure exists—every point gets assigned to a cluster regardless. The groups produced are hypotheses—they suggest patterns worth investigating, but do not establish that those patterns are real or meaningful. Similarly, a PCA plot that appears to show two groups is the start of an investigation, not the end of one.

> Exploratory analysis can suggest a hypothesis. Validating it calls for additional evidence—a separate dataset, appropriate statistical testing, or independent replication.

#### Practical considerations

- **Batch and site effects can look like biology.** If participants from one site cluster together, the structure may reflect data-collection differences rather than clinical subgroups (see Lesson 4). Coloring PCA plots by site, batch, and other known technical factors is a first check before interpreting any apparent biological structure.
- **Cluster count is a choice, not a discovery.** Most clustering methods require specifying how many clusters to find, or a related tuning parameter. The result changes with that choice, and there is rarely a single correct number.
- **Numerical quality summaries help compare solutions, but do not validate meaning.** A silhouette score measures within-cluster cohesion and between-cluster separation for each example, and can favor certain cluster shapes or structures. It cannot confirm that the clusters are biologically or clinically meaningful.

### Permutation Importance and Responsible Interpretation of SHAP

Once a model is trained, a natural question is: which features drove its predictions? Two complementary methods address this.

**Permutation importance** answers that question at the level of the whole model: how much does performance drop when a feature's values are randomly shuffled? Shuffling breaks the feature's relationship with the target. If performance drops substantially, the model was relying on that feature's information under the current evaluation setup; if performance barely changes, the feature was doing little work for this model. Crucially, permutation importance should be measured on held-out data, not the training set—a model can memorize its training data, so shuffling a feature there may show a spurious drop even if the feature would not generalize.

> **Permutation importance** — the decrease in a model's predictive performance when a feature's values are randomly shuffled, breaking its relationship with the target. Measured on held-out data to reflect generalization, not memorization.

**SHAP values** (SHapley Additive exPlanations) provide a more granular view: not just which features mattered overall, but how much each feature contributed to a specific prediction relative to the model's average output. For a particular participant predicted to be a responder, SHAP values show which features pushed that prediction above the average and which pulled it down.

> **SHAP values** — feature attribution scores for individual predictions that decompose a model's output into each feature's contribution relative to a baseline, derived from a game-theoretic framework. They explain the model's output, not necessarily the underlying biology.

#### Practical considerations

- **Both methods explain the model, not the biology.** A feature that ranks highly in importance may owe that rank to being correlated with a causally relevant feature, rather than being causally relevant itself. As Lesson 4 showed with confounding, association does not imply causation (see also *When Statistical Analysis Is Preferable to Prediction*).
- **Permutation importance can be unreliable with correlated features.** If two features carry similar information, shuffling one may have little effect because the model compensates with the other. Both features may then appear unimportant individually, even though together they matter.
- **SHAP values inherit the model's extrapolation limits.** For a participant or compound very different from anything in the training data, both the model's prediction and its attributions should be interpreted cautiously.
- **Use attributions as a starting point, not a conclusion.** A highly ranked feature is a candidate for further investigation, not proof of a driver.

### When Statistical Analysis Is Preferable to Prediction

The tools in this lesson are powerful, but a predictive model is not always the right answer. Choosing between a statistical analysis and a predictive model is itself a decision worth making deliberately.

Statistical analysis is designed to estimate the effect of a specific variable—how much a treatment lowers blood pressure, and with what uncertainty, accounting for confounders. A predictive model is designed to score or rank new cases—which participants are most likely to respond, which compounds are worth synthesizing. Statistician Leo Breiman and researcher Galit Shmueli have each argued that these two goals lead to different methods, different success criteria, and different interpretations of the result.

> A model optimized to predict well may give misleading estimates of any individual variable's effect. A statistical analysis focused on one effect may predict poorly on new cases. Both are valid—for different questions.

A practical guide (statistical models can also predict, and predictive models can complement an investigation—the table reflects the primary objective, not a strict rule):

| The question is about… | Better choice | Why |
| --- | --- | --- |
| The effect of a treatment or intervention | Statistical analysis (Lesson 9) | Requires causal framing, a pre-specified plan, and confounding control |
| Ranking or screening new cases | Predictive model | The goal is a ranked score, not an effect estimate |
| A specific variable's association with an outcome | Statistical analysis | The interest is in the coefficient and its confidence interval |
| Whether to prioritize a compound or participant | Predictive model | The goal is triage, not an explanation |

#### Practical considerations

- **If the question is causal, statistics is the tool.** "Does treatment X reduce blood pressure?" asks about an effect; "which participants will have the largest drop?" asks about a prediction. They are different questions (see Lesson 4 and Lesson 9).
- **Regulatory and pre-specified analyses require the statistical framework.** Clinical trial primary endpoints are analysed with pre-specified statistical tests, not optimized predictive models.
- **A predictive model's coefficients are not effect estimates.** Regularization and optimization for predictive accuracy can produce coefficients that differ substantially from what a careful statistical analysis would report for the same data. The two interpretations should not be mixed.
- **When both seem plausible, start with the simpler statistical model.** If a logistic regression with a few pre-specified covariates answers the question, the added complexity of gradient-boosted trees may not be justified.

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

**1.** A research team wants to predict whether a patient will experience a serious adverse event during a trial. They also want to know each patient's individual probability. What type of task is this?

- a) Regression, because the output is a probability — a continuous number between 0 and 1
- b) Neither — probability prediction requires a dedicated statistical framework, not a machine-learning model
- c) Classification, because the outcome is a binary event; a classification model can still output a probability for each patient
- d) Both regression and classification simultaneously

<details>
<summary>Show answer</summary>

**c.** What determines the task type is the nature of the outcome — binary (event or no event) means classification. Classification models routinely output probabilities; that does not make the task a regression. Regression is used when the outcome itself is a continuous quantity, such as a lab value or a solubility measurement.
</details>

---

**2.** A model predicting treatment response achieves 91% accuracy on a dataset where only 9% of participants responded. A colleague calls this an excellent result. What is missing from that assessment?

- a) A model that always predicts non-response would also be 91% accurate, so the result means nothing without a baseline comparison
- b) The colleague should check whether a gradient-boosted tree would do better
- c) Accuracy above 90% is always reliable regardless of class distribution
- d) The model needs to be retrained on a balanced dataset before accuracy can be interpreted

<details>
<summary>Show answer</summary>

**a.** When one class is rare, a model can score very high accuracy by ignoring the rare class entirely. Comparing against the naive majority-class baseline — which costs nothing to compute — is the first step in judging whether the model has learned anything useful.
</details>

---

**3.** When fitting a logistic regression model to predict drug response from 50 clinical features, why is it important to add a regularization penalty?

- a) Regularization converts the logistic regression into a gradient-boosted tree, which handles more features
- b) Without regularization, the model may fit the training data too closely by assigning large coefficients to noise, and perform poorly on new patients
- c) Regularization removes correlated features from the model automatically
- d) Regularization is only needed when the number of features exceeds 100

<details>
<summary>Show answer</summary>

**b.** With many features relative to the number of subjects — common in clinical studies — an unregularized model can memorize the training data by inflating coefficients, a problem called overfitting. A regularization penalty keeps coefficients small, producing a model that generalizes better to patients not seen during training.
</details>

---

**4.** Why must a preprocessing step such as imputation or scaling be fitted only on the training data, not on the full dataset before splitting?

- a) Training data is larger, so fitting on it produces more accurate summary statistics
- b) Preprocessing statistics computed on training data are automatically valid for any future test dataset
- c) Fitting on the full dataset is acceptable as long as the test set is large enough
- d) Fitting on the full dataset lets information from the test set influence the model, making the evaluation look better than it really is

<details>
<summary>Show answer</summary>

**d.** If you compute the mean and standard deviation for scaling from all rows — including the test set — the model has already "seen" those test examples before evaluation. Keeping all preprocessing inside a pipeline that is fitted on training data only ensures that the test set is treated as genuinely new data.
</details>

---

**5.** A clinical team wants to know whether a new biomarker is independently associated with disease progression after adjusting for age and baseline severity. They ask whether to build a predictive model or run a statistical analysis. What do you recommend?

- a) A gradient-boosted tree, because it handles many features and captures nonlinear associations
- b) Train both and compare — permutation importance from the predictive model will answer the association question
- c) A statistical analysis with pre-specified covariates, because the question asks whether and how strongly the biomarker is associated with the outcome
- d) PCA followed by clustering, to find patient subgroups in which the biomarker matters

<details>
<summary>Show answer</summary>

**c.** Asking whether a specific variable is associated with an outcome, after accounting for other factors, is an inferential question. A pre-specified statistical model is designed to answer it with an effect estimate and uncertainty interval. A predictive model optimizes accuracy, not unbiased estimation; its feature importances reflect model reliance, not the strength or direction of a scientific association.
</details>
