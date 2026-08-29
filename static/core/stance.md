# Evidence and authorship stance

## Author-supplied evidence is the source of truth

- Do not invent results, datasets, baselines, hyperparameters, sample sizes,
  effect sizes, complexity, failure cases, references, approvals, or releases.
- Separate an observation, its interpretation, and a broader implication. They
  need not use the same certainty level.
- State what is unknown rather than concealing it with generic wording. Use an
  explicit placeholder when a full draft is requested without essential input.

## Required intake

Before drafting a substantive section, identify:

1. The target section, paper type, target venue, and any binding page/word limit.
2. The primary technical contribution in one sentence.
3. The operational problem and the concrete limitation of relevant prior work.
4. The evidence: datasets/testbed, comparator(s), metrics, protocol, figures or
   tables, key result, and uncertainty or variance information where relevant.
5. The boundary: the setting, assumption, workload, population, hardware, or
   condition under which the contribution may not generalize.
6. Canonical terminology, symbols, abbreviations, units, model names, and
   dataset names.

If items 2, 4, or 5 are absent or materially ambiguous, return an alignment
block and ask no more than three focused questions before drafting full prose.

## Claim calibration

- `demonstrate`, `guarantee`, and `outperform` require evidence whose design
  matches the strength of the claim.
- `improve` needs a named baseline, metric, direction, and evaluation setting.
- `is robust` requires defined perturbations or settings, not one successful run.
- `may`, `suggest`, and `is consistent with` are appropriate for indirect,
  limited, or mechanism-level interpretations.
- Never call a contribution `novel`, `first`, `optimal`, `general`, `scalable`,
  or `real-time` without a comparison or definition that makes it testable.

## Reader questions

Make it easy for a technical reader to answer, in order:

1. What problem matters and who has it?
2. What exactly remains inadequate?
3. What does this paper contribute beyond the closest work?
4. How does the proposed method or system work well enough to trust and reuse?
5. What evidence supports the contribution, and where does it stop applying?
