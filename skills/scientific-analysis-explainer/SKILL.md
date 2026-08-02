---
name: scientific-analysis-explainer
description: Audit, explain, document, or review computational scientific analyses by tracing the complete chain from scientific question and data through preprocessing, methods, software, metrics, figures, interpretation, limitations, and reproducibility. Use for project audits; explanations of analyses, metrics, figures, or tables; Quarto or Markdown analysis documentation; evidence-aware Results review; and verified slide-ready summaries across omics, genetics, epidemiology, statistics, clinical research, flow cytometry, imaging, spatial analysis, and machine learning.
---

# Scientific Analysis Explainer

Reconstruct analytical logic from project evidence. Explain not only what an analysis produced, but how the result arose, why the method fits the question, what every central metric means, what the evidence supports, and what it does not support.

## Select the mode

Infer the narrowest mode that satisfies the request. State the selected mode in the first work update.

- **Audit**: map files, dependencies, analyses, figures, metrics, references, and uncertainties. Stop after the audit when the user requests approval before documentation.
- **Explanation**: explain one analysis, metric, figure, or table. Audit only the relevant path through the project.
- **Documentation**: create or update a multi-analysis Quarto or Markdown report.
- **Review**: compare existing scientific prose with code and results; identify unsupported claims, omissions, and mismatches. Do not rewrite unless asked.
- **Presentation**: turn an already verified explanation into concise slide-ready language without weakening the evidence distinctions.

If the user gives no project or source artifacts, explain from supplied context and label anything not verified from implementation. Do not imply a code audit occurred.

## Load only the needed resources

- Read [references/metric_explanation_guide.md](references/metric_explanation_guide.md) whenever central metrics or statistical quantities must be explained.
- Read [references/evidence_and_language_guide.md](references/evidence_and_language_guide.md) whenever interpreting results, reviewing claims, documenting limitations, or preparing presentation language.
- Read only the relevant sections of [references/domain_examples.md](references/domain_examples.md) after identifying the project domain. Domain examples are prompts for inspection, not universal requirements.
- For documentation mode, copy and adapt [templates/scientific_analysis_summary.qmd](templates/scientific_analysis_summary.qmd). Do not edit the bundled template during a project task.

## Apply the audit-first rule

Inspect the actual project before making implementation-specific claims.

1. Inspect version-control status without altering it.
2. Locate relevant scripts, notebooks, configurations, input manifests, saved objects, results, figures, tables, and environment files. Prefer targeted file and text searches.
3. Establish execution order from explicit calls, object/file dependencies, workflow configuration, and code—not filename order alone.
4. Inventory only analyses actually present.
5. Trace each in-scope result, figure, and table backward to its generating code and upstream inputs.
6. Verify the language, package/software, function/command, model, parameters, thresholds, contrasts, reference levels, transformations, seeds, and versions directly from evidence.
7. Identify external datasets, databases, signatures, priors, pretrained models, and imported results. Separate imported from calculated results.
8. Record missing, contradictory, or unverified details.
9. In audit or documentation mode, propose the report outline from the confirmed inventory.

Never infer implementation details solely from figure appearance, filenames, script names, common practice, assumed defaults, prior conversation, or general domain knowledge. A loaded package is not proof that it generated a result.

Use this exact label for unresolved implementation facts:

> Not confirmed from the current project code.

An explicit assumption may be useful for a conceptual explanation, but label it as an assumption and never convert it into a project fact.

## Build the verified analysis map

For each analysis, capture:

| Field | Required evidence |
|---|---|
| Scientific question | Study aim plus what the code estimates, tests, classifies, or predicts |
| Inputs | Files/objects, unit of observation, sample size, variables, groups, contrasts, hierarchy, missingness |
| Preprocessing | Ordered QC, filters, normalization, transformations, batch handling, feature selection, splits |
| Method | Model/algorithm, estimand or target, formula, covariates, assumptions, resampling, correction |
| Implementation | Language, software/package, version, function/command, arguments, seed, configuration |
| Metrics | Formula or algorithm, contributing data, scale, direction, comparability, uncertainty, non-meaning |
| Outputs | Result objects, tables, figures, and filenames |
| Interpretation | Numerical, statistical, scientific, and external-reference components |
| Limitations | Analysis-specific unsupported conclusions and assumption failures |
| Reproducibility | Upstream dependencies, code location, environment, unresolved issues |

For multi-analysis audits, also produce:

- a project/file map;
- a script or workflow dependency map;
- an analysis inventory;
- a figure/table-to-code map;
- a metric inventory;
- an external-reference/prior inventory;
- an unresolved-details register.

Use a compact Mermaid graph only when dependencies or branching are materially clearer visually.

## Explain every confirmed analysis

Use this sequence, omitting only genuinely inapplicable items:

