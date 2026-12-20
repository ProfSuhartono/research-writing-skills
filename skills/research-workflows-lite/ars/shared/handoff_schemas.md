# Handoff Schemas — Cross-Skill Data Contracts

## Purpose

Data structure for every artifact between stages. Producers/consumers MUST conform; consumers validate and request re-generation on violations. Markdown output; missing required fields trigger `HANDOFF_INCOMPLETE`.

**#673 activity exclusion:** adjudication activity is not handoff cargo. Its projection of the terminal state root `run_id`, `pending_adjudication_activity_bindings[]`, sealed `adjudication_activity_sources`, selected-store information, store records, renderer output, and diagnostics stay only in the state tracker's local advisory side channel — never in any numbered schema, Material Passport, stage transfer, gate/verdict/checkpoint input, Process Record, or model/observer/compliance input (`academic-pipeline/agents/state_tracker_agent.md` § "Adjudication-activity metadata"). Schema-owned `run_id` fields elsewhere are unaffected.

Exact wording, examples, and protocols are in the detail files below; open the matching one before producing or validating.

## Schema 1: RQ Brief

**Producer**: `deep-research/research_question_agent` | `deep-research/socratic_mentor_agent`. **Consumer**: `deep-research/research_architect_agent` | `academic-paper/intake_agent`.

