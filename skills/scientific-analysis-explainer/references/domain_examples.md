# Domain Inspection Examples

Use only the section matching the project. These are inspection prompts, not mandatory workflows or evidence that a method was used.

## Contents

1. Regression and mixed-effects models
2. Epidemiology and clinical studies
3. Omics and enrichment
4. Genetics, GWAS, GRS, and PRS
5. Single-cell and deconvolution
6. Flow cytometry
7. Image and spatial analysis
8. Machine learning

## 1. Regression and mixed-effects models

Trace:

scientific question → observation hierarchy → outcome/predictors → formula → coding/reference levels → fixed and random effects → estimation → contrasts → uncertainty → diagnostics → table/forest plot.

Verify family/link, transformations, interaction terms, random-effects structure, repeated-measure unit, weights, missing-data behavior, degrees-of-freedom method, multiplicity, and marginal versus conditional estimates.

Common overclaims: interpreting association causally; treating nonsignificance as no effect; comparing subgroup P values without an interaction; describing a random effect as an individual-level causal effect.

## 2. Epidemiology and clinical studies

Trace:

target population → eligibility → exposure/intervention → outcome → follow-up → estimand → confounder strategy → model → missingness/censoring → sensitivity analysis → effect estimate.

Verify time origin, risk set, competing events, censoring assumptions, covariate timing, immortal-time risks, model adjustment, matching/weighting, balance checks, and estimand scale.

Common overclaims: causal language from observational adjustment alone; odds interpreted as risk; hazard ratio interpreted as a constant risk ratio; generalization beyond the sampled population.

## 3. Omics and enrichment

Trace:

measurement matrix → sample/feature QC → normalization/transformation → design matrix → contrasts → feature-level model → multiple testing → ranking/selection → gene-set or reference analysis → visualization.

Verify identifiers, gene/feature universe, low-count filtering, normalization location, batch terms, contrast direction, ranking statistic, gene-set version, set-size limits, permutation/multilevel settings, and adjusted-P family.

Common overclaims: enrichment as direct pathway activation; signature similarity as cell abundance; adjusted P value as effect size; ligand or regulator activity as validation of a specific mechanistic pair.

## 4. Genetics, GWAS, GRS, and PRS

Trace:

genotype/sample QC → ancestry/population structure → phenotype definition → association model → covariates → variant testing → multiple testing → locus visualization → score construction → validation.

Verify genome build, allele orientation, imputation quality, minor-allele filters, relatedness, ancestry components, case/control coding, dosage model, meta-analysis method, clumping/thresholding or shrinkage, weight source, overlap between discovery and target samples, and validation population.

Common overclaims: association as functional causality; PRS as deterministic individual risk; variance explained across incompatible scales/populations; transportability across ancestries without validation.

## 5. Single-cell and deconvolution

Trace:

raw matrix or reference → cell/sample QC → normalization → batch integration → dimensional reduction → clustering/annotation → pseudobulk or cell-level inference → reference construction → decomposition/similarity → differential testing.

Verify the biological replicate unit, doublet handling, integration versus testing matrix, marker source, annotation uncertainty, compositional structure, donor effects, reference compatibility, score constraints, and whether outputs are proportions, contributions, or similarities.

Common overclaims: treating cells as independent biological replicates; interpreting reference scores as validated proportions; equating cluster labels with homogeneous cell types; interpreting state changes solely as abundance changes.

## 6. Flow cytometry

Trace:

FCS files → instrument/QC → compensation or unmixing → transformation → gating → population definition → sample summary → statistical model → visualization.

Verify panel, controls, spillover matrix, gating hierarchy, gate provenance, transformation parameters, denominator for percentages, event thresholds, batch/instrument effects, replicate unit, and blinding.

Common overclaims: percentages without a stated parent gate; treating automated clusters as validated populations; confusing fluorescence intensity shifts with cell counts.

## 7. Image and spatial analysis

Trace:

raw acquisition → calibration/QC → preprocessing → segmentation/detection → object definition → feature extraction → spatial aggregation → statistical comparison → overlay/heatmap.

Verify pixel/physical scale, channels, illumination correction, registration, segmentation model/version, thresholds, object linking, excluded regions, field/sample hierarchy, spatial null model, and whether shown images are representative or selected.

Common overclaims: object-level pseudoreplication; interpreting segmentation confidence as biological certainty; using a visual overlay as quantitative validation; ignoring field or subject clustering.

## 8. Machine learning

Trace:

prediction question → target definition → cohort/split → feature construction → preprocessing fit scope → model → tuning → validation → metrics → calibration → explanation → deployment population.

Verify split before preprocessing, grouped/temporal splitting, leakage, class balance, nested tuning, seeds, hyperparameter search, threshold selection, internal/external validation, confidence intervals, calibration, missing-data behavior at inference, and comparison baselines.

Common overclaims: test reuse during tuning; cross-validation as external validation; feature importance as mechanism; discrimination as calibration; performance as transportability.
