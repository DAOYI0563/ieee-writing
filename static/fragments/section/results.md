# Section: results, experiments, or evaluation

## Default progression

`evaluation objective and setup -> primary comparison -> mechanism/ablation -> robustness or scope -> resource trade-off -> failure boundary`

For communications simulations, instantiate this as:

`scenario and fairness controls -> primary baseline comparison ->
sensitivity/trade-off -> regime boundary -> operational interpretation`

Start each subsection with the question it answers and a bounded result claim.
Then name the data/workload, comparator, metric, condition, and display that
supports it. Report quantitative results with sufficient context to interpret
the comparison.

## Required discipline

- Establish fair comparators and protocol before reporting superiority.
- Make the main baseline and central metric easy to find.
- Use ablations to test a proposed component role, not to enumerate variants.
- Report compute, memory, latency, energy, or parameter cost when relevant to
  claimed efficiency or deployment value.
- Retain material failures, regime changes, and trade-offs in the main text.
- Do not repeat all numeric content from a table in prose; explain the decision
  or pattern that matters.
- Replace `performs well`, `substantially improves`, or `is robust` with the
  actual result and its tested condition. Keep those terms only if the metric,
  comparator, and robustness definition are visible nearby.
- Before the first result, make the topology/geometry, channel model, antenna or
  waveform dimensions, noise/power settings, averaging or randomization,
  constraints, and comparator settings inspectable. Use a parameter table when
  it is clearer than repeating setup prose.
- Explain each display as `varied parameter and scenario -> observed direction
  or crossover -> technical reason -> condition that limits the inference`.

Separate observation from broad interpretation. Extended explanation of why a
result matters belongs in Discussion or Conclusion unless it is needed to
understand the experiment itself.
