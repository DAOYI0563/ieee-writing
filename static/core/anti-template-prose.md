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


## Defensive-writing taxonomy (D1–D14)

The earlier "Over-defensiveness controls" section sets a discipline: do the
fact-boundary test, keep at most one qualifier per paragraph, place material
limitations in a single location, and run an edit-only pass. This section
adds a detection layer. It names the recurring patterns that produce
defensive prose in academic writing, the trigger signals that mark each
pattern, and the action to take when the pattern is found.

The taxonomy is detection, not judgment. A pattern is removed only when it
is not a necessary scientific caveat. A pattern that names a real evidence
boundary stays, regardless of which D-class it falls into. The
`static/core/ai-writing-risks.md` 24-item table and this D-table are
orthogonal: the 24-item table targets empty, ornamental, or AI-flavored
prose, while this table targets prose that anticipates, defends against, or
apologizes to a reviewer. Some sentences fail both tables. Fix them once.

### Necessity test (five questions)

For every sentence that matches a D-pattern, ask in order:

1. **Validity.** Would removing the sentence make the interpretation
   materially misleading for a careful technical reader? If yes, keep it.
2. **Evidence.** Does the sentence report a supported condition,
   uncertainty, or limitation, with the condition named? If yes, keep it.
3. **Reviewer simulation.** Is the sentence's main purpose to answer an
   imagined criticism, pre-empt a reviewer objection, or perform caution?
   If yes, remove it or replace it with a positive scope statement.
4. **Positive reformulation.** Can the sentence be re-stated as what was
   evaluated, observed, or out of scope, in technical terms? If yes,
   rewrite.
5. **Duplication.** Has the same caveat already appeared elsewhere? If yes,
   consolidate to a single statement and remove the rest.

Classify each case as `NECESSARY_CAVEAT`, `DEFENSIVE`, `MIXED`, or `CLEAN`.
The classification drives the action below.

### Severity

- **Critical.** Apologetic, rebuttal-like, legalistic, or argumentative
  prose. Strongly damages reviewer perception. Must be removed or
  rewritten before submission.
- **Major.** Repeated caveat, result excuse, omitted-experiment defense,
  promotional adjective, or AI-style summary that adds no new
  information. Must be removed or rewritten in the edit pass.
- **Minor.** Local stylistic defensiveness, single-instance weak hedge, or
  one redundant qualifier. Corrected in the same edit pass.

Severity is a perception tag, not a quality score. The taxonomy never
produces a single paper-level number, on purpose: a score invites an
AI-detector reading that this skill refuses to make. The
`static/core/ai-writing-risks.md` principle that no single word or
sentence proves generation applies here as well.

### Pattern catalogue

The D-numbering is stable across this skill. New patterns must be added at
the end without re-numbering the existing entries, so external references
do not break.

#### D1. Reviewer-facing prebuttal

Triggers: `We emphasize that ...`, `It should be noted that ...`,
`Importantly, we do not claim ...`, `To avoid misunderstanding ...`,
`One might argue that ...`, `A potential concern is ...`.

Action: state the technical fact directly. If the fact is not yet stated,
state it; if it is already stated, delete the prebuttal.

#### D2. Repeated non-claim disclaimers

Triggers: `We do not claim that ...`, `This should not be interpreted as
...`, `This does not establish ...`, `We make no claim regarding ...`,
`This is not meant to suggest ...`.

Action: state the supported claim positively, scope it once in a single
phrase, and delete the disclaimer. If the claim is not actually supported,
the claim is the problem, not the disclaimer; the editor returns the
manuscript for evidence rather than rewriting the disclaimer.

#### D3. Caveat stacking

Triggers: more than one of `although`, `while`, `despite`, `within`,
`only`, `may`, `might`, `potentially`, `to some extent`, `in some cases`,
`under certain conditions` around a single claim.

Action: keep the strongest supported wording, attach at most one qualifier
to the mechanism interpretation, and move any remaining material
limitation to the `Limitations` section. The fact-boundary test and the
one-qualifier-per-paragraph rule in the earlier section apply directly.

#### D4. Excusing imperfect results

Triggers: `The lower score is likely due to ...`, `This degradation is
expected because ...`, `The result remains encouraging despite ...`,
`Given the difficulty of the setting ...`, `Although the gain is small
...`, `It is worth pointing out that ...`.

Action: report the result first, with the metric, comparator, and
condition. Explain only when a diagnostic or a prior result supports the
explanation. When the result does not change the central contribution,
delete the explanation.

#### D5. Justifying omitted experiments

Triggers: `We did not include X because ...`, `X is unnecessary because
...`, `Such a comparison would be unfair ...`, `We leave this out since
...`, `Comparing against X is out of scope because ...`.

