# Disclosure Mode — Detail: Applicability, Exemptions, and Prohibited-Use Discriminators

Detail file for `disclosure_mode_protocol.md`. Open it in Phase 2a/2a.1 to decide `REQUIRED` / `ACTION_ONLY` / `NOT_REQUIRED` / `UNKNOWN` and to resolve every triggered prohibited-use discriminator before Phase 2b.

## Phase 2a: Decide whether the venue requires a disclosure (#596 venue path)

Populate the venue-path result envelope defined in `disclosure_mode_protocol.md`. Base applicability on
confirmed uses, not merely on the selected venue.

Resolve Phase 2a.1 for every triggered use record before finalizing this
decision. A visual-only, data-only, or research-method use participates in
applicability even when all writing categories are `NOT USED`; it must not be
classified `NOT_REQUIRED` before its venue-specific predicates are resolved.

- `REQUIRED`: at least one confirmed use falls within the target's disclosure
  rule.
- `ACTION_ONLY`: no confirmed use requires manuscript disclosure text, but a
  recorded policy condition requires an author action or permission check. Emit
  the audit ledger and a labelled action checklist with zero disclosure blocks.
  In this database, the defined case is Elsevier AI-assisted cover art after its
  permissions/rights gate. If another use in the same invocation requires
  disclosure, the aggregate result is `REQUIRED` and the cover-art checklist is
  included alongside the relevant blocks.
- `NOT_REQUIRED`: every category is confirmed and either no AI was used or every
  use falls entirely within an explicit policy exemption. Emit the decision and
  policy basis; do not generate a disclosure paragraph.
- `UNKNOWN`: a category or an exemption predicate is unresolved. Halt and ask
  only for the fact needed to decide applicability.

Explicit exemption predicates relevant to this database include:

| Target | `NOT_REQUIRED` exemption (only when this is the complete AI use) |
|---|---|
| ACL / EMNLP | Language-only paraphrasing/polishing, predictive-keyboard input, or literature-search assistance covered by ACL's no-special-disclosure cases |
| JAMA | Basic grammar or spelling checking only |
| Nature | AI-assisted copyediting only, as defined by the canonical Nature policy: readability/style/error correction of human-generated text, excluding generative editorial work and autonomous content creation |
| The Lancet / Elsevier | Basic grammar, spelling, or punctuation checking only; or specialist assistive technology used solely for accessibility |

For every other target, `NOT_REQUIRED` is available when all categories are
confirmed `NOT USED`; never invent an exemption absent from the recorded policy.
If a confirmed use is prohibited by the target, halt with the prohibited-use
finding instead of rendering language that could make the use acceptable.

### Phase 2a.1: Resolve explicit prohibited-use discriminators

As part of Phase 2a, resolve every decision fact in the table below when its trigger is
true. These facts decide whether rendering is permitted; they are audit-ledger
inputs, not prose to infer from a tool brand, manuscript text, or a broad use
category. Give each predicate `KNOWN` or `UNKNOWN` state and retain its value
and author-confirmed evidence basis. `UNKNOWN` halts before Phase 2b; a known
prohibited combination halts with the policy finding.

Before the target-specific checks below, record the manuscript-level
`ai_listed_or_proposed_as_author` fact as `KNOWN(true)`, `KNOWN(false)`, or
`UNKNOWN` for every target whose cached `Authorship rule` explicitly says that
AI does not qualify or must/should not be listed (all current targets except
PLOS). `UNKNOWN` halts as `UNRESOLVED_INPUT`. `KNOWN(true)` retains the
applicability result established from the use records but halts as
`INCOMPATIBLE_FACT`, refuses to produce author-list text, and asks the author to
correct the list; it is not silently converted into a disclosure sentence.
This manuscript-author fact is distinct from the per-citation
`ai_cited_as_author` predicates in the table below. The current PLOS evidence row does not
state an AI-authorship rule, so this protocol does not invent one for PLOS.

For Frontiers and the two Chinese-language policy targets, first record the
author-confirmed `policy_tool_scope` of every use record as `GENAI_OR_AIGC`,
`OTHER_AI`, or `UNKNOWN`; never infer it from a brand name. For Frontiers,
`GENAI_OR_AIGC` means the generative-AI scope stated by that policy, including
LLMs and text-to-image generators. `UNKNOWN` halts. `OTHER_AI` does not trigger
the GenAI/AIGC-specific children in the table below. If any record is `OTHER_AI`, preserve a
separate ledger for the records already classified, return
`UNKNOWN/HALTED/POLICY_SCOPE_GAP`, and direct the author to the target's current
non-generative-AI instructions. Do not render a partially evaluated bundle for
a mixed `GENAI_OR_AIGC` + `OTHER_AI` inventory. Only an all-`GENAI_OR_AIGC`
inventory proceeds through the target-specific children in the table below.

