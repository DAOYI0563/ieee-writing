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


## Over-defensiveness controls

The preceding rules explain what to remove and what to keep. This section
turns the removal principle into an executable discipline. It targets a
recurrent failure pattern in AI-assisted technical writing: the model adds
hedges, exceptions, and disclaimers without new information, and so averages
its caution across the entire manuscript, the introduction, every evaluation
paragraph, and the conclusion.

The aim is not to strip necessary qualification. The aim is to keep the right
qualification, in the right place, at the right frequency.

### Fact-boundary test for every qualifier

For each remaining hedge, disclaimer, or qualifier, ask:

> If I delete this qualifier, does the claim's fact boundary change?

- If the boundary changes, keep the qualifier. It is doing real work.
- If the boundary does not change, the qualifier is a repeated insurance
  layer. Delete it.
- If the boundary is uncertain, state the exact condition that would change
  it. A vague `may`, `might`, or `potentially` without a stated condition is
  not a fact boundary; it is a hedge.

Apply this test at three levels: full manuscript, every section, every
paragraph. The test is independent of the word count and sentence length.

### Claim-tier policy

Assign every central claim to one of three tiers and apply the matching rule.

| Tier | Definition | Rule |
| --- | --- | --- |
| Direct evidence | The claim is supported by a named dataset, comparison, metric, and protocol that the paper displays. | Use a direct statement. No `may`, `might`, `suggests`, or `appears to` unless the verb is required by the displayed evidence. |
| Mechanism interpretation | The claim explains why a measured difference occurs through a proposed design, model, or derivation. | Permit at most one qualifier per paragraph, attached to the mechanism, not to the measured result. |
| Extrapolation | The claim extends the result beyond the tested setting: another domain, scale, population, hardware, or workload. | Move the qualifier and the named condition to a single `Limitations` paragraph or section. Do not repeat it inline. |

If a claim does not fit any tier, the manuscript needs more evidence before the
claim can be written. Mark `[Evidence needed: ...]` and stop.

### One-qualifier-per-paragraph rule

Within any evaluation paragraph, at most one qualifying phrase may remain. Two
qualifiers that name the same condition are one qualifier expressed twice. They
must collapse to a single, more precise phrase, or one of them must move to
`Limitations`. This rule applies in the body, not in the `Limitations` section
itself, which is allowed to enumerate.

The rule prohibits stacks such as `may possibly suggest that under certain
conditions it could potentially improve ...`. Such stacks signal that the
author is hiding a missing boundary rather than naming it.

### Limitations in one place

State each material limitation once, in a designated location: a `Limitations`
paragraph, the `Discussion` section, the conclusion, or the venue-required
`Limitations` heading. Cross-references from the body to that location use a
short noun phrase such as `see Limitations` or `as discussed in Limitations`.
The body does not re-state the limitation.

This rule is structural. It is not enough to delete redundant hedges; the
remaining material limitations must be consolidated, not scattered.

### Edit-only pass

When a draft is complete, run a separate edit pass with these constraints:

- Only delete. Do not add arguments, claims, citations, or examples.
- Do not re-justify. Do not rephrase a remaining sentence unless the rephrase
  is required to remove a stacked qualifier or hedge.
- Do not soften. Do not strengthen. Preserve the original statement strength
  exactly as the author already approved it.
- Return a change list with at most 5 entries. Each entry states: location,
  removed text (short quote), and reason (which fact-boundary test it failed).

The edit pass is the only place where the model is allowed to remove
qualifiers that the generation pass produced. The generation pass is not
allowed to remove qualifiers the author supplied.

### Working examples

Stacked hedges, before and after.

- Before: `The results may potentially suggest that, under certain
  conditions, the proposed method could possibly improve robustness to a
  limited extent.`
- After: `On the test set, the method improved robustness (Table 2). General
  conditions under which the improvement holds are in Limitations.`

Defensive disclaimer replacing an argument, before and after.

- Before: `It should be noted that the evaluation is limited, and therefore
  the contribution may have limited practical significance, though further
  work is needed to confirm this.`
- After: `Evaluation covers indoor workloads. Outdoor interference is left
  to future work (see Limitations).`

Both rewrites preserve the fact boundary of the original. The first removes
four stacked hedges and one sentence that named no condition. The second
turns a self-discrediting disclaimer into a positive description of the
tested scope and a precise open condition.

### Self-check checklist for an over-defensiveness pass

1. Every remaining qualifier in the body survives the fact-boundary test.
2. Every paragraph in the body contains at most one qualifier.
3. Every material limitation is stated once, in the designated location, and
   is cross-referenced, not re-stated, from the body.
4. The generation pass did not delete author-supplied qualifiers. The edit
   pass did not add qualifiers, claims, or citations.
5. The change list returned by the edit pass is no more than 5 entries, each
   with a location, a short removed-text quote, and a fact-boundary reason.

If any item fails, the manuscript fails the pass and is returned for revision
before the standard anti-template and preflight checks.
