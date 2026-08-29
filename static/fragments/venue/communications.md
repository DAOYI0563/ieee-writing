# Venue: IEEE communications

Use this route for IEEE Communications Society journals and letters, including
IEEE Transactions on Communications, IEEE Transactions on Wireless
Communications, IEEE Journal on Selected Areas in Communications, IEEE
Transactions on Mobile Computing, and IEEE Wireless Communications Letters.
For a named venue, its current author information and template still control.

## Default narrative shape

Communications papers tend to make the physical or network constraint visible
early, formulate a tractable problem, state the contribution precisely, and
then separate derivation from validation:

`abstract -> motivation/background -> technical literature and gap -> contributions -> system model -> formulation and derivation -> solution status/complexity -> numerical evidence -> conclusion`

This is a default long-article order, not a mandatory heading template. A TWC
paper may integrate related work into a continuous Introduction; a JSAC paper
may use explicit Background, Related Works, and Contributions subsections. A
hardware, measurement, or testbed paper may lead with the setup and use an
end-to-end experiment. A theoretical paper may replace a broad simulation
section with propositions, proofs, and numerical verification. In every case,
the reader must be able to locate assumptions, baseline or analytical reference,
solution status, and the boundary of the conclusion.

## Introduction and contribution pattern

Use the sequence:

`communications need -> model-specific bottleneck -> prior-work classes -> unresolved technical condition -> contribution list -> article map/notation when needed`

- Organize prior work by waveform, channel/model assumption, network
  architecture, objective, or solution method. Do not recite citations in time
  order.
- For each relevant class, name what it assumes or optimizes and the limitation
  that matters for this paper's task. Connect the limitation to a contribution.
- For a full article, use short, parallel numbered contribution items. Each item
  names the system/model or method, the transformation/algorithm/theory, and its
  validation or proof status. Do not call routine implementation a contribution.
- A concise organization paragraph and notation block are conventional in long,
  equation-heavy articles. Omit them from a Letter unless they save more space
  than local definitions.

## System, formulation, and solution pattern

Use this technical progression:

`topology and actors -> index sets/dimensions -> hardware, CSI, synchronization,
propagation, mobility, and information assumptions -> signal/channel equations
-> metric/objective -> constraints -> source of intractability -> reformulation
or algorithm -> guarantee/approximation status`

- State an assumption immediately before a conclusion depends on it. Explain
  scope reductions, such as a single-user model, rather than burying them.
- For optimization, identify objective, variables, constraints, information
  availability, and solution status. `Optimal` needs an exact result under the
  stated assumptions. Label SDR, SCA, relaxation, recovery, heuristic, and
  stationary-point claims accurately.
- Present equations before pseudocode. Pseudocode should expose inputs,
  initialization, update order, stopping rule, recovery step, and output.
- Use Proposition, Lemma, Theorem, or Remark only for a defined statement with
  explicit assumptions. State whether the result proves optimality, rank
  recovery, a bound, monotonicity, feasibility, or convergence.
- Put complexity after the algorithm. Identify the dominant operation and report
  per-iteration and total cost when they differ; compare a baseline only under
  comparable dimensions and implementation assumptions.

## Communications-specific writing controls

- Define channel, traffic, topology, mobility, antenna, CSI, synchronization,
  power, bandwidth, latency, reliability, or security assumptions before claims
  depend on them. Do not let a system-model paragraph hide the constraint that
  determines the result.
- Distinguish an analytical guarantee from a numerical observation. State the
  theorem assumptions and proof scope; label simulations as simulations.
- For optimization, identify the objective, decision variables, constraints,
  information availability, and solution status. `Optimal` requires an exact
  result under stated assumptions; `near-optimal` needs a defined reference or
  bound.
- For learning-enabled communication, report train/test separation, channel or
  traffic distribution, oracle or conventional baselines, computational cost,
  and behavior under mismatch if generalization is claimed.
- For networked systems, define the traffic model, topology, control interval,
  offered load, delay/reliability measure, and centralized/distributed
  information assumptions. A throughput result without these conditions is not
  interpretable.
- Use figures to reveal a behavior, trade-off, convergence pattern, or boundary.
  Use tables for exact comparisons. Captions identify the metric, scenario, and
  key condition; the prose explains the inference rather than restating every
  entry.
- State gains with their unit and reference: dB, bit/s/Hz, bit/J, packets/s,
  milliseconds, outage probability, packet error rate, or percentage points.
  Do not call a change `significant` unless an analysis supports that meaning.

## Numerical-evidence pattern

Use the following order for simulations and numerical experiments:

`scenario and fairness controls -> main comparison -> sensitivity/trade-off ->
regime boundary -> operational interpretation`

- Before the first result, define topology/geometry, channel model, antenna or
  waveform dimensions, noise and power, randomized trials or averaging,
  constraints, and baseline settings. A parameter table is useful when the setup
  cannot be stated compactly in prose.
- Introduce each figure with the varied parameter, metric, scenario, and fair
  comparator. Then state the observed direction or crossover, explain the
  technical cause, and name a condition under which that interpretation changes.
- Tables carry exact values; figures show trends, convergence, trade-offs, and
  boundary behavior. Do not re-list every plotted value in the prose.
- Keep a result such as a power-overhead/accuracy trade-off or overload regime in
  the main narrative when it qualifies the claimed benefit.

## Style inferred from the communications corpus

Keep the diction direct and technical. In particular, avoid imported
management-language labels such as `audit`, `ledger`, `contract`, or `firewall`
unless they name a defined object. Prefer `we formulate`, `we derive`, `we show`,
`we evaluate`, `Fig. X shows`, and `the result holds under ...` when accurate.
Avoid promotional abstractions such as `paradigm`, `landscape`, `holistic`, or
`transformative`; name the protocol, channel model, algorithm, or measured
effect instead. Do not mechanically remove communications conventions such as
`we consider`, `we formulate`, `we derive`, `as shown in Fig. X`, `it is
observed that`, or a scoped simplifying assumption. They are useful when they
state the model, derivation dependency, figure inference, or fairness control.
