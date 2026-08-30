# ieee-writing

`ieee-writing` is a standalone, agent-readable skill package for drafting and
reviewing IEEE-style technical manuscripts. It is designed for engineering and
computing research papers, including Transactions/journal, conference, and
letters submissions.

It also contains an evidence-preserving anti-template prose pass. This is not a
blind banned-word filter or a request to make scientific prose casual. It
removes generic transitions, empty praise, nested modifiers, repeated claims,
defensive boilerplate, and unexplained process jargon such as `audit`,
`contract`, or `ledger` only when a more specific author-supported statement is
available. It separately checks that polishing did not change results, metrics,
comparisons, citations, equations, limitations, or disclosures.

## Scope

The package helps an agent turn author-provided claims, methods, figures,
evaluation results, code notes, and confirmed literature into a manuscript
argument. Its center of gravity is the technical verification chain:

```text
problem -> limitation -> contribution -> design -> controlled evaluation -> boundary
```

It does not fabricate experiments or bibliographic data, and it does not claim
to be an official IEEE policy document. Exact venue requirements are verified
against current official sources.

## Use

Install or point an agent's skill path at this folder, then request work in
natural language, for example:

```text
Use ieee-writing to turn these experiment tables and method notes into an IEEE
Transactions Results and Discussion section. The target is IEEE T-PAMI.
```

```text
Use ieee-writing to review this conference paper for claim-evidence gaps,
baseline fairness, IEEE citation order, reproducibility details, and page-budget
compression opportunities.
```

```text
Use ieee-writing to translate these Chinese algorithm notes into an IEEE-style
Method and Evaluation section without inventing experiments.
```

```text
Use ieee-writing to remove template-like AI phrasing from this IEEE manuscript.
Keep every result, qualifier, citation, equation, table, and limitation intact;
return a claim-evidence-limit table and source-comparison status.
```

## Layout

- `SKILL.md`: entry point and operational instructions.
- `manifest.yaml`: selective routing for task, paper type, section, venue, and
  source language.
- `static/core/`: universal workflow, claim discipline, evidence handling,
  references, anti-template prose controls, AI-writing risk checks, output
  format, and compliance rules.
- `static/fragments/`: drafting rules for tasks, paper types, sections, venues,
  and languages.
- `references/`: official-source map, authoring scaffolds, and preflight list.
- `corpus/communications/`: local corpus documentation. Downloaded IEEE Xplore
  full texts and OCR conversions remain excluded from version control.

## Research basis

The package was authored with current IEEE Author Center guidance as a baseline,
including article structure, editorial style/reference resources,
reproducibility guidance, and submission/ethics policies. See
`references/official-sources.md`; always check the target venue's current
instructions before final submission.

The communications route is additionally informed by a small local sample of
recent IEEE Communications Society articles. See
`references/ieee-communications-corpus.md` for the bibliographic record,
structural observations, and conversion limitations; copyright-restricted source
documents are intentionally not distributed with this repository.
