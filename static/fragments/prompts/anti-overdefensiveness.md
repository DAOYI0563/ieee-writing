# Anti-overdefensiveness prompt templates

These templates translate the over-defensiveness controls in
`static/core/anti-template-prose.md` into prompt material an agent can paste
into a drafting or revision request. The templates follow six sections:

`Task | Evidence boundary | Avoid | Output | Self-check | Source material`

The source-material slot is filled by the user. The other five slots are
filled by the agent from the manuscript's contribution, evidence plan, and
named venue. Each template also lists the section it is best suited to, and a
worked example.

The templates are not intended to replace `static/core/stance.md` intake or
`static/core/evidence-discipline.md` planning. They sit one layer down: they
shape the prose pass after the contribution, the verification plan, the
terminology list, and the section architecture are already stable.

---

## Template A: result or evaluation paragraph

For a single evaluation paragraph that currently shows defensive hedging.

```text
# Task
Rewrite the following evaluation paragraph so the central measured finding
is stated directly, the mechanism interpretation carries at most one
qualifier, and any extrapolation is moved to the Limitations section.

# Evidence boundary
- Direct evidence (named dataset, baseline, metric, protocol): <list>
- Mechanism interpretation permitted: <one short phrase or none>
- Extrapolation (do not state in the paragraph; move to Limitations): <list>

# Avoid
- Stacked hedges such as may, might, could, potentially, possibly, somewhat,
  to some extent, under certain conditions, in some cases.
- Defensive openers such as "It should be noted", "It is worth noting",
  "Importantly", "Notably", "To this end".
- Disclaimers that replace an argument: "the contribution may have limited
  significance", "the results may not be reliable", "future work is needed
  to confirm".
- Re-stating a material limitation that already appears in Limitations.

# Output
- One paragraph in technical English.
- State the measured finding first, name the comparator, metric, and
  condition inline, and cite the supporting figure or table.
- If a mechanism is named, attach at most one qualifier to that mechanism
  and keep the measured result free of hedges.
- Cross-reference Limitations in one short phrase, do not re-state the
  limitation in the paragraph.

# Self-check
- Fact-boundary test: every remaining qualifier in the paragraph would, if
  deleted, change the claim's fact boundary. If not, delete it.
- The paragraph contains at most one qualifying phrase.
- The paragraph does not introduce a new claim, citation, or comparison that
  the source did not support.

# Source material
<paste the paragraph and the figure or table it cites>
```

Worked example, input paragraph:

> These results may potentially suggest that, under certain conditions, the
> proposed method could possibly improve robustness to a limited extent
> compared to the baseline, though further validation is needed.

Worked example, output paragraph:

> On the test set described in Section IV-B, the method reduced the
> 95th-percentile latency by 18% relative to the baseline (Table II). The
> reduction is consistent with the queue-length bound derived in Section
> III. Robustness under cross-traffic bursts is discussed in the
> Limitations section.

---

## Template B: discussion or interpretation paragraph

For a discussion paragraph that drifts into a self-discrediting disclaimer.

```text
# Task
Rewrite the following discussion paragraph so the paragraph interprets a
result that the manuscript already established, names the tested scope
positively, and moves any untested condition to a single sentence in the
Limitations section.

# Evidence boundary
- Result already established by the manuscript: <one sentence>
- Tested scope: <dataset, workload, condition, hardware>
- Untested condition: <one sentence or none>

# Avoid
- Self-discrediting language such as "the results may not be reliable",
  "the contribution may have limited practical value", "the evaluation is
  too limited to draw conclusions".
- Forward-looking filler such as "future work should explore" without naming
  the condition that would change the claim.
- Repeating a condition already named in Limitations.

# Output
- One paragraph in technical English.
- Lead with the interpretation that the established result supports.
- Name the tested scope positively.
- If an untested condition is named, name it precisely and end the paragraph
  with one cross-reference to Limitations.

# Self-check
- The paragraph does not contradict a result the manuscript already
  established.
- The paragraph does not add a claim that requires evidence the manuscript
  does not contain.
- The untested condition, if named, is specific and falsifiable.

# Source material
<paste the discussion paragraph and the result section it interprets>
```

Worked example, input paragraph:

> It should be noted that the evaluation is limited, and therefore the
> proposed scheme may have limited practical significance, though further
> work is needed to confirm this.

Worked example, output paragraph:

