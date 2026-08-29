# IEEE communications corpus notes

This local corpus was assembled through the user's authenticated IEEE Xplore
access on 2026-08-30. It is a small structural sample, not a statistical claim
about all IEEE communications writing. It supports the `communications` venue
route and must not override a named venue's current instructions.

## Included full-text articles

1. Demirhan, U. and Alkhateeb, A., "Cell-Free ISAC MIMO Systems: Joint Sensing
   and Communication Beamforming," *IEEE Transactions on Communications*, vol.
   73, no. 6, pp. 4454-4468, 2025. DOI: `10.1109/TCOMM.2024.3490740`.
   Local source: `corpus/communications/markdown/tcomm_cell_free_isac_mimo_10742291.md`.

2. Ranasinghe, K. R. R. et al., "Joint Channel, Data, and Radar Parameter
   Estimation for AFDM Systems in Doubly-Dispersive Channels," *IEEE
   Transactions on Wireless Communications*, vol. 24, no. 2, pp. 1602-1619,
   2025. DOI: `10.1109/TWC.2024.3510935`.
   Local source: `corpus/communications/markdown/twc_afdm_joint_estimation_10794592.md`.

3. Mao, W. et al., "UAV-Assisted Communications in SAGIN-ISAC: Mobile User
   Tracking and Robust Beamforming," *IEEE Journal on Selected Areas in
   Communications*, vol. 43, no. 1, pp. 186-200, 2025. DOI:
   `10.1109/JSAC.2024.3460065`.
   Local source: `corpus/communications/markdown/jsac_uav_sagin_isac_10680056.md`.

4. Zhang, Q. et al., "An Efficient Sum-Rate Maximization Algorithm for Fluid
   Antenna-Assisted ISAC System," *IEEE Communications Letters*, vol. 29, no.
   1, pp. 200-204, 2025. DOI: `10.1109/LCOMM.2024.3510334`.
   Local source: `corpus/communications/markdown/lcomm_fluid_antenna_isac_10772590.md`.

## Observed conventions

### Long articles

Transactions and JSAC articles use an abstract that states scenario, model or
optimization obstacle, named solution path, and a direct result. The
Introduction narrows from a communications need to model-specific prior-work
classes and a concrete gap, then gives a parallel contribution list. TCOMM
groups work by cell-free MIMO/JSC design class before contributions; TWC embeds
waveform comparisons and its gap in a continuous introduction; JSAC makes
Background, Related Works, and Contributions explicit.

Their central body follows system model, formal objective/constraints,
reformulation or algorithm, exact/approximate solution status, complexity, and
numerical evaluation. Notation blocks and organization paragraphs are used when
the article is equation-heavy.

### Communications Letters

The letter retains the same evidence chain but compresses it: short background
and closest-work discussion, one system model, one central formulation,
decomposed algorithm, complexity, focused simulations, and a short conclusion.
It omits a separate related-work section and broad notation machinery when those
would displace the primary derivation or evidence.

### Simulations

The articles introduce geometry/topology, channel model, waveform/antenna
dimensions, noise/power, constraints, and baseline settings before results.
Their prose explains a figure's varied condition, observed trend/crossover,
technical cause, and limiting regime rather than reproducing the plot.

### Diction

The corpus uses direct technical verbs: `consider`, `formulate`, `derive`,
`reformulate`, `solve`, `prove`, `evaluate`, and `show`. It deliberately repeats
defined abbreviations, metrics, problem labels, and baseline names. This is
functional precision, not template-like repetition. `robust`, `framework`, and
`significant` occur legitimately when tied to uncertainty modeling, a defined
method, or a displayed engineering comparison; they should be checked for
evidence, not automatically deleted.

## Conversion caveat

The Markdown files were produced from browser-rendered IEEE Xplore pages and
PDFs using OCR. They retain duplicated navigation text, `javascript:void()`,
image placeholders, broken display equations, duplicated lines, malformed
tables, and web-page metadata. Use them to study section order, intact prose,
contribution patterns, captions, and result commentary. Verify equations,
algorithm steps, and exact numerical examples against the PDFs before reusing
them as templates.