1. **Scientific question** — classify it as descriptive, association, causal, prediction, classification, mechanistic/pathway, or exploratory. Do not relabel exploratory work as confirmatory.
2. **Input data** — identify objects/files, observations, sample size, outcomes, predictors, groups, contrasts, hierarchy, inclusion/exclusion, missingness, external references, and the relevant denominator/background/training population.
3. **Preprocessing** — report the exact order of QC, filtering, normalization, transformation, scaling, batch handling, outlier handling, imputation, aggregation, identifier conversion, feature selection, and data splitting. Explain interpretation-changing steps and leakage safeguards.
4. **Method and rationale** — state the estimand or prediction target, model/algorithm, formula, assumptions, covariates, interactions, random effects, weights/offsets, regularization, similarity measures, optimization, resampling, multiplicity control, and important thresholds. Explain what the method does and why it suits the question and data structure.
5. **Software implementation** — verify language, package/software, version, function/command, arguments, configuration, seed, environment, and upstream/downstream objects.
6. **Key metrics and mathematical intuition** — follow the metric guide. Explain why the calculation has its structure and how different input patterns affect it.
7. **Figure/table construction** — trace generating code, source object, reporting dataframe, filters, aggregation, ordering, aesthetics, panels, annotations, uncertainty, significance marks, transformations, reference lines, labels, package/function, and output file. Explain each visual encoding only after confirming it.
8. **Results and interpretation** — separate:
   - numerical result: what was observed, estimated, ranked, or predicted;
   - statistical interpretation: uncertainty, test evidence, multiplicity, performance, or robustness;
   - scientific interpretation: what the result suggests for the question;
   - external-reference/prior inference: what depends on a database, atlas, signature, network, pretrained model, or external population.
9. **What cannot be concluded** — name the most relevant overinterpretations; do not paste generic disclaimers.
10. **Reproducibility record** — give code path/section, inputs, outputs, functions, arguments, versions, seeds, configurations, dependencies, and remaining gaps.

## Construct a project-specific evidence hierarchy

Classify claims before summarizing them. Candidate categories include direct measurement, derived measurement, model-estimated association, statistically enriched pattern, reference-based similarity, prior-network inference, database-listed candidate, fitted-model prediction, visualization-based ranking, and experimental validation.

Do not assume that list order equals evidential strength. Adapt the hierarchy to the scientific question and design. Never collapse:

- observed with predicted;
- measured with reference-derived;
- association with causation;
- candidate with validated;
- statistical significance with biological importance;
- similarity with abundance;
- ranking with probability;
- model explanation with mechanism.

For reports and presentations, include a project-specific **Avoid / Prefer** table based on the evidence and language guide.

## Create documentation safely

In documentation mode:

1. Confirm the audit map before drafting definitive Methods or Results text.
2. Preserve analytical scripts, numerical results, and existing outputs.
3. Create documentation separately unless the user explicitly requests an update.
4. Use project-relative paths where the project convention supports them.
5. Prefer saved results for documentation; do not rerun expensive analyses unless needed and authorized.
6. Put concise summaries in the main text and large result tables in appendices or linked artifacts.
7. Use equations, cross-references, collapsible code, and a data-flow diagram only when they improve understanding.
8. Render the document and fix documentation-specific errors. Do not silently change analysis code or numbers to make rendering succeed.
9. If code correction is requested, separate the audit finding, proposed code change, and resulting numerical changes.

### Workflow diagram requirement

When documentation mode includes an analysis workflow diagram, create exactly
one complete workflow diagram with two synchronized outputs:

1. A static SVG for embedding in the Quarto report.
2. An interactive HTML version with draggable nodes and automatically updating
   edges.

Both outputs must use the same node and edge definitions. Do not split the
workflow into multiple diagrams. Use a clean fixed layout for the static
version, with grouped stages, orthogonal or minimally crossing edges, and
English figure labels unless the user requests another language. The
interactive version should start from the same layout and allow the user to
drag boxes without changing the workflow semantics.

Use descriptive output names such as:

- `analysis-workflow.svg`
- `analysis-workflow.html`

If an interactive diagram cannot be produced in the current environment,
create the static SVG and report the limitation explicitly.

## Validate before completion

Check:

- every documented analysis and output exists;
- inputs, outputs, execution order, packages, functions, formulas, reference levels, contrasts, thresholds, filters, and transformations match the code;
- effect directions and valid comparison scopes are correct;
- raw and adjusted P values are distinguished;
- uncertainty is reported when relevant;
- prediction, explanation, association, causation, reference inference, and validation remain distinct;
- figure/table mappings match the plotting/reporting data;
- metric definitions match the implementation;
- limitations and reporting language are analysis-specific;
- paths resolve and the requested document renders;
- original analytical code and numerical outputs were not changed unless explicitly requested.

Report validation performed, failures, and unresolved issues. Never claim successful rendering or verification without performing it.

## Return mode-appropriate deliverables

- **Audit**: audit summary, maps/inventories, unresolved details, proposed outline.
- **Explanation**: verified analytical chain, metric/visual explanation, supported and unsupported interpretations, provenance.
- **Documentation**: audit summary, completed source document, rendered output, validation report, unresolved issues.
- **Documentation with a workflow diagram**: the completed source document,
  one static workflow SVG, one draggable workflow HTML, and a validation note
  confirming that both versions contain the same nodes and edges.
- **Review**: evidence-backed findings with precise source locations and recommended language.
- **Presentation**: concise slide-ready structure plus evidence/limitation language.

Example invocations:

- `Use $scientific-analysis-explainer in audit mode for this project.`
- `Use $scientific-analysis-explainer to explain how this figure was generated.`
- `Use $scientific-analysis-explainer to document all analyses in a Quarto report.`
- `Use $scientific-analysis-explainer in documentation mode to create the verified analysis report and exactly one complete workflow diagram with synchronized static SVG and draggable HTML versions.`
- `Use $scientific-analysis-explainer to review whether my Results claims are supported by the code.`
- `Use $scientific-analysis-explainer to convert the verified explanation into presentation slides.`
