# IEEE manuscript workflow

## 1. State the contribution

Write one sentence before prose:

> For [task/setting], we introduce [technical contribution] to address
> [specific limitation], and evaluate it against [comparators/protocol] using
> [metrics], showing [bounded result] under [conditions].

If this cannot be written, list the missing links rather than papering over
them with polished language.

## 2. Lock terminology and notation

Create a compact list of canonical names, abbreviations, symbols, units,
datasets, metrics, hardware names, and capitalized method labels. Define an
abbreviation at first use and preserve the same form throughout title, abstract,
body, figures, tables, captions, and references.

## 3. Build a verification plan before paragraph prose

Create a claim-to-evidence table. For every main claim, record:

`claim | evidence anchor | comparator or counterfactual | metric | protocol/condition | figure/table | strongest defensible wording | limitation/counter-evidence`

Then map each planned paragraph to exactly one job: problem, gap, contribution,
design rationale, mechanism, implementation detail, evaluation claim,
comparison, failure boundary, or implication. Split paragraphs that carry two
unrelated jobs.

## 4. Confirm the plan

For a full section or full paper with material ambiguity, show and wait for
confirmation of:

- the one-sentence contribution statement;
- paper type, venue, requested section, and known page limit;
- the paragraph map and the lead evaluation result;
- canonical terms and material assumptions;
- at most three high-leverage questions.

Skip this confirmation step only when the contribution, evidence, and boundary are all
unambiguous. In that case state the detected settings and contribution statement
in one short line, then proceed.

## 5. Draft in evidence-first order

For empirical and technical work, stabilize the evaluation narrative and method
description first. Then draft the Introduction around the evaluation question,
the Discussion/Conclusion around validated implications, and the Abstract last.
Do not use an Introduction to promise a result the evaluation does not establish.

## 6. Use claim-first evidence paragraphs

Open each evaluation paragraph with its bounded finding. Follow with the
comparator, setup, quantitative support, and the narrow inference it permits.
Keep detailed protocol information in Methods or the experiment setup; do not
force the reader to recover it from a caption or supplement.

## 7. Check technical completeness

Verify that the draft identifies the task, input/output or system boundary,
baselines, data split or workload, metrics, implementation environment,
reproducibility materials, and significant assumptions. A valid technical claim
should be independently inspectable, even if the exact venue does not require a
separate reproducibility checklist.

## 8. Check prose and IEEE conventions

- Keep one central message per paragraph and make logical relations explicit.
- Use established IEEE terminology and acronym definitions; avoid unexplained
  marketing language.
- Run the anti-template prose pass: replace generic transitions, praise words,
  and vague performance claims with the actual comparison, condition, value, or
  consequence already established in the manuscript. Do not impose a fixed
  sentence length or a universal forbidden-word list; technical terms such as
  `robust` or `novel` remain valid when precisely defined and evidenced.
- Prefer direct actor-action-object syntax where it clarifies responsibility.
  Split nested modifiers and overloaded sentences, but retain equations and
  qualification where they carry necessary technical meaning.
- State limitations as a tested boundary and its next validation step. Remove
  empty apologies or self-discrediting language, but never hide a material
  limitation or use forward-looking language to disguise missing evidence.
- Insert citations at the claim they support, in numeric order of first mention.
- Refer to every figure, table, and equation in the text, and do not duplicate a
  complete numerical report in both prose and caption.
- Run a terminology, units, symbols, and claim-versus-table consistency pass.
- Check for out-of-place meta-language. Remove words such as `contract`,
  `ledger`, `audit`, `gate`, `firewall`, `guardrail`, `scaffold`, `blueprint`,
  `toolkit`, `pipeline`, `hash`, and `trace` unless the paper defines that
  object or the domain convention requires it.

## 9. Revise locally and prevent accretion

When feedback identifies a local flaw, edit the corresponding claim, evidence
paragraph, table/figure reference, or boundary rather than rewriting sound text.
Every proposed addition must state its function and replace, combine with, or
delete redundant text where possible. Return to the plan-confirmation step only when
the core contribution or evidence plan changed.

## 10. Compare source and revision after substantive polish

For a full-manuscript rewrite or any edit to source files, compare before and
after versions at the proposition level. Verify that numbers, units, metrics,
sample sizes, rankings, baselines, protocols, causal strength, caveats, failure
cases, citations, equations, tables, figures, labels, and declarations did not
drift. Mark any altered scientific fact, reversed comparison, hidden material
result, or unsupported causal escalation as a failure, regardless of prose
quality.