> The evaluation covers the indoor 2.4 GHz scenario with static nodes; under
> these conditions, the proposed scheme reduces outage probability relative
> to the reference receiver. Outdoor mobility and interference from
> co-located networks are addressed in the Limitations section.

---

## Template C: edit-only pass over a finished draft

For a final pass over a complete draft where the prose is otherwise accepted.
The pass is only allowed to remove, not to add.

```text
# Task
Edit the following draft. Remove hedges, qualifiers, and disclaimers that
fail the fact-boundary test. Do not add claims, citations, examples, or
qualifiers. Do not rephrase a sentence unless the rephrase is required to
remove a stacked qualifier or hedge.

# Evidence boundary
- The contribution, evidence plan, terminology, and section architecture are
  already approved by the author. The manuscript is the source of truth.

# Avoid
- Adding a new claim, citation, or comparison.
- Adding a qualifier the source did not contain.
- Softening or strengthening an existing statement beyond the source.
- Reformatting headings, equations, tables, figures, or references.

# Output
- The full edited draft.
- A change list of at most 5 entries. Each entry contains:
  - location (section and paragraph),
  - removed text (a short verbatim quote, under 20 words),
  - reason (which fact-boundary test it failed, in one sentence).
- If the pass produced no changes, return the original draft and the word
  "no changes".

# Self-check
- The edit pass deleted only material that fails the fact-boundary test.
- The edit pass did not delete author-supplied qualifiers that survive the
  test.
- The change list contains at most 5 entries.

# Source material
<paste the full draft, or paste the section under review>
```

This template is the only one permitted to remove qualifiers produced during
generation. It must run as a separate pass, after generation has been
approved, and must not be invoked during the initial drafting step.

---

## Routing

These templates do not introduce a new `task` value in `manifest.yaml`. They
are invoked by the agent from the `manuscript` task when the user asks for a
prose-level correction, a paragraph rewrite, or a final polish. The agent
should state which template it is using before pasting the template body
into the prompt.

The templates are not a substitute for the `stance.md` intake, the
`workflow.md` plan, the `evidence-discipline.md` ladder, or the
`reference-style.md` rules. They are the prose discipline that sits on top of
all four.


---

## Template D: defensive-writing audit pass

For a high-signal audit of a complete draft, a section, or a paragraph
that already passed the fact-boundary test. The pass produces a per-sentence
audit table, a paper-level pattern summary, and a list of necessary
caveats to preserve. It does not propose a paper-level score, on purpose:
this skill refuses AI-detector readings.

```text
# Task
Audit the following text for defensive writing. Use the D1–D14 taxonomy
in `static/core/anti-template-prose.md`. For every match, decide whether
the sentence is `NECESSARY_CAVEAT`, `DEFENSIVE`, `MIXED`, or `CLEAN`
using the five-question test, and assign a severity of `Critical`,
`Major`, or `Minor`. Do not score novelty, do not judge technical
correctness except as needed to decide whether a caveat is necessary,
and do not increase the strength of any claim beyond the available
evidence.

# Evidence boundary
- The contribution, evidence plan, terminology, and section architecture
  are already approved by the author. The manuscript is the source of
  truth. The author-supplied qualifiers and citations must remain unless
  they fail the five-question test.

# Avoid
- Adding claims, citations, examples, or qualifiers.
- Softening or strengthening a statement beyond the source.
- Replacing a necessary caveat with a stronger claim.
- Returning a paper-level defensiveness number. Severity is per
  sentence only.

# Output
Return the following, in this order.

1. **Audit table** with one row per match. Columns, in order:
   - Location (section and paragraph, or sentence number);
   - Original (a short verbatim quote, under 25 words);
   - Type (D1, D2, ..., D14, or `none`);
   - Severity (`Critical`, `Major`, `Minor`, or `n/a`);
   - Necessity (`NECESSARY_CAVEAT`, `DEFENSIVE`, `MIXED`, or `CLEAN`);
   - Why defensive (one sentence, citing the five-question test);
   - Likely reviewer reaction (one sentence);
   - Action (`delete`, `rewrite`, `move-to-Limitations`, `preserve`);
   - Rewrite (a single concrete rewrite, or `n/a` for `preserve`).
2. **Paper-level patterns.** A short prose list of the recurring D-classes
   and the locations where they cluster. Do not assign a score.
3. **Highest-priority removals.** The 3 to 10 edits most likely to improve
   reviewer perception, ordered by impact.
4. **Necessary caveats to preserve.** A short list of caveats that must
   remain, with the location and the five-question reason.
5. **Repeated phrase audit.** A short list of any defensive phrase
   counted more than once in the text.

# Self-check
- The audit table contains one row per D-class match, no more, no less.
- Every row has all nine columns filled.
- No row suggests strengthening a claim beyond the available evidence.
- The paper-level patterns section does not include a numeric score.

# Source material
<paste the text to audit, or paste the section under review>
```

