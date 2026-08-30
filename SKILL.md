---
name: ieee-writing
description: Draft, restructure, polish, review, or prepare IEEE-style engineering and computing manuscripts from author-provided claims, experiments, figures, code notes, and references. Uses evidence-preserving controls against generic AI prose for IEEE Transactions, journals, conferences, and letters; abstracts, introductions, related work, methods, algorithms, systems, results, discussions, conclusions, IEEE numbered citations, reproducibility statements, or pre-submission checks. Trigger on IEEE paper writing, IEEE manuscript, IEEE format, IEEE citation, Transactions paper, conference paper, engineering-paper polish, 去AI味, 工程论文写作, IEEE论文, or IEEE投稿.
---

# IEEE Technical Writing

This is an evidence-first authoring skill for IEEE engineering and computing
papers. It supplies reasoning and drafting procedures; it is not a substitute
for the current author instructions of a named venue.

## Operating rules

1. Read `manifest.yaml`, then every file under `always_load`.
2. Detect one value for `task`, `paper_type`, `venue`, and `language`; detect
   one or more requested `section` values. State the detected values briefly
   before drafting.
3. Read only the matching fragments from the manifest. Load references only
   when their stated condition applies.
4. For a manuscript task, execute `static/core/workflow.md` in order. Do not
   write a full section from guessed evidence or a guessed contribution.
5. Treat the named venue's current author instructions as controlling for page
   limits, abstract length, templates, reference requirements, anonymization,
   data/code statements, ethics disclosures, and submission files. Verify those
   instructions online when exact compliance is requested.
6. For drafting, polishing, rewriting, or a final manuscript review, apply
   `static/core/anti-template-prose.md` and `static/core/ai-writing-risks.md`.
   They remove generic AI phrasing while preserving technical meaning,
   uncertainty, citations, mathematics, and the author's defensible level of
   confidence.

## Core writing standard

Write a technical argument, not a laboratory diary or a feature list. The
default contribution chain is:

`operational problem -> existing limitation -> technical idea -> implementation or design -> controlled evidence -> scope and trade-off`

Every central claim needs a traceable evidence path. For an algorithm or
system, that normally includes an appropriate comparator, an evaluation setup,
the relevant metric, and a condition or limitation under which the claim may
not hold. Never invent data, baselines, significance tests, complexity claims,
implementation details, citations, or performance numbers.

## Results and full-paper work

When drafting Results, Experiments, Evaluation, or a full manuscript, load
`static/core/evidence-discipline.md` before making the outline. Build a
claim-to-evidence table, decide the role of every figure and table, and write
the shortest complete verification chain. Preserve conclusion-changing failures
and negative results in the main text; move only non-central diagnostics and
exhaustive parameter sweeps to supplementary material or an appendix when the
venue allows it.

## Citation and IEEE style boundary

Load `static/core/reference-style.md` for citation or bibliography work. IEEE
normally uses numeric citations in square brackets in order of first mention,
but exact reference formatting must be generated or checked against the current
IEEE Reference Guide or the target venue template. Cite sources that directly
support the statement; do not pad a reference list or manufacture bibliographic
metadata.

## Deliverables

Return the requested prose plus the artifacts required by
`static/core/output-format.md`. For an initial submission package, return a
readiness list rather than forcing administrative requirements into the
manuscript narrative.

## Manuscript-language boundary

Do not allow this skill's internal working vocabulary to leak into manuscript
prose. Words such as `contract`, `ledger`, `audit`, `gate`, `firewall`,
`invariant`, `guardrail`, `scaffold`, `blueprint`, `toolkit`, `pipeline`,
`framework`, `hash`, or `trace` require a concrete, discipline-specific
referent. In a normal IEEE paper, prefer the actual method, model, procedure,
test, table, requirement, checksum, data structure, or result. Keep internal
labels in private planning notes only.

## Source-preservation boundary

When editing LaTeX, Markdown, or Word-derived manuscript text, preserve every
scientific invariant unless the author explicitly changes it: values, units,
metrics, rankings, comparison directions, dataset and protocol details,
qualifiers, failure cases, limitations, citations, equations, labels,
cross-references, tables, figures, and disclosures. A clearer sentence never
justifies a changed scientific claim.

## What this skill does not do

- It does not determine acceptance standards for a specific venue without
  checking that venue's current instructions.
- It does not create or falsify experiments, results, human-subject approvals,
  conflicts, or authorship information.
- It does not replace a venue template, plagiarism screening, reference manager,
  or expert review of mathematics, safety, or domain-specific compliance.
