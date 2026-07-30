# Scientific Analysis Explainer

[![skills.sh](https://skills.sh/b/YidanMeng/scientific-analysis-explainer)](https://skills.sh/YidanMeng/scientific-analysis-explainer)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An Agent Skill for auditing, explaining, documenting, and reviewing computational scientific analyses from the scientific question through reproducibility.

It helps an agent reconstruct the complete analytical chain:

> Scientific question → data → preprocessing → method → algorithm → software → metrics → figures and tables → interpretation → limitations → reproducibility

The skill is cross-disciplinary. It can be applied to omics, genetics, epidemiology, clinical research, statistical modelling, flow cytometry, imaging, spatial analysis, and machine learning.

## Why this skill exists

Scientific results are often explained from a final figure or metric without checking how that output was actually produced. This can lead to incorrect claims about packages, parameters, effect directions, biological mechanisms, causal evidence, or model performance.

Scientific Analysis Explainer requires an audit-first workflow:

- trace results to the generating code and upstream data;
- verify models, functions, parameters, contrasts, and transformations;
- explain central metrics mathematically and conceptually;
- distinguish measurements, model estimates, predictions, references, and priors;
- identify supported and unsupported interpretations;
- preserve a reproducibility record.

It uses the explicit label **“Not confirmed from the current project code.”** when an implementation detail cannot be verified.

## Modes

| Mode | Purpose |
|---|---|
| Audit | Map files, dependencies, analyses, figures, metrics, external references, and unresolved details |
| Explanation | Explain one analysis, metric, figure, or table from verified project evidence |
| Documentation | Create or update a multi-analysis Quarto or Markdown report |
| Review | Compare scientific claims with code and results to find omissions, mismatches, and overinterpretation |
| Presentation | Convert a verified explanation into concise slide-ready language while preserving evidence boundaries |

## Installation

List the skills available in this repository:

```bash
npx skills add YidanMeng/scientific-analysis-explainer --list
```

Install globally for Codex:

```bash
npx skills add YidanMeng/scientific-analysis-explainer \
  --skill scientific-analysis-explainer \
  --agent codex \
  --global
```

The same repository can be installed for another supported agent by changing the `--agent` value.

## Usage

### Audit a scientific project

```text
Use $scientific-analysis-explainer in audit mode for this project.

Map the script dependencies, analysis inventory, figure-to-code
relationships, metric definitions, external references, and unresolved
details. Stop after the audit and propose a documentation outline.
```

### Explain a figure

```text
Use $scientific-analysis-explainer to explain how this figure was generated.

Trace it to the generating code and explain the scientific question, input
data, preprocessing, method, software, metrics, visual encodings, supported
interpretation, limitations, and reproducibility.
```

### Document a project

```text
Use $scientific-analysis-explainer in documentation mode.

Audit the analyses first, then create a Quarto report using the bundled
scientific analysis summary template. Base every implementation-specific
statement on inspected code and report anything that remains unverified.
```

### Review scientific claims

```text
Use $scientific-analysis-explainer in review mode to determine whether the
claims in my Results section are supported by the code and outputs.

Identify incorrect metric definitions, unsupported causal or mechanistic
language, missing uncertainty, and reproducibility gaps.
```

## Included resources

- [`SKILL.md`](skills/scientific-analysis-explainer/SKILL.md) — core workflow and operating rules.
- [`metric_explanation_guide.md`](skills/scientific-analysis-explainer/references/metric_explanation_guide.md) — a structured framework for explaining statistical quantities.
- [`evidence_and_language_guide.md`](skills/scientific-analysis-explainer/references/evidence_and_language_guide.md) — evidence hierarchy and reporting-language safeguards.
- [`domain_examples.md`](skills/scientific-analysis-explainer/references/domain_examples.md) — optional inspection prompts for major scientific domains.
- [`scientific_analysis_summary.qmd`](skills/scientific-analysis-explainer/templates/scientific_analysis_summary.qmd) — a generic HTML-renderable Quarto report template.

## Design principles

- Inspect implementation before making implementation-specific claims.
- Do not infer methods from figure appearance or filenames.
- Separate observed, estimated, predicted, reference-derived, and prior-supported findings.
- Explain what every central metric does and does not represent.
- Use limitations that could materially change the scientific claim.
- Do not modify analytical code or numerical results during documentation unless explicitly requested.
- Load domain-specific references only when relevant.

## Repository structure

```text
scientific-analysis-explainer/
├── README.md
├── LICENSE
└── skills/
    └── scientific-analysis-explainer/
        ├── SKILL.md
        ├── agents/
        │   └── openai.yaml
        ├── references/
        │   ├── domain_examples.md
        │   ├── evidence_and_language_guide.md
        │   └── metric_explanation_guide.md
        └── templates/
            └── scientific_analysis_summary.qmd
```

## Validation

Validate the skill frontmatter and structure with the Agent Skills reference validator:

```bash
skills-ref validate ./skills/scientific-analysis-explainer
```

Before publishing a change, also verify that:

1. the `skills` CLI discovers the skill;
2. all relative links resolve;
3. the Quarto template renders;
4. no project-specific paths, datasets, or numerical results were introduced.

## Scope

This skill improves analytical explanation and documentation. It does not independently validate the scientific design, data quality, model assumptions, or biological truth of an analysis. Those conclusions remain dependent on the inspected project evidence and appropriate domain expertise.

## License

Released under the [MIT License](LICENSE).
