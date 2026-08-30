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
