# Metric Explanation Guide

Use this reference for every central statistical quantity or model output. Select only the questions that apply; explicitly mark inapplicable sign or zero interpretations.

## Required explanation card

For each metric, record:

1. **Name and role** — What quantity is this, and why does it appear in this analysis?
2. **Exact implementation** — Where is it calculated, by which package/function/code expression, and with which arguments?
3. **Definition** — Give the formula or algorithm. Define every symbol, denominator, baseline, transformation, and correction.
4. **Contributing data** — Identify observations, features, weights, reference sets, predictions, or priors entering the calculation.
5. **Scale and units** — State units, bounds, transformed scale, and whether it is signed.
6. **Direction** — Explain positive, negative, and zero values when meaningful. If not meaningful, say so.
7. **Magnitude** — Explain high and low values, including whether practical importance has a domain threshold.
8. **Valid comparison scope** — State whether comparisons are valid across genes, samples, groups, models, folds, datasets, or analysis runs.
9. **Uncertainty** — Identify standard errors, intervals, test statistics, resampling variation, or the absence of uncertainty quantification.
10. **Assumptions and sensitivity** — Name the assumptions, prevalence, background, normalization, class balance, threshold, or reference choices that affect it.
11. **Non-meaning** — State the closest tempting but incorrect interpretation.
12. **Intuition** — Explain why this calculation is preferable to a naive mean, overlap, percentage, correlation, or unadjusted comparison.

Do not define a metric by acronym expansion alone. Distinguish a formula implemented in the code from a general textbook definition.

## Formula presentation

Use a displayed equation only when it improves clarity. Immediately follow it with:

- plain-language interpretation;
- a minimal conceptual example or input-pattern comparison;
- implementation-specific details;
- boundary cases such as zeros, missing values, imbalance, or a weak denominator.

If software computes the metric through a complex algorithm, describe the algorithmic stages and cite the exact implementation rather than inventing a closed-form formula.

## Common metric families

### Effects and associations

For mean differences, regression coefficients, odds ratios, hazard ratios, correlations, interactions, and standardized effects, verify:

- reference group and contrast direction;
- outcome and predictor scales;
- adjustment set;
- link function;
- unit change represented;
- whether the estimate is conditional, marginal, standardized, or transformed;
- whether the claim is association, prediction, or a defensible causal estimand.

Subgroup estimates differing in significance do not establish a subgroup interaction. Verify the interaction test.

### Uncertainty and hypothesis tests

For standard errors, confidence intervals, test statistics, P values, and adjusted P values, verify:

- sampling or model basis;
- null hypothesis;
- alternative and sidedness;
- degrees of freedom or approximation;
- confidence level;
- multiplicity family and correction;
- whether intervals and P values correspond to the same estimand.

A P value is not the probability that the null hypothesis is true. An adjusted P value is not an effect size. Nonsignificance is not proof of no effect.

### Enrichment, ranking, and similarity

For enrichment, normalized scores, rank scores, similarity, latent dimensions, or reference scores, verify:

- source universe/background;
- ranked versus unranked inputs;
- direction convention;
- normalization;
- permutations/resampling;
- set-size filters;
- database/reference version;
- whether scores are comparable across sets, contrasts, or runs.

Overlap is not necessarily enrichment. Similarity is not abundance. Rank is not probability. A database-derived or expression-supported score is not automatically biological activity or statistical significance.

### Classification and prediction

For accuracy, sensitivity, specificity, precision, recall, F1, ROC AUC, PR AUC, probabilities, calibration, and prediction error, verify:

- outcome definition and positive class;
- train/tune/test split;
- resampling unit and grouping;
- threshold;
- class balance/prevalence;
- optimism or leakage safeguards;
- internal versus external validation;
- confidence intervals;
- calibration and discrimination separately.

Accuracy without prevalence is incomplete. ROC AUC is not calibration. PR AUC depends strongly on prevalence. Cross-validation performance does not by itself establish transportability.

### Feature importance and explanation

For coefficients, permutation importance, impurity importance, SHAP values, or saliency:

- identify whether the explanation is global or local;
- state the prediction scale and baseline;
- account for correlated features;
- distinguish association with model output from a scientific mechanism;
- avoid causal language without a causal design.

## Comparison audit

Before saying one value is “higher” or “better,” verify:

- same definition and software settings;
- same denominator/background/reference;
- same scale and transformation;
- same evaluated population;
- same validation design;
- same direction convention;
- adequate uncertainty for the comparison.

When these do not match, explain why the numbers are not directly comparable.
