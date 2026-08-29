# AI-writing risk check

This check targets recurrent failure patterns in AI-assisted technical writing.
It is a revision aid, not an AI detector: no word, sentence form, or structural
choice proves that text was generated. Inspect meaning and genre fit before
editing. Do not weaken correct technical prose merely to evade a detector.

## 24 recurrent problems and repairs

| # | Problem | What to inspect | Repair only when warranted |
| --- | --- | --- | --- |
| 1 | Generic opening | Broad claims about a field with no task or constraint | Start with the concrete task, operating condition, and unresolved limitation. |
| 2 | Abstract as mini-introduction | Background consumes space needed for contribution and result | Keep one problem, contribution, principal evidence, and bounded implication. |
| 3 | Empty transition | `Moreover`, `Thus`, `Importantly`, or similar words state no relation | Delete it or name the actual contrast, cause, condition, or consequence. |
| 4 | Importance announcement | `It is worth noting` or `This is crucial` replaces an argument | Give the consequence, metric, risk, or remove the sentence. |
| 5 | Promotional adjective | `novel`, `powerful`, `promising`, `comprehensive`, or `robust` lacks a definition | State the technical difference and evidence; retain a defined standard term. |
| 6 | Grandiose metaphor | `landscape`, `realm`, `tapestry`, `journey`, or `ecosystem` appears in a technical claim | Name the field, system, dataset, method, or relationship. |
| 7 | Inflated action verb | `delves`, `unveils`, `showcases`, `harnesses`, `catalyzes`, or `transforms` overstates ordinary work | Use `analyzes`, `measures`, `implements`, `compares`, or the actual action. |
| 8 | Abstract-noun stack | Nouns obscure who computes, compares, or changes what | Recover a subject, verb, and technical object. |
| 9 | Nominalization overload | Repeated `-tion`, `-ment`, `-ness`, or `-ity` forms hide the action | Keep stable technical terms; turn the rest back into verbs. |
| 10 | Participial-clause chain | Several `-ing` clauses postpone the main relation | Put the main actor and verb early; split only when it preserves the logic. |
| 11 | Symmetric, uniform rhythm | Every paragraph has the same three-step cadence or similar length | Let sentence and paragraph length follow the evidence and section job. |
| 12 | Over-sectioning | Headings, lists, or labeled mini-sections replace narrative flow | Combine headings whose reader question is the same; retain venue-required structure. |
| 13 | Feature-list method | Components are named with no causal role, interface, or test | State what each part receives, does, returns, and how evaluation tests its role. |
| 14 | Duplicate claim | Same contribution appears in title, abstract, introduction, results, and conclusion unchanged | Give each occurrence a distinct function: introduce, demonstrate, interpret, or delimit. |
| 15 | Result inventory | Every metric and dataset is recited without a decision-relevant pattern | Report the primary comparison, then explain the result that changes interpretation. |
| 16 | Citation wallpaper | Long clusters of citations or citation after unsupported broad claims | Cite the specific source for the specific claim; summarize technical differences fairly. |
| 17 | Fabricated or drifted reference | Plausible but unverified author, title, DOI, venue, or claim attribution | Verify against the publisher, DOI registry, or supplied reference record; never edit a bibliography by language model guesswork. |
| 18 | Baseline laundering | A selected comparator is described as `strongest`, `standard`, or `state of the art` without support | Name the selection criterion and scope, or use a neutral description. |
| 19 | Unsupported quantification | Exact gains, significance, complexity, scale, or resource claims lack a source display/protocol | Restore the evidence, qualify the statement, or mark the information needed. |
| 20 | Causal escalation | Correlation or benchmark difference becomes `causes`, `drives`, `enables`, or `determines` | Use the strongest statement licensed by the design; identify the intervention or proof for causal language. |
| 21 | Lost counter-evidence | Negative, mixed, subgroup, or failure results disappear during polish | Restore it beside the affected claim and state the practical boundary. |
| 22 | Cosmetic limitation | `Future work should...` replaces the current limitation | Identify the untested condition, affected claim, and next validation step. |
| 23 | Self-discrediting disclaimer | Vague apology says the work may lack value or reliability | State the actual tested scope and unresolved condition without hiding a material limit. |
| 24 | Internal process jargon in paper prose | `contract`, `ledger`, `audit`, `gate`, `firewall`, `guardrail`, `scaffold`, `blueprint`, `toolkit`, `pipeline`, `framework`, `hash`, or `trace` lacks a formal referent | Replace it with the actual method, procedure, table, criterion, result, checksum, or data structure; retain it only when defined or standard in the domain. |

## Vocabulary watch list

The following terms are reported as overrepresented in some LLM-assisted text
or frequently sound generic in technical prose: `delve`, `underscore`,
`meticulous`, `intricate`, `pivotal`, `tapestry`, `realm`, `landscape`,
`seamlessly`, `holistic`, `multifaceted`, `groundbreaking`, `transformative`,
`unveil`, `showcase`, `harness`, `leverage`, `foster`, `facilitate`,
`catalyze`, `boast`, `comprehensive`, `crucial`, `notably`, and `importantly`.

This is a prompt for inspection, not a forbidden-word list. Keep a word when it
is the most accurate technical term and the surrounding sentence supplies a
definition, comparison, or evidence. Replace it when it is ornamental,
unfalsifiable, or out of register for an IEEE paper.

In communications papers, do not flag standard functional moves merely because
they recur: `we consider`, `we formulate`, `we derive`, `as shown in Fig. X`,
and `it is observed that` often mark model scope, a derivation, or a figure
inference. Also retain `framework`, `robust`, and `significant` when they have a
formal definition or nearby quantified support. The risk is empty usage, not the
word itself.

## Required checks for AI-assisted revisions

1. Compare every changed proposition with the source: numerical values, units,
   directions, rankings, metrics, baselines, protocols, citations, equations,
   table/figure references, failures, limitations, and disclosures must remain
   correct.
2. Verify citations separately from prose. Do not let a language pass change
   reference entries, citation keys, or claims of what cited work establishes.
3. Check that title, abstract, contribution list, results headings, discussion,
   and conclusion use the same scope and terminology.
4. Check the named venue's current disclosure policy if generative AI made
   substantive textual or organizational changes. The author remains responsible
   for accuracy, originality, confidentiality, and the final manuscript.

## Pass condition

The revision passes when it is more specific, technically legible, and
authorial without changed science, exaggerated scope, fabricated support, or
unexplained jargon. It does not pass merely because it contains fewer watched
words or is less likely to trigger an automated detector.
