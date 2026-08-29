# Research basis for AI-writing controls

The controls in this package are based on writing quality and technical
traceability, not an attempt to prove whether prose was written by a person or
model. AI detectors are imperfect, and no vocabulary list is dispositive.

## Sources consulted

1. Matsui, K. "Delving Into PubMed Records: How AI-Influenced Vocabulary has
   Transformed Medical Writing since ChatGPT." *Perspectives on Medical
   Education* 14 (2025), 882-890. DOI: `10.5334/pme.1929`.
   <https://pmejournal.org/articles/10.5334/pme.1929>

   The study assembled 135 terms reported as potentially AI-influenced from 15
   prior studies and analyzed 27.5 million PubMed records from 2000-2024. In
   2024, 103 terms showed a marked increase; examples include `delve`,
   `underscore`, `primarily`, `meticulous`, `boast`, `showcase`, `surpass`,
   `intricate`, and `tapestry`. The study explicitly cautions that language
   trends predate ChatGPT and evolve naturally. This package therefore uses a
   contextual watch list, never a word ban or provenance test.

2. Reinhart, A. et al. "Do LLMs write like humans? Variation in grammatical and
   rhetorical styles." *Proceedings of the National Academy of Sciences* 122
   (2025), e2422455122. DOI: `10.1073/pnas.2422455122`.
   <https://pmc.ncbi.nlm.nih.gov/articles/PMC11874169/>

   In parallel human/LLM corpora, the authors found instruction-tuned models
   favored noun-heavy, informationally dense syntax, including more
   nominalizations, present-participial clauses, and phrasal coordination. The
   controls therefore request explicit actor-action-object relations and remove
   nested clauses only when they obscure the technical relation. They do not
   impose a fixed sentence length or prohibit nominalization needed for a
   mathematical or engineering term.

3. IEEE Author Center, "Submission and Peer Review Policies."
   <https://journals.ieeeauthorcenter.ieee.org/become-an-ieee-journal-author/publishing-ethics/guidelines-and-policies/submission-and-peer-review-policies/>

   IEEE instructs authors to double-check AI-generated results and warns that
   editing/grammar tools can make unwanted changes to references. It also has
   current disclosure requirements for AI-generated content. The skill keeps
   references out of language-only editing and requires verification.

4. COPE, "Authorship and AI tools."
   <https://publicationethics.org/guidance/cope-position/authorship-and-ai-tools>

   COPE states that authors remain responsible for all manuscript content,
   including AI-assisted content. This supports source preservation and human
   verification requirements.

5. Elsevier, "Generative AI policies for journals" (policy page consulted June
   2026).
   <https://www.elsevier.com/about/policies-and-standards/generative-ai-policies-for-journals>

   The policy requires authors to verify the accuracy, completeness,
   impartiality, and sources of AI output, notes that references may be
   incorrect or fabricated, and asks authors to preserve confidentiality and
   disclose substantive AI use where required. These are cross-publisher
   integrity controls; a named IEEE venue's current rules remain controlling.

## Interpretation

The sources support checking lexical overrepresentation, noun-heavy syntax,
generic phrasing, reference accuracy, and human accountability. They do not
support claims that a single word, any one style pattern, or a detector result
proves AI authorship. The package therefore targets usefulness and academic
precision: each sentence should identify the technical object, relation,
evidence, scope, or consequence that makes it necessary.
