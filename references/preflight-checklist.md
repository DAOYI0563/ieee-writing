# IEEE-style technical preflight

## Argument and evidence

- The problem, concrete gap, and contribution are distinguishable in the first
  page or opening section.
- Every contribution maps to a method location and to direct evidence.
- Each headline claim has a Claim-Evidence-Limit entry with its strongest
  defensible wording and material counter-evidence or boundary.
- Baselines are appropriate, comparably configured, and described fairly.
- Metrics, units, data/workloads, splits, repetitions, operating points, and
  relevant variability are sufficient to interpret the central comparison.
- Efficiency or deployability claims include the relevant resource evidence.
- Failure cases, trade-offs, and scope limits that change interpretation remain
  visible in the main text.

## Technical presentation

- Symbols and abbreviations are defined once and used consistently.
- Every figure/table/equation is cited in numerical order and advances a
  specific reader question.
- Captions are interpretable without duplicating the entire narrative.
- Method details are sufficient to reproduce the principal result or a truthful
  release/availability boundary is stated.
- Abstract, conclusion, and title do not exceed the paper's evidence.
- Generic praise, formulaic transitions, nested modifier stacks, and defensive
  disclaimers have been replaced only where a clearer technical statement is
  available; necessary domain terminology and qualification remain intact.
- Internal planning jargon (`contract`, `ledger`, `audit`, `gate`, `firewall`,
  `guardrail`, `scaffold`, `blueprint`, `hash`, `trace`) and vague container
  nouns (`framework`, `toolkit`, `pipeline`) appear only when the manuscript
  defines a real, necessary technical object.

## References and integrity

- Citations support their immediate claims and bibliography numbering follows
  first mention.
- Every cited work is in the reference list, every reference is cited, and
  entries are checked with the current IEEE Reference Guide/template.
- Prior publication, overlap, recycled material, permissions, conflicts,
  funding, data/code availability, ethics, and required AI disclosures have
  been checked with author-provided facts.
- A substantive rewrite has passed a proposition-level source comparison for
  scientific facts, equations, citations, displays, caveats, and disclosures.
- Each AI-assisted reference selection, citation, or bibliography edit has been
  independently checked against an authoritative bibliographic record.

## Venue

- The current target venue template, page/word limits, abstract/keyword rules,
  supplement rules, anonymization policy, required files, and declarations are
  verified from an official source.

## Over-defensiveness self-check

This section is run before the standard preflight above. The aim is to
ensure the prose carries the right amount of qualification in the right
place, not the maximum amount everywhere. The full rules live in
`static/core/anti-template-prose.md`; the actionable templates live in
`static/fragments/prompts/anti-overdefensiveness.md`; the per-output
deliverable checks live in `static/core/output-format.md`.

Tick each item only when the answer is yes. If any item fails, the
manuscript returns for a revision pass before the standard preflight.

- **Fact-boundary test.** Every qualifier remaining in the body would, if
  deleted, change the claim's fact boundary. A qualifier that does not
  change the boundary has been removed or flagged in the edit pass.
- **One qualifier per paragraph.** No body paragraph contains more than one
  qualifying phrase. Stacked hedges such as `may possibly suggest` have
  been collapsed to a single phrase or moved to Limitations.
- **Single location for material limitations.** Each material limitation is
  stated once, in the designated location (`Limitations` heading, the
  `Discussion` section, the `Conclusion`, or the venue-required location).
  Body paragraphs do not re-state the limitation; they cross-reference it
  with a short noun phrase.
- **Edit pass is separate from generation.** The manuscript has been
  produced by a generation pass, and the qualifier removal has been done
  by a separate edit pass. The generation pass did not delete
  author-supplied qualifiers. The edit pass did not add qualifiers, claims,
  or citations, and its change list contains at most 5 entries, each with
  a location, a short removed-text quote, and a fact-boundary reason.
- **No self-discrediting language.** No body sentence uses
  self-discrediting boilerplate such as `the results may not be reliable`,
  `the contribution may have limited practical value`, or `the evaluation
  is too limited to draw conclusions`. Where the manuscript acknowledges a
  limit, it states the tested scope positively and names the untested
  condition precisely.
- **No defensive opener as a sentence.** No body sentence begins with `It
  should be noted`, `It is worth noting`, `Importantly`, `Notably`, `To
  this end`, or a similar announcement that carries no technical relation.
- **No limitation-as-conclusion.** The conclusion does not end with a
  `Future work` sentence that names no condition, no claim, and no next
  validation. If a future direction is named, it identifies a specific
  untested condition and the claim it would change.

When all items tick, the manuscript proceeds to the standard preflight
sections above. The over-defensiveness pass is logged in the deliverable
under `Technical checks`, per `static/core/output-format.md`.
