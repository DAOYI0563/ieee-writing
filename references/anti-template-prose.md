# Anti-template prose audit worksheet

Use this compact worksheet for a high-stakes IEEE manuscript polish. Review
each proposed edit against the source before applying it.

| Location | Original function | Rewrite function | Evidence retained | Boundary retained | Status |
| --- | --- | --- | --- | --- | --- |
| Section/paragraph | claim, setup, comparison, implication, limitation | same function only | figure/table/result/citation | condition or counter-result | pass / revise / reject |

## Review order

1. **Scientific invariants first:** numbers, units, directions, metrics,
   rankings, datasets, baselines, protocols, uncertainty, negative results,
   causal strength, citations, equations, tables, figures, labels, and
   disclosures must remain intact.
2. **Contribution salience:** make the specific difference from closest work
   easy to find, but do not add priority, SOTA, robustness, or strongest-baseline
   claims without proof.
3. **Evidence framing:** move existing decisive evidence close to its claim.
   Identify the comparator, metric, condition, and material counter-result.
4. **Prose repair:** remove filler, stacked hedges, nested modifiers, empty
   praise, and duplicate statements. Preserve necessary qualification.
5. **Scope:** state the widest supported scope positively; make untested
   conditions explicit without apology or universalizing language.

## Causal and quantitative checks

- A correlation, benchmark difference, or before/after observation is not a
  causal mechanism unless the design supports that conclusion.
- Use `percentage points` for an arithmetic difference between percentages;
  use `%` only for a relative percentage change, with a clear denominator.
- Do not describe a selected comparator as the strongest available baseline
  unless a documented search or venue standard supports that statement.
- Do not convert a qualitative visual impression into a quantified result, or a
  prettier presentation into additional evidence.

## Release status

- **PASS:** prose improves while all evaluated scientific invariants hold.
- **CONDITIONAL PASS:** the rewrite is sound but an external item, such as a
  missing build environment or unverified venue rule, remains for the author.
- **FAIL:** any scientific fact changes, comparison direction reverses, material
  limitation disappears, causal language escalates without support, or a
  citation/equation/table/figure reference is corrupted.

Use a second independent read for full-manuscript rewrites when practical. Do
not keep recursively rewriting merely to optimize a stylistic score.
