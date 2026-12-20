# Disclosure Mode — Detail: Venue Aliases, Categories, and Use Records

Detail file for `disclosure_mode_protocol.md`. Open it when resolving a `--venue` selector, categorizing AI use in Phase 2, or building `#596` use records.

## Venue selector aliases added by #596

Match case-insensitively after trimming surrounding whitespace. The left-hand
label is the canonical database heading; the remaining values are accepted
aliases. Any value not listed here or in the pre-v2 selector set is unknown.

| Canonical target | Accepted aliases |
|---|---|
| BMJ | `The BMJ` |
| Chinese Nursing Journals Publishing House | `中华护理杂志社` |
| Frontiers | `Frontiers journals` |
| ICMJE | `International Committee of Medical Journal Editors` |
| International Eye Science | `国际眼科杂志` |
| JAMA | `Journal of the American Medical Association` |
| NEJM | `The New England Journal of Medicine`, `New England Journal of Medicine` |
| PLOS | `PLOS journals`, `PLOS ONE` |
| The Lancet | `Lancet` |

`JAMA Network` without the exact journal name and an arbitrary `Frontiers in
...` title are not silently treated as JAMA or Frontiers. Ask for the exact
target or current target policy. This prevents a family/publisher label from
quietly inheriting one member journal's instructions.

## Phase 2: Categorize AI usage

Produce a categorized list of how AI was used in the manuscript:

| Category | Examples |
|---|---|
| Research assistance | Literature search, annotated bibliography, claim verification |
| Citation checking | Reference/source verification, citation accuracy/completeness checking, claim-to-source checking (distinct from citation-format conversion) |
| Drafting assistance | Section drafting, paraphrasing, outline generation |
| Revision assistance | Reviewer response drafting, tracked changes, consistency checking |
| Editing assistance | Grammar, style, formatting, citation format conversion |
| Analysis assistance | Not applicable to pure writing flows; flag if the paper reports any analysis the AI did |
| Visual / artwork / media assistance | Explanatory figures, data visualizations, primary-research images, research-method images, clinical illustrations, graphical abstracts, cover art, or other submitted media |
| Peer review simulation | `academic-paper-reviewer` was used on the draft pre-submission |
| Other / unclassified AI use (logged or external) | Preserve the source and the author's verbatim description of any use that does not fit the rows above; do not force-map it from prose |

For each category, mark: USED / NOT USED / UNCERTAIN. UNCERTAIN items require user confirmation before the disclosure text is finalized.

On either track, a `USED` `OTHER / UNCLASSIFIED` category preserves the
author's verbatim description and halts before venue Phase 2a or anchor
evaluation until the author maps it to an executable category. It is never
dropped or relabelled without author confirmation. The venue path returns
`UNKNOWN/HALTED/UNRESOLVED_INPUT`; the anchor path returns the intake-pending
annotation defined by its own protocol.

For the #596 venue track, create one author-confirmed use record per distinct
`tool × task/run/artifact` for every `USED` category. Each record retains the
tool identity, purpose, category, affected section or artifact, whether the use
was manuscript preparation or part of the research, `operations[]` from the
closed set `GENERATED`, `SUBSTANTIVELY_DRAFTED`, `EDITED`, `ANALYSED`,
`SEARCHED`, `CHECKED_CITATIONS`, `FORMATTED_CITATIONS`, `OTHER_CONFIRMED`, and
`affected_targets[]` from the closed set `WHOLE_PAPER`, `TITLE`, `ABSTRACT`,
`INTRODUCTION_OR_BACKGROUND`, `METHODS`, `RESULTS`, `DISCUSSION`, `CONCLUSION`,
`RESULT_INTERPRETATION`, `CORE_ARGUMENT`, `INNOVATION_CLAIM`,
`RESEARCH_FIGURE_OR_MEDIA`, `ORIGINAL_RESEARCH_DATA`, `RESEARCH_PROCESS`,
`SUPPORTING_DATA_FILE`, `REFERENCE_OR_CITATION`, `CODE`, `PEER_REVIEW_MATERIAL`,
`OTHER_SUBMISSION_TEXT`, `OTHER_CONFIRMED`.
Classify operations by what the tool actually did, not by the high-level
category label: a rewrite that creates, replaces, or restructures substantive
manuscript content is `SUBSTANTIVELY_DRAFTED` even when the category is
Revision assistance; `EDITED` is limited to non-substantive surface correction
that does not supply or replace scientific claims, reasoning, interpretation,
or conclusions. If that boundary is uncertain, keep the operation unresolved
and halt rather than choosing the less restrictive label.
Every `OTHER_CONFIRMED` operation or target carries the author's verbatim
description and stays unresolved for any venue predicate that depends on it
until the author maps it or supplies the predicate-specific confirmation and
basis. Do not collapse multiple tools, prompt runs, figures, or research tasks
into a single generic use. These records feed both the prohibited-use
discriminators and the venue-required fact ledger. A mapped record must also
resolve its operation and target before Phase 2a. The anchor track keeps its
separate per-anchor input contract after the shared unclassified-use gate
in this section.