Action: if the omission is material, state it once in `Limitations` with
the condition that would change the claim. If the omission is not
material, describe the protocol rather than arguing with an imagined
reviewer. Do not preempt a comparison the manuscript does not need.

#### D6. Fairness self-defense

Triggers: `For a fair comparison ...`, `To ensure fairness ...`, `This
provides a fair setting ...`, `We believe this is sufficient ...`,
`This is the most reasonable comparison ...`.

Action: describe the controlled variable directly. Replace `For a fair
comparison, all methods use the same encoder` with `All methods use the
same encoder`. The reader does not need to be told the comparison is
fair; the controlled variable is the evidence of fairness.

#### D7. Preliminary or limited-scope repetition

Triggers: repeated use of `preliminary`, `initial`, `suggestive`,
`exploratory`, `proof-of-concept`, `within-scope`, `indicative`,
`small-scale`, `early-stage`. A single use tied to a named condition is a
necessary caveat. Two or more uses in the same section is repetition.

Action: keep the first use if it is tied to a named condition; replace the
rest with the actual scope statement, for example `evaluated on three
shifts` or `tested at the indoor 2.4 GHz setting`.

#### D8. Legalistic disclaimer prose

Triggers: long lists of things the paper should not be interpreted as
claiming, often in a single sentence or paragraph.

Action: convert each item into a short positive scope statement. If a
disclaimer would still be required after conversion, the manuscript
likely overclaims and the editor returns it for evidence rather than
rewriting the disclaimer.

#### D9. Irrelevant defensive disclosure

Triggers: a paragraph that reports an exploratory failure, a procedural
detour, or a debugging episode that does not change validity,
reproducibility, or interpretation.

Action: keep only details that matter scientifically. Move the rest to
supplement, to a repository log, or remove it. The narrative rule
`no work-report chronology` in the earlier workflow applies.

#### D10. Promotional compensation

Triggers: `strong`, `favorable`, `compelling`, `practical`, `reliable`,
`safe`, `auditable`, `comprehensive`, `robust`, `promising`,
`encouraging`, `convincing`, `competitive` when used as adjectives in
place of a measurement, protocol fact, or named property.

Action: replace the adjective with a measurement (`improves accuracy by
2.6 points`), a protocol fact (`uses a single forward pass per query`),
or a named property (`invariant to permutation of the input`). Keep the
adjective only when it is the standard technical term for a defined
property, for example `robust to 10% packet loss` with the loss model
named nearby.

#### D11. AI-style automatic summary sentences

Triggers: `Together, these results demonstrate ...`, `Taken together,
these findings ...`, `This provides a concrete foundation for ...`,
`These results further validate ...`, `In summary, we have shown ...`,
`Overall, the proposed method ...` when the sentence only repeats
preceding measurements.

Action: delete if redundant, or replace with the single specific
inference justified by the displayed data. A summary sentence that names
a non-trivial cross-result inference is allowed.

#### D12. Evidence-boundary over-signaling

Triggers: `The evidence supports X within the evaluated scope, but does
not establish Y.`, `While we demonstrate X, we acknowledge that ...`,
`This finding is consistent with X, but should not be read as Y.`

Action: state the supported claim directly, for example `Under the
evaluated setting, X.` Mention an untested generalization once in
`Limitations` only if it materially changes the interpretation. Do not
add an inline disclaimer that the body has already covered by stating
the scope.

#### D13. Absolute defensive claims

Triggers: `Any adaptive method would fail ...`, `This guarantees ...`,
`It is impossible ...`, `There is no need ...`, `No method can ...`,
`Without our method, X always fails ...`.

Action: state the exact empirical or theoretical condition that supports
the absolute. When the design does not support an absolute, replace with
the strongest narrower statement the evidence licenses. `stance.md`
claim calibration is the reference: `demonstrate`, `guarantee`, and
`outperform` each require an evidence path that matches the strength of
the verb.

#### D14. Contribution-by-relabeling language

Triggers: introducing a new term for a standard operation, repeatedly
defending novelty, `our method is not simply X applied to Y`, `unlike
naive X, our method ...` without a technical delta.

Action: describe the technical delta directly. If the delta is not
present, the manuscript has a contribution problem, not a wording
problem, and the editor returns the manuscript for evidence rather than
rewriting the relabeling.

### Pattern-to-necessary-caveat map

Some patterns occasionally encode a real boundary. The following table
records when a pattern is a `NECESSARY_CAVEAT` and when it is
`DEFENSIVE`. Use this map together with the five-question test.

