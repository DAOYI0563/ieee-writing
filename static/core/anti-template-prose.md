# Anti-template academic prose

The aim is not to make prose sound informally human or to remove technical
precision. The aim is to make every sentence sound necessary to this paper:
specific in subject, evidence, scope, and consequence. Apply this pass after
the contribution, evidence plan, terminology, and section architecture are
stable. It must never rewrite scientific substance.

## Diagnose the symptom, then repair it

| Symptom | Repair |
| --- | --- |
| Generic transition that supplies no relation | Delete it or name the actual contrast, cause, condition, or consequence. |
| Praise adjective in place of evidence | State the metric, comparator, setting, or remove the adjective. |
| Long nested modifier before the main verb | Put the actor and action early; split only where the split preserves the technical relation. |
| Abstract noun stack | Replace with the method, data, operation, result, or constraint it denotes. |
| Repeated contribution claim | Keep the occurrence with a distinct role: introduce, demonstrate, interpret, or delimit. |
| Defensive disclaimer | State the real evaluated boundary and, where useful, the concrete next test. |
| Hedging stacked on a result | Retain only the uncertainty required by the design; do not weaken a directly measured finding. |

## Direct technical syntax

- Prefer an identifiable subject and verb: `The controller reduced settling time
  by ...` is clearer than `A reduction in settling time was observed ...` when
  the design and result are known.
- Put the central relation near the beginning of a sentence. Move secondary
  setup, exception, and implementation detail after it or into a new sentence.
- Vary sentence length according to the technical content. A short result
  statement, a longer qualified comparison, and a concise implication can form
  a natural paragraph. Do not mechanically target a word count.
- Use nominalizations only when they name a stable technical object or make a
  mathematical relation clearer. Otherwise recover the action verb.
- Retain domain terminology. Do not replace a defined term with a vague synonym
  merely to create stylistic variation.

## Remove model-like filler by function, not a blind blacklist

Phrases such as `it is worth noting that`, `importantly`, `notably`, `to this
end`, `this motivates`, `thus`, `moreover`, `a novel paradigm`, `holistic`, or
`robust` often signal generated prose when they do not add a technical relation.
So can internal process jargon, including `contract`, `ledger`, `audit`, `gate`,
`firewall`, `guardrail`, `scaffold`, `blueprint`, `toolkit`, and `pipeline`,
plus `hash` and `trace`, when no paper-specific object is defined. Inspect them
rather than banning them mechanically:

- Delete a transition that only announces importance.
- Replace an empty adjective with an operational definition or evidence.
- Keep a term when it is standard and qualified, for example `robust to 10%
  packet loss under the tested workload`.
- Replace process jargon with its technical referent: use `claim-evidence
  table`, `verification procedure`, `selection criterion`, or the named
  algorithm instead of an undocumented management metaphor. Use `hash` only
  for a checksum, hash function, hash table, or similarly defined object.
- Never replace a precise technical transition solely to avoid a word that may
  legitimately occur in scholarly writing.

## Evidence-forward confidence

State directly what the manuscript establishes within its tested scope. Avoid
both promotional framing and self-discrediting language.

- Weak: `The proposed approach achieves promising and substantial gains.`
- Better when supported: `On the evaluated workloads, the approach reduced
  median latency relative to the named baseline (Table 3).`
- Weak: `Because evaluation was limited, the method may have little practical
  value.`
- Better: `The evaluation covers indoor workloads; performance under outdoor
  interference remains to be tested.`

Do not remove a limitation, failure result, mixed subgroup outcome, or missing
comparison to make the paper sound confident. Confidence comes from locating
the strongest evidence beside a claim and naming its supported scope precisely.

## Preserve functional communications rhetoric

IEEE communications papers use several compact moves that may look repetitive
outside their technical context but carry real work. Keep `we consider`, `we
formulate`, `we derive`, `for this purpose`, `as shown in Fig. X`, `it is
observed that`, and `for the sake of comparison` when the sentence introduces a
model assumption, derivation dependency, displayed result, or fairness control.
Remove them only when the surrounding sentence supplies no information.

Likewise, retain a defined abbreviation, problem label, baseline name, or metric
at each necessary occurrence. In technical prose, stable reference is more
valuable than forced synonym variation. `Framework` is legitimate when it names
a defined inference, optimization, or system formulation; `robust` is legitimate
when tied to a formal uncertainty, mismatch, outage, or correlation condition.
`Significant gain` can describe a displayed, material engineering difference,
but must not imply statistical significance unless the reported analysis supports
that inference.

## Section-specific controls

- **Abstract:** one problem, contribution, primary evidence, and implication;
  no generic importance opener or result inventory.
- **Introduction:** turn a broad field statement into a concrete task and a
  specific limitation quickly. Contribution bullets must map to later evidence.
- **Method:** describe a sequence of technical decisions and their purpose, not
  a list of attractive component names or a branded `framework`/`toolkit` that
  lacks defined interfaces and operations.
- **Evaluation:** open with the tested question and result; name the comparator,
  metric, and condition rather than saying the method `performs well`.
- **Discussion/Conclusion:** synthesize only what was established; formulate
  limitations as operational boundaries, not apologies or buried caveats.

## Preservation invariant

During style edits, preserve values, units, direction of comparisons, rankings,
sample counts, dataset/workload names, baselines, protocols, qualifiers,
citations, formulas, table/figure content, failure cases, and disclosures. If a
clearer sentence would alter one of these, stop and flag the conflict instead of
choosing a stylistic rewrite.
