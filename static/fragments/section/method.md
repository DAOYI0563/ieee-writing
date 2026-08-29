# Section: method or proposed approach

## Default structure

`problem definition -> notation and assumptions -> design overview -> module or algorithm details -> analysis -> implementation and reproducibility details`

Begin with the minimum formulation needed to evaluate the approach: inputs,
outputs, objective or operational target, constraints, and symbols. Define a
symbol once before using it in equations, figures, or algorithms.

For each module, state:

1. Why the module is needed relative to the identified limitation.
2. What it does precisely enough for a peer to implement or analyze.
3. Which ablation, analysis, or evaluation result tests its intended role.

Report implementation information that changes reproducibility or performance:
data processing, initialization/training, parameter choices, hardware/software,
runtime conditions, and release status. Do not use vague phrases such as
`standard settings`, `routine preprocessing`, or `validated experimentally`
without the actual information.

Keep the prose operational. Name what each step computes, receives, constrains,
or returns. Do not hide an ordinary pipeline behind abstract nouns such as
`holistic framework`, `synergistic mechanism`, or `novel paradigm`; use such
terms only when they have a formal definition in the paper.

## Communications derivation pattern

For analytical, signal-processing, or optimization papers, organize the core as:

`topology/actors -> index sets and dimensions -> system assumptions ->
signal/channel model -> objective and constraints -> source of nonconvexity or
uncertainty -> tractable transformation -> algorithm/recovery -> solution status
and complexity`

Introduce a simplifying assumption immediately before it is used and say why it
does not change the claimed scope. State whether the resulting solution is exact,
a convex reformulation, an SDR upper bound with recovery, an SCA stationary
solution, or a heuristic. Present equations before pseudocode; pseudocode names
the inputs, initialization, update order, stopping rule, and output. Place
complexity after the relevant algorithm and identify its dominant operation,
per-iteration cost, and any fair baseline comparison.
