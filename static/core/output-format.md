# Output format

For a normal manuscript request, return:

1. **Draft:** requested prose, with explicit `[Evidence needed: ...]` markers
   where required evidence is absent.
2. **Contribution statement:** one sentence.
3. **Section plan:** 3-7 compact paragraph or subsection jobs for a substantive
   section; omit for a short rewrite.
4. **Claim-evidence-limit table:** `Claim | Exact evidence/protocol | Strongest
   defensible wording | Boundary or counter-evidence | Display | Status` for
   every major claim.
5. **Assumptions or missing inputs:** only material unknowns.
6. **Technical checks:** concise notes on baselines, metrics, reproducibility,
   citation, causal language, boundary risks, and anti-template prose edits
   relevant to the request.

For a Results/Evaluation or full-manuscript restructuring request, add a
compact **evidence placement check**: retained main-text evidence, material
relocated to appendix/supplement, conclusion-changing limitations retained,
merged/deleted repetitions, and preservation-check status.

For Chinese source notes, provide polished English prose first, then brief
Chinese notes explaining structural decisions and required evidence.

For a submission-package task, return: `Readiness list`, `Draft materials`,
`Author input needed`, `Venue-specific verification`, and `Next actions`.

## Over-defensiveness checks in every output

Every manuscript or section draft must include the following five checks in
the `Technical checks` block, in addition to the existing baselines, metrics,
reproducibility, citation, causal language, boundary, and anti-template
notes. The five checks are derived from
`static/core/anti-template-prose.md` and the prompt templates in
`static/fragments/prompts/anti-overdefensiveness.md`.

1. **Fact-boundary survival.** For every qualifying phrase remaining in the
   body, state whether the fact boundary would change if the qualifier were
   deleted. Qualifiers that do not change the boundary are listed for
   removal in the edit pass.
2. **Qualifiers per paragraph.** Report the maximum number of qualifiers
   found in any body paragraph. The cap is one. Any paragraph above the cap
   is listed for revision in the edit pass.
3. **Limitation placement.** List each material limitation in the body and
   the location of its single statement (a `Limitations` heading, a
   `Discussion` section, the `Conclusion`, or the venue-required location).
   Body paragraphs that re-state a limitation are listed for revision.
4. **Edit-pass separation.** State whether the run was a generation pass or
   an edit-only pass. Generation runs may not remove author-supplied
   qualifiers. Edit runs may not add qualifiers, claims, or citations, and
   must return a change list of at most 5 entries.
5. **Self-discrediting language.** Quote any sentence in the body that uses
   self-discrediting language (`may not be reliable`, `may have limited
   practical value`, `the evaluation is too limited to draw conclusions`).
   Each quoted sentence is listed for revision with the positive-scope
   rewrite proposed in `references/anti-template-prose.md`.

If any of the five checks fails, the deliverable is returned as
`FAIL — over-defensiveness` with the failing items named. The standard
preflight and anti-template checks run only after the over-defensiveness
checks pass.