**Required**: `research_question` (interrogative); `sub_questions` (2-5); `finer_scores` `{feasible, interesting, novel, ethical, relevant: 1-5}` (#938; average >= 3.0, none below 2); `scope` `{in_scope, out_of_scope, domain, timeframe, geography, population}`.

**Optional**: `methodology_type`, `theoretical_framework`, `keywords` — producer emits none since #938 (method: Blueprint; keywords: Schema 2); `socratic_insights`; `hypothesis`; `exclusion_criteria`; `sub_question_bindings` (#547 `{sub_question, inherits, deviations}`; omitted axes inherit `scope`, deviations replace their bound, absent = full parent scope); `stakeholders`; `ethical_flags`.

## Schema 2: Bibliography

**Producer**: `deep-research/bibliography_agent`. **Consumer**: `deep-research/synthesis_agent` | `deep-research/source_verification_agent` | `academic-paper/literature_strategist_agent`.

**Required**: `sources` (min 15 full, 5 quick); `search_strategy` `{databases, keywords, inclusion_criteria, exclusion_criteria, date_range, last_searched_at?}` (#548: SHOULD record it; E5 requires it for SUPPORTED_WITHIN_SEARCH); `coverage_assessment`; `minimum_sources` (15/5). **Coverage**: fit-for-purpose support per claim/role, or a disclosed bounded gap; no universal threshold.

**Source**: required `id`, `title`, `authors`, `year`, `doi` (journal articles), `citation` (APA 7), `type` (`journal_article`/`book`/`chapter`/`conference`/`report`/`thesis`/`preprint`/`web`), `evidence_tier` (1-7), `quality_tier` (`tier_1`–`tier_4`), `relevance` (`core`/`supporting`/`peripheral`), `relevance_score` (1-10), `annotation`. Optional: `verified`; `retraction_check` (deprecated legacy attestation, not a result; use `bibliographic_integrity_signals[].retraction_status` v1.1); `semantic_scholar_id`.

**Optional**: `prisma_counts` `{identified, screened, eligible, included}` (systematic review).

## Schema 3: Synthesis Report

**Producer**: `deep-research/synthesis_agent`. **Consumer**: `deep-research/report_compiler_agent` | `academic-paper/argument_builder_agent`.

**Required**: `themes` (3-7, NOT per-source summaries), `research_gaps`, `key_debates`, `methodology_recommendations`, `theoretical_implications`, `consensus_areas`. **Theme**: `name`, `description`, `supporting_sources`, `contradicting_sources`, `strength` (`strong` 5+ / `moderate` 3-4 / `emerging` 1-2). **Debate**: `position_a`, `position_b`, `sources_a`, `sources_b`, `evidence_balance`.

## Schema 4: Paper Draft

**Producer**: `academic-paper/draft_writer_agent`. **Consumer**: `academic-pipeline/integrity_verification_agent` | `academic-paper-reviewer/*`.

**Required**: `title`; `abstract` `{english, chinese}` (chinese only if bilingual); `authors` (CRediT); `keywords` `{en, zh_tw}` (counts: [`abstract_writing_guide.md`](../academic-paper/references/abstract_writing_guide.md) regime table, #862); `sections`; `references`; `total_word_count` (excl. references); `citation_format` (`APA7`/`Chicago`/`MLA`/`IEEE`/`Vancouver`); `structure_type` (`IMRaD`/`literature_review`/`theoretical`/`case_study`/`policy_brief`/`conference`).

**Optional**: `output_language_pair` (#862; initially only `zh-tw-en`; registry [`output_language_pair.md`](output_language_pair.md)). Omission = legacy state (keys/headings/shape exact, key omitted); out-of-registry or non-string/`null` fails visibly naming the registry, never a silent fallback.

**Section**: `heading`, `level` (1-4), `content`, `word_count`, `citation_count`, `argument_strength` (`compelling`/`strong`/`adequate`/`weak`). **Reference**: `id`, `full_citation`, `doi`, `cited_in_sections`. **Author**: `name`, `affiliation`, `email` (corresponding only), `credit_roles`, `corresponding`.

## Schema 5: Integrity Report

**Producer**: `academic-pipeline/integrity_verification_agent`. **Consumer**: `academic-pipeline/pipeline_orchestrator_agent` | `academic-paper/draft_writer_agent`.

**Required**: `verdict` (`PASS`/`PASS_WITH_CONDITIONS`/`FAIL`); `mode` (`pre-review`/`final-check`); `phases`; `overall_issues` `{SERIOUS, MEDIUM, MINOR}`; `citation_integrity_score`, `fabrication_risk_score` (0.0-1.0); `timestamp` (ISO 8601).

**Phases**: `A_references {checked, passed, failed, issues[]}`, `B_citation_context {sampled, verified, issues[]}`, `C_data {claims_checked, verified, issues[]}`, `D_originality {checked, issues[]}`, `E_claims {checked, verified, distortions[], claim_registry_coverage, evidence_rows, evidence_source_dir, claim_strength_drift_findings}` (shapes: field-tables detail file). `claim_registry_coverage`: `{status: completed|not_run|invalid, registry_schema_version, report_path, report_sha256, draft_raw_sha256, registry_raw_sha256, candidate_unregistered_count, semantic_extraction_coverage: "not_machine_detectable"}`. `evidence_source_dir` (#933) is `null` when no row is source-bound. `claim_strength_drift_findings`: `{schema_version, artifact_path, artifact_sha256}`.

**Phase E gates** (Schema 5 detail file): current producers MUST populate `claim_registry_coverage` (`completed` only after replay-validation vs exact draft/registry hashes; `not_run`/`invalid`/missing/stale/replay failure = `E1-COVERAGE-UNRESOLVED`, checkpoint closed, never zero candidates; historical absence = legacy/unknown); always emit `evidence_rows` (`[]` if none; omission = contract failure; pre-#656 legacy only under `--allow-legacy-absence`); emit the drift companion even when E6 is skipped; `ADV-E6-*` rows need the disposition sidecar before advancing; no producer emits `criterion_trajectory`.

**Severity**: `SERIOUS`/`MEDIUM` block, MUST fix; `MINOR` advisory.

## Schema 6: Review Report

**Producer**: `academic-paper-reviewer/editorial_synthesizer_agent`. **Consumer**: `academic-pipeline/pipeline_orchestrator_agent` | `academic-paper/draft_writer_agent`.

**Required**: `editorial_decision` (`Accept`/`Minor Revision`/`Major Revision`/`Reject`); `reviewer_reports`; `consensus` (`CONSENSUS-4`/`CONSENSUS-3`/`SPLIT`/`DA-CRITICAL`); `revision_roadmap` (`revision-roadmap/1.1`; valid `1.0` readable, cannot carry `CORROBORATED`/`SINGLE-REVIEWER`); `calibration_status` (const `NOT_CALIBRATED`; `PROFILE_MEASURED` reserved pending a hash-bound profile contract + validator).

**Optional**: `confidence_score` (legacy/read-only; never for ranking/weighting/calibration/decisions); `review_panel_provenance` (REQUIRED for `reviewer_full`, omitted otherwise; [`carrier schema`](contracts/reviewer/review_panel_provenance_carrier.schema.json); valid only after digest verification + replay, invalid = closed `reason` + six `unknown` axes, no path/digest; never reconstruct from prose/routing); `judge_record` (#539/#740, Stage 3'; absent = pre-#539). (Schema 6/7 detail file).

**ReviewerReport**: `reviewer_id` (`EIC`/`R1`/`R2`/`R3`/`DA`), `role`, `criterion_judgements` (each criterion once; narrative `EXCEEDS`/`MEETS`/`PARTLY_MEETS`/`DOES_NOT_MEET`/`NOT_ASSESSED` or sprint `block`/`warn`/`pass`/`not_assessed` copied exactly; never translate scales or total/weight/average/map to a decision), `strengths` (Strength `{description, evidence_anchor}`; bare string = legacy), `weaknesses`, `questions`, `coverage_receipt` (REQUIRED when `strengths`/`weaknesses` is EMPTY), `reviewer_confidence` (1-5; never weights/excludes/resolves), `dimension_scores` (legacy/read-only).

**Weakness**: `description`; `severity` (`critical`/`major`/`minor`, canonical #574 A3; DA `OBSERVATION` never enters `weaknesses[]`; transport, never re-derive); `type` (`methodology`/`theory`/`evidence`/`writing`/`structure`/`ethics`); `evidence_anchor` (typed; `quote` ≤ 25 words for `text`, `absence_scope`+`check_performed` for `absence`; absent = legacy); `confidence` (1-5; never changes counts/severity/decision/arbitration); `competence_basis`.

## Schema 7: Revision Roadmap

**Producer**: `academic-paper-reviewer/editorial_synthesizer_agent`. **Consumer**: `academic-paper/draft_writer_agent` | `academic-pipeline/pipeline_orchestrator_agent`.

Core MUST validate against [`contracts/revision/revision_roadmap.schema.json`](contracts/revision/revision_roadmap.schema.json); emit `revision-roadmap/1.1`, accept valid `1.0` unchanged (#1100); binds exact base draft + block manifest, `items[]` in source-traceability order, no author decision/user view. Items separate transported `severity`; `obligation_class` (`must_fix`/`should_fix`/`consider`); typed `cost_scope` (never hours/deadline); closed `consequence` code + target; exact `proposed_targets[]`. Unless `source_kind` (`question`/`editorial`) applies, transported metadata is conditionally required (`severity`, `severity_source`, `evidence_anchor`, `confidence`, `competence_basis`, `confidence_source`, `corroborating_sources`); with `source_kind` those fields are forbidden. `source_refs[]` is the order key; `R<n>` is a transport reference, never a rank; legacy `priority`/`type`/`deadline_suggestion` rejected.

Author choices, claim surfaces, integrity corrections, and the bundle are hash-bound sidecars ([`author_adjudication`](contracts/revision/author_adjudication.schema.json), [`claim_surface_manifest`](contracts/revision/claim_surface_manifest.schema.json), [`integrity_correction_authorization`](contracts/revision/integrity_correction_authorization.schema.json), [`revision_evidence_bundle`](contracts/revision/revision_evidence_bundle.schema.json); detail file). No choice inferred; `display_order` presentation-only; bundle = byte-exact replay.

## Schema 8: Response to Reviewers

**Producer**: `academic-paper/draft_writer_agent` (revision). **Consumer**: `academic-paper-reviewer/editorial_synthesizer_agent` (re-review).

**Required**: `revision_round`, `items`, `summary` `{resolved, limitations, unresolvable, disagreed}`, `word_count_delta`, `new_references_added`, `summary_of_changes`, `new_content_highlight`.

**ResponseItem**: `roadmap_item_id`, `reviewer_comment` (quoted), `author_response`, `change_location`, `change_block_ids` (optional #390; **orchestrator-populated from the apply report, never by the writer**; absent = pre-patch/full re-emission, valid), `status` (`RESOLVED`/`DELIBERATE_LIMITATION`/`UNRESOLVABLE`/`REVIEWER_DISAGREE`), `decline_justification` (required for last three; cite evidence).

## Schema 9: Material Passport

Accompanies every artifact between stages. #673 fields are not Schema 9 fields.

**Review-target authority (#683/#684):** `ReviewTargetContext`, Target Criteria Brief, and `ReviewCriteriaBindingManifest` are separate artifacts, not passport fields; the manifest is the single pointer/receipt authority per `target_review_id` (name its reference; never copy/reconstruct its criteria/hashes/digest/conflict groups/receipts). Receipt consumers: `formative_planning`, `internal_evaluator`, `external_panel` (`EIC`, `R1`, `R2`, `R3`, `DA`); Phase 1 manuscript-blind; changed target/profile = new non-comparable id; no fabricated receipts; criteria-aware Critical/Major findings use `constructive-review-findings/1.0` (conformance only).

**Required**: `origin_skill`, `origin_mode`, `origin_date`, `verification_status` (`VERIFIED`/`UNVERIFIED`/`STALE`), `version_label`.

**Optional**: `integrity_pass_date`; `content_hash`; `upstream_dependencies`; `repro_lock` (required v3.3.5+, `null` = opt-out, omitted key fails lint); `compliance_history` (append-only); `reset_boundary` (`boundary`/`resume`); `inquiry_ledger_ref` (#743; mismatch = `LEDGER-BINDING-BROKEN`); `literature_corpus` (user adapters, not ARS); `audit_artifact` (only `persisted`); `slr_lineage` (absence = `false`); `experiment_intake_declaration` (#260, `declared_by: scholar`; **fail-closed**: only proven `repro_lock.ars_version < 3.12.0` is `legacy_unknown`; absent/`legacy_unknown` = FAIL; literature-only declares `no_experiments_declared`); `experiment_provenance` (#260, frozen ids, `planned_vs_executed[]`/`negative_results[]`/`known_limitations[]`, gated 2.5/4.5); `experiment_alignment_results` (#260, integrity agent at gate); `standing_constraints` (#927); `excluded_sources` (#936).

## Schema 10: Style Profile

**Producer**: `academic-paper/agents/intake_agent` Step 10. **Consumer**: `academic-paper/agents/draft_writer_agent`, `deep-research/agents/report_compiler_agent` (via Schema 9).

**Required**: `calibration_source`, `sample_count` (min 1, recommended 3+), `sentence_length` `{mean, stddev, rhythm_pattern}`, `paragraph_length` `{mean_sentences, variation}`, `vocabulary_preferences` `{hedging_words, transition_words, preferred_verbs, formality}`, `citation_style` `{narrative_ratio, parenthetical_ratio, density, placement}`, `modifier_style` (`minimal`/`moderate`/`elaborate`), `register_shifts` `[{section_name, assertiveness_level}]`. **Optional**: `conflicts_with_discipline`, `partial_profile` (<3 samples), `language_mismatch`. **Priority**: 1 discipline (HARD), 2 journal (STRONG), 3 author style (SOFT, non-conflicting).

## Schema 11: R&R Traceability Matrix

Maps every reviewer concern through the revision cycle (via Schema 9). Producers: first-round reviewer (concern fields); revision_coach Step 3.5 (`commitment_extracted`); revision execution + re-review (execution fields); re-review (`verified`/`status`/`quality_assessment`).

**Sidecar (#576/#670):** contract 1.1 ([`traceability.schema.json`](contracts/re_review/traceability.schema.json)); `verified`/`status` derive from `final_verdict` (`FULLY_ADDRESSED → YES`, `PARTIALLY_ADDRESSED → PARTIAL`, `NOT_ADDRESSED → NO`, `MADE_WORSE → NO`, `CANNOT_VERIFY → CANNOT_VERIFY`). **Cross-model (#539):** `must_fix` rows ALWAYS carry `cross_model_status`; `should_fix`/`consider` omit both cross-model fields; neither on `must_fix` = legacy pre-#539.

**Required**: `concern_id`, `obligation_class` (`MUST_FIX`/`SHOULD_FIX`/`CONSIDER`), `author_triage`, `authorized_targets`, `claim_strength_authorizations` (exact sidecar copies), `original_comment`, `authors_claim`, `revision_location`, `verified` (`YES`/`PARTIAL`/`NO`/`CANNOT_VERIFY`), `status`, `quality_assessment`. **Optional**: `author_reason` (required exactly for `wont_address`/`not_on_point`), `reviewer_source`, `residual_action` (single concern-level forward-looking string), `commitment_extracted` (extraction + nested lifecycle fields, #268; rationale required iff non-`fulfilled`; `[]` valid).

**Validation**: every Schema 7 item appears; `authors_claim` non-empty for `must_fix` (§11 `"—"` fill + markers; verdict from `final_verdict`); author fields are exact sidecar copies (declined = reason, no authority; display order never changes rows/`R<n>`); missing rationale on a non-`fulfilled` commitment = `COMMITMENT_GAP` advisory; legacy parallel arrays normalize only after an equal-length check, never auto-zipped.

## Schema 12: Compliance Report (v3.4.0+)

**Source of truth:** [`shared/compliance_report.schema.json`](compliance_report.schema.json). Emitted at Stage 2.5/4.5 or pre-finalize; appended to `compliance_history[]` (append-only; FAIL + retry preserved).

**Fields**: `mode`, `stage` (`"2.5"`/`"4.5"`), `prisma_trAIce` (`null` unless systematic review), `prisma_trAIce.protocol_maturity` (optional #95; currently `foundational_proposal`, Holst 2025; omittable pre-#95), `raise.mode` (`full`/`principles_only`), `raise.principles` (4 keys, `pass`/`warn`/`fail`), `raise.roles` (8 keys, `full` only), `overall_decision`, `user_override` (rationale required), `upstream_sync_status`.

## Validation Rules

1. **Required field check**: verify all non-optional fields before proceeding
2. **Type check**: declared types and enum sets
3. **Cross-reference check**: Synthesis Source IDs ∈ Bibliography; Response IDs match the Roadmap
4. **Version tracking**: every artifact carries a Material Passport; version labels increase monotonically
5. **Failure on missing**: `HANDOFF_INCOMPLETE` + missing fields; never proceed partial
6. **Producer validation**: validate output BEFORE handoff
7. **Consumer validation**: validate on receipt; request re-generation on violations. #672: exact byte replay of the preregistration sidecar + companion; absence/substitution/repaired digest/changed companion = `HANDOFF_INCOMPLETE`, never an inferred unavailable receipt
8. **Integrity gating**: Schema-5-passed artifacts get passport `"VERIFIED"` + `integrity_pass_date`
9. **Staleness**: upstream change marks downstream passports `"STALE"`
10. **Passport freshness**: integrity results STALE at 24 hours or older; re-verify
11. **Stage 2.5 never skipped by passport**: always runs before Stage 3 (Stage 4+ entries use 4.5), regardless of passport status or skip request. A prior report attaches as context only when VERIFIED, < 24h old, and `version_label` matches; it informs, never replaces, the rerun
12. **Stage 4.5 never skipped by passport**: full Mode 2 verification

## `data_access_level` (v3.3.2+)

Every `WORKFLOW.md` declares `metadata.data_access_level`: `raw`/`redacted`/`verified_only` (declarative only). Enforced by `scripts/check_data_access_level.py` (#756; register new skills at their *dirtiest* legitimate input).

## `task_type` (v3.3.2+)

Every `WORKFLOW.md` declares `metadata.task_type`: `outcome-gradable`/`open-ended` (all ARS skills: `open-ended`; no third value). Enforced by `scripts/check_task_type.py`; see [`ground_truth_isolation_pattern.md`](ground_truth_isolation_pattern.md).

## v3.3.5 additions

- `benchmark_report.schema.json` + [`benchmark_report_pattern.md`](benchmark_report_pattern.md) — benchmark comparisons (human baseline + independence required).
- `repro_lock` (Schema 9) + [`artifact_reproducibility_pattern.md`](artifact_reproducibility_pattern.md) — lockfile, NOT a replay guarantee.

## Detail Files

- `~/workspace/custom-skills/research-workflows-lite/handoff_schemas_field_tables_detail.md` — full field tables (1-5, 8, 9, 10). Open with `muse.read` to produce/validate.
- `~/workspace/custom-skills/research-workflows-lite/handoff_schemas_examples_detail.md` — worked examples (1, 2, 3, 8, 9, 10). Open with `muse.read` for an example.
- `~/workspace/custom-skills/research-workflows-lite/handoff_schema5_phase_e_detail.md` — Phase E coverage/rows/E6/trajectory. Open with `muse.read` for Phase E work.
- `~/workspace/custom-skills/research-workflows-lite/handoff_schema6_7_review_revision_detail.md` — provenance, judge record, roadmap, sidecars, bundle. Open with `muse.read` for revision work.
- `~/workspace/custom-skills/research-workflows-lite/handoff_schema9_passport_extensions_detail.md` — passport extensions (#660/#672/#743/#260). Open with `muse.read` for those fields.
- `~/workspace/custom-skills/research-workflows-lite/handoff_schema11_12_traceability_compliance_detail.md` — commitment lifecycle, replay, legacy normalization, compliance sourcing. Open with `muse.read` for Matrix/Compliance.