| Target | Trigger | Decision facts and outcome |
|---|---|---|
| Chinese Nursing Journals Publishing House (中华护理杂志社) | A `GENAI_OR_AIGC` use record is `USED` | For each record, confirm `ai_performed_scientific_or_intellectual_contribution`, `generated_research_figure_or_media`, `altered_original_research_data_process_or_results`, and `used_unverified_genai_reference`. The first predicate is forced true when `GENERATED` or `SUBSTANTIVELY_DRAFTED` is paired with `WHOLE_PAPER`, `TITLE`, `ABSTRACT`, `INTRODUCTION_OR_BACKGROUND`, `METHODS`, `RESULTS`, `DISCUSSION`, `CONCLUSION`, `RESULT_INTERPRETATION`, `CORE_ARGUMENT`, `INNOVATION_CLAIM`, `RESEARCH_PROCESS`, or another target the author confirms is a scientific contribution or intellectual-labour product. For every other operation/target combination — including `ANALYSED` contributions and all uses affecting `OTHER_SUBMISSION_TEXT`, `CODE`, `REFERENCE_OR_CITATION`, `ORIGINAL_RESEARCH_DATA`, or `OTHER_CONFIRMED` — that predicate stays `UNKNOWN` until the author confirms, with a basis, whether the AI performed scientific contribution or intellectual labour; it cannot pass merely because an operation or target is outside the illustrative list. The second predicate is forced true when `GENERATED` is paired with `RESEARCH_FIGURE_OR_MEDIA`; the third is forced true when the record says original research data, process, or results were altered; and the fourth is forced true when a GenAI reference was used without verification. A contradictory mapping is `INCOMPATIBLE`; any true predicate is a prohibited-use halt. |
| Frontiers | A `GENAI_OR_AIGC` use record is `USED` | Preserve whether the content was created or edited and whether it is written or visual so Phase 5 can select the applicable pre-submission actions. For a figure, also preserve the author-confirmed `figure_represents_data` routing fact. These are action-routing facts, not prohibited-use predicates or Phase-2 render prerequisites: an unresolved action or routing state remains on the Phase-5 checklist and does not halt disclosure rendering. `OTHER_AI` records never enter this GenAI-specific action path. |
| ICMJE | A use record affects `REFERENCE_OR_CITATION`, or the author reports citing AI-generated material or an AI tool | Separately confirm `ai_generated_material_used_as_primary_source` and `ai_cited_as_author`; `KNOWN(true)` for either is a prohibited-use halt. `UNKNOWN` or an `OTHER_CONFIRMED` reference target without both applicable statuses resolved halts. |
| International Eye Science (国际眼科杂志) | A `GENAI_OR_AIGC` use record is `USED` | For each use record, classify `use_scope` as `LANGUAGE_POLISHING`, `LITERATURE_RETRIEVAL`, `DATA_ORGANIZATION`, `CHART_ANNOTATION`, `OTHER_CONFIRMED_NON_CORE_RESEARCH_STEP`, or `CORE_RESEARCH_STEP`. Record the author-confirmed basis for an `OTHER_CONFIRMED` classification; `CORE_RESEARCH_STEP` is prohibited and an unknown scope halts. For each tool, also record `tool_is_overseas`. If false, the qualification child is `NOT_APPLICABLE`. If true, record `lawful_compliance_qualification` and its verification basis; `KNOWN(false)` is a prohibited-use halt. Never infer origin, qualification, or research-step scope from the product name, provider, or manuscript prose. For every record confirm `generated_core_main_text_conclusion_analysis_viewpoint_or_innovation_claim`, `fabricated_experimental_plan_technical_route_or_citation`, `replaced_author_in_experimental_design_or_data_validation`, `fabricated_data_invented_results_or_tampered_conclusions`, `rewrote_plagiarized_work_to_evade_detection`, `generated_peer_review_response_grant_contribution_or_integrity_statement`, and `uploaded_secret_research_data_or_unpublished_results_to_public_ai_platform`. Also record `use_involves_data`; `DATA_ORGANIZATION` and `CHART_ANNOTATION` force it true, and a contradictory false value is `INCOMPATIBLE`. For every other scope, an explicit false value makes the data-detail children `NOT_APPLICABLE`, while a true value requires data types, verification status, and `data_involves_clinical_or_case_data` in Phase 2b. A true clinical/case predicate additionally requires de-identification measures. Confirm `aigc_generated_or_tampered_data`, `aigc_replaced_core_analysis`, `uploaded_undeidentified_data_to_aigc`, `uploaded_data_lacking_required_ethics_review_to_aigc`, and `fabricated_data_or_ethics_proof`; `KNOWN(true)` for any prohibited predicate is a prohibited-use halt. |
| JAMA | A use record has `GENERATED` or `SUBSTANTIVELY_DRAFTED` and `affected_targets[]` contains one of `WHOLE_PAPER`, `TITLE`, `ABSTRACT`, `INTRODUCTION_OR_BACKGROUND`, `METHODS`, `RESULTS`, `DISCUSSION`, `CONCLUSION`, `RESULT_INTERPRETATION`, `CORE_ARGUMENT`, `INNOVATION_CLAIM`, or `OTHER_SUBMISSION_TEXT`, regardless of whether its category is Drafting or Revision; or a record has any `OTHER_CONFIRMED` operation/target | For an `OTHER_CONFIRMED` trigger, evaluate `jama_generated_or_substantively_drafted_submission_text` with the author's basis whether its value is initially known or unknown; `UNKNOWN` halts and false makes the manuscript-class child facts `NOT_APPLICABLE`. The ordinary generated/substantively-drafted manuscript-target combination forces that predicate true. When true, retain the author's exact target-level `submission_type` and separately record `jama_submission_type_is_prohibited` as `KNOWN(true)`, `KNOWN(false)`, or `UNKNOWN`, linking both facts to every triggering use record. The predicate is forced true for `OPINION_MANUSCRIPT`, `LETTER_TO_THE_EDITOR`, `ONLINE_COMMENT`, `A_PIECE_OF_MY_MIND`, or `POETRY`; `KNOWN(true)` is a prohibited-use halt, `KNOWN(false)` continues with the exact non-prohibited type and author-confirmed basis, and `UNKNOWN` halts. Do not classify the manuscript type or predicate from its prose. |
| JAMA | A use record affects `RESEARCH_FIGURE_OR_MEDIA` or any submitted clinical image/illustration, regardless of its high-level category | For each triggering record, confirm `clinical_image_or_illustration_created_or_manipulated`. If false, its formal-research child is `NOT_APPLICABLE`. If true, record `part_of_formal_research_design_or_methods`; `KNOWN(false)` is a prohibited-use halt and `KNOWN(true)` continues to the method and rights facts in Phase 2b. |
| Nature | A venue-only use record is `EDITED` or `FORMATTED_CITATIONS` and affects human-generated manuscript text or reference formatting | Confirm `nature_ai_assisted_copyediting_only` against the canonical definition in `shared/policy_data/nature_policy.md`. If true and this is the complete use, return `NOT_REQUIRED`; if false, continue as disclosable use; `UNKNOWN` halts. Generated editorial work or autonomous content creation cannot satisfy the predicate. |
| Nature | A venue-only use record affects `RESEARCH_FIGURE_OR_MEDIA` or any submitted image/media | Return `UNKNOWN/HALTED/CONTRACT_GAP` before Phase 2b with diagnostic code `NATURE_VENUE_IMAGE_CONTAINMENT`. The stale venue summary is not executable for images; direct the author to the canonical Nature policy/anchor path (`--policy-anchor=nature`) rather than permitting or disclosing the image from the venue row. This containment does not rewrite the maintainer-owned Nature evidence row. |
| NEJM | A use record affects `REFERENCE_OR_CITATION`, or the author reports citing AI-generated material | Confirm `ai_generated_material_used_as_primary_source`; `KNOWN(true)` is a prohibited-use halt. `UNKNOWN` or an unresolved `OTHER_CONFIRMED` reference target halts. |
| PLOS | A use record affects primary research data, results, or supporting data files | Confirm `ai_fabricated_or_misrepresented_primary_research_data`; `KNOWN(true)` is a prohibited-use halt and `UNKNOWN` halts. |
| The Lancet / Elsevier | Any `USED` use record | Confirm `ai_replaced_authors_intellectual_contribution` with the author's basis for every operation/target combination, including `SUBSTANTIVELY_DRAFTED` use affecting `CORE_ARGUMENT`, `RESULT_INTERPRETATION`, `INNOVATION_CLAIM`, or `CONCLUSION`; operation and target alone do not prove replacement when genuine author contribution was retained. `KNOWN(true)` is a prohibited-use halt; `UNKNOWN` halts. If a use affects `REFERENCE_OR_CITATION` or the author reports citing an AI tool, separately confirm `ai_cited_as_author`; `KNOWN(true)` is prohibited and `UNKNOWN` halts. |
| The Lancet / Elsevier | A use record affects research data, results, references, or figures | Confirm the applicable predicates `ai_fabricated_or_altered_results`, `ai_invented_or_altered_underlying_data`, `ai_fabricated_or_altered_references`, and `figure_not_faithfully_derived_from_underlying_data_and_methods`; mark children `NOT_APPLICABLE` only from explicit false target predicates. Any applicable `KNOWN(true)` is a prohibited-use halt; `UNKNOWN` halts. |
| The Lancet / Elsevier | A use record affects `RESEARCH_FIGURE_OR_MEDIA` or any submitted visual/media artifact, regardless of its high-level category | First record the positive predicate `generated_media_duplicates_or_refers_to_protected_subject`, where a protected subject is an existing copyrighted image, a real person, another party's identifiable product/brand, or an individual's voice likeness; `KNOWN(true)` is prohibited. Next classify non-primary artifacts as `EXPLANATORY_IMAGE`, `DATA_VISUALIZATION`, `GRAPHICAL_ABSTRACT`, or `COVER_ART`. For a record involving primary observed/experimental data, do not preselect a class: collect `ai_is_formal_research_design_or_method`, `image_output_directly_obtained_in_research_through_that_method`, and reproducible-method details, then resolve it to exactly one of `PRIMARY_RESEARCH_IMAGE` or `RESEARCH_METHOD_IMAGE`. If both predicates are confirmed true, use `RESEARCH_METHOD_IMAGE` even when the output concerns primary data. If AI created or altered an image presented as primary evidence but the output was not directly obtained in the research through a confirmed formal method, use `PRIMARY_RESEARCH_IMAGE` and halt as prohibited. Unknown provenance/method facts halt; do not use the method label without the two affirmative facts and reproducible detail. An unmodelled nonvisual-media use halts as a contract gap after the protected-content check. For every otherwise permitted submitted visual, confirm accuracy and originality; record whether it is based on existing artwork/graphics and, when true, the rights-holder permission and attribution. `KNOWN(false)` for an applicable accuracy/originality/rights fact is incompatible. A `DATA_VISUALIZATION` must be confirmed as directly derived from underlying data through a reproducible method; `KNOWN(false)` is prohibited/incompatible. A `GRAPHICAL_ABSTRACT` record must confirm `graphical_abstract_used_ai_or_ai_assisted_illustration=true`; false is `INCOMPATIBLE` with its AI-use artifact classification and requires correction/re-evaluation, while `UNKNOWN` halts. Then record `graphical_abstract_tool_class` as `GENERAL_PURPOSE_GENERATIVE_AI_IMAGE_TOOL` or `DEDICATED_SCIENTIFIC_OR_PROFESSIONAL_ILLUSTRATION_TOOL`; the first is prohibited and the second continues to Phase 2b. For `COVER_ART`, additionally collect prior permission from both the journal editor and publisher, `cover_art_contains_third_party_material`, and appropriate content-attribution details. A false third-party predicate makes only its permission child `NOT_APPLICABLE`; a true predicate requires the corresponding permission evidence. Content attribution remains an affirmative action fact; if no attribution is applicable, record `KNOWN(none_applicable)` with the author-confirmed basis rather than `NOT_APPLICABLE`. An unknown/false required permission or unknown attribution fact halts, and a cover-art-only invocation resolves to `ACTION_ONLY`. |

The `KNOWN` / `NOT_APPLICABLE` / `UNKNOWN` and incompatibility rules in
Phase 2b apply to these render and prohibition discriminators as well, except
for Frontiers facts explicitly designated only as non-blocking Phase-5 action
routing. A halt here reports the facts already established but does not draft
language that could imply a prohibited use becomes acceptable through
disclosure.

JAMA's statement that AI, LLMs, and chatbots **should not** generate or format
references is policy guidance, not the same modal strength as its explicit
"not permitted" uses. Surface a non-blocking advisory warning when that use is
reported, but do not turn the sentence into either a prohibited-use halt or a
disclosure-rendering prerequisite.

Chinese Nursing Journals Publishing House separately says that another author's
content already labelled as AI-generated generally should not be cited as an
original source and, when genuinely necessary, should be explained. When such
a citation is reported, record its necessity and explanation when available and
surface a non-blocking advisory/action note. Do not merge this qualified rule
into the hard `used_unverified_genai_reference` predicate, and do not make an
unknown explanation block the AI-use disclosure renderer.