| Pattern | Necessary caveat when | Defensive when |
| --- | --- | --- |
| D1 | The prebuttal introduces a non-standard term whose ambiguity could mislead a careful reader, and the prebuttal names the term. | The prebuttal announces importance or hedges without naming a term. |
| D2 | The claim was over-stated in an earlier draft and the disclaimer is the only place that corrects it. | The disclaimer appears next to a normally-scoped claim. |
| D3 | The two qualifiers name different conditions and the design requires both. | The qualifiers name the same condition, or one of them is generic. |
| D4 | A diagnostic or prior result in the paper explains the trend. | The explanation is speculative or restates the result. |
| D5 | The omitted experiment changes the central claim. | The omission is a secondary comparison or a sanity check. |
| D6 | A reviewer has publicly challenged the protocol and the paper must respond in open review. | The protocol is standard and the control is visible from the experimental section. |
| D7 | A specific scope condition is named and the result depends on it. | The label is repeated as a generic softening. |
| D8 | The legal context requires a specific scope statement (for example, medical, privacy, safety). | The list is generic and the scope is already positive. |
| D9 | The procedural detour changes reproducibility for a non-obvious reason. | The detour is a debugging episode. |
| D10 | The adjective is a defined technical term, tied to a named property. | The adjective substitutes for a missing number. |
| D11 | The summary names a non-trivial cross-result inference. | The summary restates the preceding measurements. |
| D12 | The untested generalization materially changes the interpretation. | The untested generalization is named in `Limitations` already. |
| D13 | A theorem or a controlled experiment supports the absolute. | The absolute is rhetorical. |
| D14 | The new term has a precise technical definition in the paper. | The new term is a relabel of a standard operation. |

### Vocabulary watch list for defensive patterns

The following words and constructions are common in defensive prose.
They are not banned; they are inspected. A pattern is a problem when it
falls into a D-class without satisfying the necessary-caveat map.

- D1 openers: `we emphasize`, `it should be noted`, `importantly`,
  `notably`, `to this end`, `to avoid misunderstanding`, `a potential
  concern`, `one might argue`.
- D2 phrases: `we do not claim`, `this should not be interpreted as`,
  `this does not establish`, `we make no claim`, `this is not meant to
  suggest`.
- D3 hedges: `although`, `while`, `despite`, `within`, `only`, `may`,
  `might`, `potentially`, `to some extent`, `in some cases`, `under
  certain conditions`.
- D4 excuses: `the lower score is likely due to`, `this degradation is
  expected`, `the result remains encouraging despite`, `given the
  difficulty`, `although the gain is small`.
- D5 omissions: `we did not include`, `is unnecessary`, `would be
  unfair`, `we leave this out`, `is out of scope because`.
- D6 fairness: `for a fair comparison`, `to ensure fairness`, `this
  provides a fair setting`, `we believe this is sufficient`, `this is
  the most reasonable comparison`.
- D7 labels: `preliminary`, `initial`, `suggestive`, `exploratory`,
  `proof-of-concept`, `within-scope`, `indicative`, `small-scale`,
  `early-stage`.
- D8 legalistic: long enumerations of `this paper does not`, `this
  paper should not be read as`.
- D10 adjectives: `strong`, `favorable`, `compelling`, `practical`,
  `reliable`, `safe`, `auditable`, `comprehensive`, `robust`,
  `promising`, `encouraging`, `convincing`, `competitive`.
- D11 summaries: `together, these results`, `taken together`, `this
  provides a concrete foundation for`, `these results further validate`,
  `in summary, we have shown`, `overall, the proposed method`.
- D13 absolutes: `any adaptive method would fail`, `this guarantees`,
  `it is impossible`, `there is no need`, `no method can`.
- D14 relabels: `our method is not simply`, `unlike naive`, `we go
  beyond`, `we move past`.

### Orthogonal relationship to other anti-AI rules

This D-table is detection of a specific kind of failure: prose that
anticipates, defends against, or apologizes to a reviewer. It is
orthogonal to:

- The 24-item `static/core/ai-writing-risks.md` table, which detects
  empty, ornamental, or AI-flavored prose such as generic openers,
  abstract-noun stacks, participial-clause chains, citation wallpaper,
  fabricated references, and self-discrediting boilerplate. Some
  sentences fail both; fix them once.
- The earlier "Over-defensiveness controls" section in this file, which
  sets the discipline (fact-boundary test, claim-tier policy, one
  qualifier per paragraph, single location for material limitations,
  edit-only pass). The D-table is the detection layer that the
  discipline applies to.

The D-table is also deliberately separate from any per-paper
`defensiveness score`. A score invites a detector reading, which this
skill refuses to make. Severity is a per-sentence tag, not a paper
total. The audit pass in
`static/fragments/prompts/anti-overdefensiveness.md` uses the tag, not
a score, when reporting findings.
