# Evidence and Language Guide

Use this reference to align claims with the study design, computation, and external evidence.

## Build the evidence ledger

For every important claim, record:

| Claim component | Questions |
|---|---|
| Source | Was it measured, derived, estimated, predicted, imported, curated, or visually selected? |
| Scope | Which samples, population, assay, model, contrast, and time point support it? |
| Uncertainty | What interval, test, resampling, sensitivity analysis, or validation accompanies it? |
| Dependency | Does it rely on an external atlas, signature, database, prior, pretrained model, or threshold? |
| Design strength | Is the design descriptive, associational, predictive, quasi-experimental, causal, or experimentally validated? |
| Limitation | What is the most plausible nearby overclaim? |

Construct a project-specific evidence hierarchy. Do not use a universal ranking when evidence types answer different questions.

## Required separations

Keep these claim types distinct:

- direct measurement versus transformation or model estimate;
- observed outcome versus fitted or predicted outcome;
- association versus causation;
- statistical evidence versus scientific magnitude;
- internal validation versus external transportability;
- reference similarity versus literal composition or abundance;
- database membership versus context-specific activity;
- ligand/feature/pathway prioritization versus mechanistic validation;
- model explanation versus biological mechanism;
- visual ranking versus inferential probability.

## Four-layer interpretation

Write interpretation in this order:

1. **Numerical** — what was observed, estimated, ranked, or predicted, including direction and scale.
2. **Statistical** — uncertainty, evidence against a null, multiplicity, fit, validation, or robustness.
3. **Scientific** — the bounded implication for the stated question.
4. **External/prior-based** — the portion requiring a reference dataset, signature, database, network, or pretrained model.

Then add **What cannot be concluded**, naming the closest analysis-specific overinterpretation.

## Avoid / Prefer patterns

Adapt wording to the actual evidence; do not paste these mechanically.

| Avoid | Prefer |
|---|---|
| “X caused Y.” | “X was associated with Y after adjustment for the specified covariates.” |
| “The pathway was activated.” | “Genes in the pathway were positively enriched in the specified ranked result.” |
| “This cell population increased.” | “The contribution from the corresponding reference expression profile increased.” |
| “The interaction was validated.” | “The interaction was prioritized by the stated database, expression, model, or prior-network criteria.” |
| “The model works.” | “The model achieved the reported performance under the specified validation design.” |
| “There was no effect.” | “The analysis did not provide sufficiently precise evidence of an effect under the specified model and sample.” |
| “Groups differ because one P value is significant.” | “A direct group-by-effect interaction test is required to establish differential effects.” |
| “Feature X drives the biology.” | “Feature X contributed strongly to the fitted model’s predictions under this explanation method.” |
| “The score is a probability.” | “The score is a ranking/similarity quantity on the implementation’s defined scale.” |

## Design-specific safeguards

### Association and causal language

Use causal verbs only when the estimand, identification assumptions, design, and analysis justify them. Otherwise prefer “associated with,” “corresponded to,” or “was consistent with.”

### Enrichment and signatures

State the input ranking or tested gene list, background, reference gene set, and direction. Enrichment supports coordinated representation of a set under that method; it does not alone prove pathway activation, cellular abundance, or mechanism.

### Reference-based analyses

Name the reference and what is matched or decomposed. State whether output is a proportion, contribution, score, or similarity. Reference-profile changes may reflect abundance, state, technical compatibility, or mixtures of these.

### Candidate interactions and networks

Separate database evidence, endpoint expression, treatment response, ligand/activity evidence, pair filtering, score calculation, and visualization selection. A listed and expression-supported pair is a candidate unless experimentally tested.

### Prediction

State the target, population, validation design, leakage controls, discrimination, calibration, and uncertainty. Do not generalize beyond the evaluated setting without external validation.

### Feature attribution

Describe what the attribution method says about the fitted model. Do not translate importance into causality or mechanism without separate evidence.

## Limitation selection

Choose limitations that could change the claim:

- confounding, selection, or missingness;
- model misspecification or assumption failure;
- reference/population mismatch;
- measurement error or preprocessing dependence;
- multiple testing or researcher degrees of freedom;
- small sample or unstable estimates;
- leakage, overfitting, or limited validation;
- arbitrary thresholds or ranking truncation;
- lack of experimental or external validation.

Explain the direction or nature of the potential impact when supported. Avoid generic boilerplate lists.

## Presentation compression

When converting to slides, preserve:

- what is measured versus inferred;
- effect direction and scale;
- uncertainty or validation design;
- the external reference/prior dependency;
- one key limitation.

Shorter language must not become stronger language.
