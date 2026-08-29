# Technical evidence discipline

## Build an evaluable contribution

An IEEE-style engineering claim should be testable against the condition it
changes. For each central claim, specify:

- **object**: algorithm, architecture, controller, device, protocol, or system;
- **setting**: dataset, workload, scenario, simulation, deployment, or testbed;
- **comparison**: baseline, prior method, ablation, analytical bound, or target;
- **measure**: metric, resource cost, error, latency, reliability, or outcome;
- **protocol**: split, repetitions/seeds, operating point, hardware, or other
  conditions that affect interpretation;
- **scope**: what remains untested, fails, or trades off.

## Evaluation ladder

Use only the rungs justified by the paper, but do not substitute a lower rung
for a needed one:

1. Task and evaluation setup establish what is measured.
2. Primary comparison tests the core contribution against credible baselines.
3. Ablation, component study, or analytical argument tests the proposed cause.
4. Sensitivity, stress, or cross-setting evaluation tests the claimed scope.
5. Resource and implementation analysis tests feasibility when efficiency,
   deployment, real-time behavior, or scale is claimed.
6. Failure cases and limitations define the boundary of use.

## Main text, appendices, and supplemental material

- **Main text:** core claim, decisive comparison, essential setup, key resource
  trade-off, and any limitation that changes the practical interpretation.
- **Figures/tables and captions:** results in a readable form plus the exact
  definitions needed to interpret the display.
- **Methods/implementation:** enough detail to reproduce the central result.
- **Appendix/supplement:** exhaustive hyperparameter sweeps, secondary metrics,
  extended proofs, detailed derivations, extra examples, and non-central
  diagnostics, subject to the venue's allowed format.

Do not hide a failure mode, distribution shift, adverse subgroup result, or
resource cost if it materially weakens a central claim.

## Figure and table tests

Each display must answer a question that the prose needs. Before retaining it,
record: `reader question | claim it supports | authoritative numeric location |
caption definitions | action`. Delete, combine, or move a display that merely
repeats another one. Tables suit exact comparisons; figures suit trends,
relationships, architectures, and qualitative evidence.

## Statistics and variability

Report what the design needs to make the claim interpretable: number of runs,
folds, samples, units, intervals or variability, test/estimator where used, and
the relevant operating point. Do not select only favorable seeds, metrics, or
subsets. Do not imply statistical significance from a small numerical
difference without an appropriate design and analysis.

## Causal-language gate

Match the verb to the design. Comparative experiments may establish a measured
difference under the tested protocol; observational associations do not, by
themselves, establish a mechanism or causal effect. Before using `causes`,
`drives`, `determines`, `enables`, `guarantees`, `consistent`,
`state-of-the-art`, or `strongest baseline`, identify the experiment, theorem,
or documented search that licenses it. `Robust` is appropriate when the paper
defines the uncertainty, mismatch, outage, perturbation, or correlation class
being tested. Otherwise use the strongest narrower statement the evidence
supports.

Do not turn relative percentages into percentage points, or the reverse. Name
the denominator and comparison axis whenever an improvement figure could be
misread.

## Compression test

For every evaluation paragraph ask: if removed, would a reader lose a necessary
step in accepting the primary contribution or understanding its boundary?

- If yes, retain it in the main text.
- If no but it is needed for full verification, place it in the appropriate
  method, appendix, repository, or supplement location.
- If no and it duplicates another claim, compress or remove it.