This template runs after the fact-boundary pass and the one-qualifier
rule have already been applied. The audit pass is detection only; the
edit-only pass in Template C does the actual rewriting.

---

## Template E: decision-priority pass for unfavorable material

For a section that contains an unfavorable result, a missing comparison, a
weakness the manuscript cannot ignore, or material the author is unsure
how to position. The pass applies a fixed priority order, so the editor
chooses the most defensible transformation before resorting to a stated
weakness.

The priority order is taken from the Worigin0314 `academic-defensive-writing-auditor`
and the Adkid-Zephyr `anti-defensive-writing-Skill` patterns, adapted to
this skill's evidence-first stance: reframe before stating, narrow before
disclosing.

```text
# Task
The following section contains material that is not in the manuscript's
favor. Apply the seven-step decision order below. For each step, state
whether the step applies and what changes. Stop at the first step that
fully removes the defensiveness; do not apply later steps once the
section is no longer defensive.

# Decision order
1. **Delete.** If the material is not required to support a central
   claim, delete it.
2. **Narrow the claim.** If the material undermines a claim that the
   evidence does not firmly support, narrow the claim so the material
   no longer collides with it.
3. **Switch evaluation dimension.** If the material reflects a different
   goal, scenario, or constraint than the manuscript's main comparison,
   re-frame the result in that frame instead of head-on with the main
   comparison.
4. **Explain as a trade-off.** If the material reflects a real
   engineering trade-off, state the trade-off once in technical terms
   (cost, latency, memory, coverage) and move the explanation to
   `Limitations`.
5. **Reorganize.** If the material distracts from the main line, move
   it to the appendix, the supplement, or a repository log, and
   cross-reference it from the main text.
6. **Redefine the story.** If the material contradicts the manuscript's
   central narrative, redefine the problem and the contribution so the
   material no longer carries the central claim. This step is a
   structural change; it must be approved by the author before
   rewriting the section.
7. **State plainly.** If the material is unavoidable and truly affects
   the core conclusion, state it once, in a single sentence, in
   `Limitations`, with the specific condition named.

# Evidence boundary
- The author-supplied evidence, protocol, and measurements are the
  source of truth.
- A claim can be narrowed only when the narrower claim is still
  supported by the same evidence.
- The trade-off explanation in step 4 must be tied to a measurement or
  a protocol fact, not a speculation.

# Avoid
- Restating the unfavorable material as a self-discrediting disclaimer.
- Adding a new claim, citation, or comparison to defend the material.
- Using steps 1 to 5 in a way that hides a material limitation; step 7
  is the only path that allows the limitation to remain in the text.
- Using step 6 without author approval.

# Output
Return, in this order:
1. **Decision log.** A numbered list of the steps applied, with one
   sentence each: what the step changed, and why the editor stopped.
2. **Revised section.** The section as it stands after the applied
   steps, with all changes marked `[ADDED]`, `[REMOVED]`, `[MOVED]`.
3. **Open question for the author.** If step 6 is required, the
   decision log returns the section unchanged and a single open
   question for the author to confirm the new story before the
   section is rewritten.

# Self-check
- The decision log stops at the first step that fully removes the
  defensiveness. No later step is applied after a stop.
- The revised section marks every change with `[ADDED]`, `[REMOVED]`,
  or `[MOVED]`. No unmarked changes appear.
- No claim has been strengthened beyond the available evidence.
- If step 7 was reached, the limitation appears once, in a single
  sentence, in `Limitations`, with the condition named.

# Source material
<paste the section that contains the unfavorable material, and a short
note from the author on what they want to keep>
```

This template is used when the manuscript contains a real problem the
author has not yet decided how to handle. The pass never invents a
defense. The pass either removes the problem through a re-frame or
moves the problem to a single named location.
