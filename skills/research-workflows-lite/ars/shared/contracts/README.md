# ARS Shared Contracts

Schema files for cross-skill contracts in `ars/shared/contracts/`: sprint contracts, Material Passport ports, evidence rows, revision authority, human-subjects contracts, advisories, review-target binding, and cross-model audit pipelines. This README is the map: each family below names its schemas and its runtime or checker, gives its spec or protocol where one exists, and states its boundary. Validation rules, CLI examples, and edge cases live in the detail files at the end.

Read a contract as three parts together: the schema, the named runtime/checker that enforces cross-field and replay rules the schema alone cannot, and the spec or protocol that states the boundary. Where a family is replay-validated, a self-consistent digest alone is never sufficient. Advisory families (`LLM-ADVISORY`, `HEURISTIC-ADVISORY`, `UNMEASURED`) never change a verdict, gate, readiness, or authorization. Paths are relative to `ars/shared/contracts/` unless they start with `shared/`, `scripts/`, or `docs/`, which are relative to `ars/`.

Schemas present on disk without a section here (for example under `activity/` and `submission/`, and additional `passport/` schemas) are not described in this README; do not infer their contracts from this file.

## Stage capability matrix (#745)

`capability/stage_capability_matrix.json` (`stage-capability-matrix/1.0`) is the single machine-readable source for per-stage mechanism status, deterministic conformance, behavioral-evidence provenance, transport limits, and the maximum claim evidence licenses. `docs/STAGE_CAPABILITY_MATRIX.md` is generated from it (`scripts/check_stage_capability_matrix.py --render`) and byte-pinned by the same lint. The matrix indexes evidence, it does not create it: a row licenses at most its `max_licensed_claim`. Status collapse rules, measured-row provenance, and `claim_anchors` are in the capability detail file.

## Sprint contracts (v3.6.2+)

Reviewer hard-gate orchestration templates. Schema: `shared/sprint_contract.schema.json` (Schema 13). Validator: `scripts/check_sprint_contract.py`. Spec: `docs/design/2026-04-23-ars-v3.6.2-sprint-contract-design.md`. Protocol: `academic-paper-reviewer/references/sprint_contract_protocol.md`.

Shipped templates: v3.6.2 reviewer family `reviewer/full.json` (panel 5, 5 dimensions, 4 failure conditions) and `reviewer/methodology_focus.json` (panel 2, 2 dimensions, 3 failure conditions); v3.6.6 generator-evaluator family `writer/full.json` (7 dimensions, 5 failure conditions, no `scoring_plan`) and `evaluator/full.json` (5 dimensions, 7 failure conditions, full `scoring_plan` + `disagreement_handling`). Dimension lists and Schema 13.1 branch rules are in the sprint detail file.

`reviewer_calibration` and `reviewer_guided` are in the schema enum without templates and run with no contract and no hard-gate. `reviewer_re_review` left the enum with #576 Spec B; re-review uses the `re_review/` family, and `mode: reviewer_re_review` no longer validates.

To add a template: add `shared/contracts/<domain>/<mode>.json`; run `python scripts/check_sprint_contract.py <path> --ars-version vX.Y.Z` expecting zero errors and zero soft warnings; if `expression` phrasing is new, update `sprint_contract_protocol.md` and the synthesizer recognised-pattern list in the same PR.

## Passport contracts (v3.6.4+)

Material Passport input ports in `passport/`:

- `literature_corpus_entry.schema.json` (v3.6.4) — Schema 9 `literature_corpus[]` entries from user-written adapters.
- `bibliographic_integrity_signal.schema.json` (#678/#651/#660) — v1.0 additive carrier, v1.1 retraction-status rows, v1.2 tortured-phrase profile; resolver `scripts/retraction_status.py`.
- `rejection_log.schema.json` (v3.6.4) — adapter companion logging entries excluded from the corpus.
- `reset_ledger_entry.schema.json` (v3.6.3) — `reset_boundary[]` entries for the opt-in reset protocol.
- `inquiry_ledger_ref.schema.json` (#743) — optional digest-bound pointer to the inquiry branch ledger; see Workflow profiles below.
- `standing_constraint_entry.schema.json` (#927) — `standing_constraints[]`: a run-wide constraint in the user's words. Tests: `scripts/test_standing_constraint_entry_schema.py`.
- `excluded_source_entry.schema.json` (#936) — `excluded_sources[]`: a `NOT_FOUND` reference kept off later writer dispatches. Tests: `scripts/test_excluded_source_entry_schema.py`.
- `audit_artifact_entry.schema.json` (v3.6.7 Step 6) — `audit_artifact[]`, one cross-model audit per deliverable, proposal/persisted via `oneOf`; invariants in `scripts/check_audit_artifact_consistency.py`.
- `version_records.schema.json` (Kong #258) — optional `phase2_investigation/version_records.yaml` sidecar for preprint → proceedings → journal families; `literature_corpus_entry` stays unmodified.
- `human_read_log.schema.json` (#513/#738) — user-owned `USER_ATTESTED_READ` ledger written by `scripts/ars_mark_read.py`. Declaration-only, not verified reading; missing/unknown scope stays `coverage_unknown`, never `ok`.
- `user_attested_read_resolution.schema.json` (#738) — closed output of `scripts/human_read_attestation_resolver.py`; only `covered` is `ok_eligible`. It is a transient routing decision, recomputed each finalizer pass, not a persisted receipt.

Disposition rules for the read-resolution output are in the sprint/passport detail file.

## Evidence rows, claim registry, review-panel provenance (#656, #737, #740)

`evidence/evidence_row.schema.json` (`evidence-row/1.0`) carries evidence shown at human-adjudication checkpoints, one row per `(claim_id, ref_slug, anchor)` in the Stage 2.5/4.5 Phase E report. States describe excerpt provenance only; they never change the Phase E verdict, severity, or PASS/FAIL, and viewing a row is not reading the source. Runtime: `scripts/evidence_rows.py` (standard library only). A positively identified pre-#656 report renders `LEGACY — EVIDENCE ROWS UNAVAILABLE` only with `--allow-legacy-absence`; missing shape alone is not legacy proof.

Extensions, each separately versioned: `evidence_row_v1_1` for `authority_profile_content_coverage` (#681), `evidence_row_v1_2` for `cross_document_consistency` (#672), and `evidence_row_v1_3` for `claim_standing_advisory` (#655). The 1.0 and 1.1 surfaces cannot be mixed in one render page. V1.3 rows are provenance-only and never carry a stance or verdict.

`evidence/claim_registry.schema.json` (#737) is the closed E1 population (exact draft hash, UTF-8 span, equal text per claim); `scripts/claim_registry_coverage.py` emits the replay-bound gap report. It always records `semantic_extraction_coverage: not_machine_detectable` and cannot certify that every claim was extracted; absence or stale bindings are unresolved, never zero-gap.

Review-panel provenance (#740) binds `reviewer_full` seat observations to the exact digest of `reviewer/full.json` and keeps six diversity/separation axes as separate `true`/`false`/`unknown` values; missing facts stay unknown. Builder and Schema 6 carrier rules: `scripts/review_panel_provenance.py`.

State definitions, decoding, caching, rendering, CLI forms, and rights defaults (`session_only`/`not_assessed` unless the user declares otherwise) are in the evidence-rows detail file.

## Workflow profiles and inquiry ledger (#742, #743)

`research_workflow/research_workflow_profile.schema.json` (`research-workflow-profile/1.0`) is the closed, manuscript-blind declaration of stage applicability and vocabulary. Omitted families resolve to `unresolved_fit`, never applicable. `research_workflow_profile_selection_receipt.schema.json` is the append-only selection chain; corrections append stale marks and never rewrite artifacts. The mandatory fallback `ars/shared/research_workflow_profiles/field_general.json` leaves every family unresolved except the field-general integrity gates, sets the live-branch budget to 3, and treats an empty authority list as “unknown; ask the user.” Runtime: `scripts/research_workflow_profile.py`. Usability and outcome claims remain `NOT_RUN`.

`research_workflow/inquiry_branch_ledger.schema.json` (`inquiry-branch-ledger/1.0`) is the opt-in event-source ledger for author branches and staleness. It is OFF unless `ARS_INQUIRY_LEDGER=1`, does not materialize before a second branch, and its evidence is `NOT_RUN`. Runtime: `scripts/inquiry_branch_ledger.py`. Replay, locking, and summary-moment rules are in the workflow detail file.

## Claim-standing candidate ledger (#655 Track A)

Offline substrate only: no discovery adapter, network or model call, stance classification, rendering, or pipeline hook, and it does not close #655. Schemas in `claim_standing/`: `query_plan` 1.0 and `query_plan_v1_1` (1.1 adds `retrieval_plus_stance` consent), `retrieval_input`, `candidate_ledger`, `transmission_ledger`, and `stance_record` (mandatory `STANCE CLASSIFICATION UNMEASURED` banner, no scalar credibility/confidence/trust field). Finalizer: `scripts/build_claim_standing_candidate_ledger.py`. Transmission checker: `scripts/check_claim_standing_transmissions.py`. Boundary: `shared/references/claim_standing_candidate_ledger_protocol.md`. Consent, export, text-predicate, and DOI rules are in the PDF/claim-standing detail file.

## PDF read-integrity (#512 follow-up)

`pdf/pdf_read_preflight.schema.json` accepts the legacy structural sidecar (tool 1.0.0) or the all-or-nothing opt-in content extension (1.1.0, `verdict_scope: STRUCTURE_ONLY`; `OCR_RECOMMENDED` never becomes a content claim). Worker and diagnostic schemas close the classifier stdout and the POSIX-only `0600` operator artifact. Runtime: `scripts/pdf_read_preflight.py`, `scripts/pdf_content_classifier_worker.py`. Spec: `docs/design/2026-08-13-512-pdf-content-classification-sandbox-spec.md`. Inode, staging, and fail-closed rules are in the PDF/claim-standing detail file.

## Revision authority and re-review (#670, #576)

The `revision/` family (roadmap 1.1, claim-surface manifest, author adjudication, integrity correction, evidence bundle, claim-strength drift) keeps reviewer proposals and author authority separate: an integrity issue list grants no write, and apply requires an author sidecar carrying the exact patch SHA-256. Patch format is 1.1 only; 1.0 is archived under `patch/legacy/v1_0/`. `scripts/revision_roadmap.py` builds and bundle-replays the family with no model, network, API, directory scan, or ambient clock; drift choices go through `scripts/claim_strength_drift_disposition.py`. Spec: `docs/design/2026-08-10-670-non-ranking-revision-roadmap-spec.md`.

`re_review/` is version 1.1 (`obligation_class`, hard-required drafts/roadmap/sidecar/bundle, author fields copied exactly into Schema 11); 1.0 is archived under `re_review/legacy/v1_0/` and mixed chains are invalid. Replay and single-use authority rules are in the revision detail file.

## Human-subjects family (#666–#669, #681)

Selection stays explicit and the #665 boundary holds throughout: nothing here grants authorization, readiness, acceptance, or a determination.

- Correspondence (#668): `human_subjects/committee_correspondence.schema.json` binds each confirmed comment to one concern while preserving the letter byte-for-byte. Checker: `scripts/check_committee_correspondence.py`.
- Authority (#666): `irb_context_record`, `authority_profile_registry`, and `resolved_authority_context` over exactly two axes (`review_ethics`, `data_protection`); overlays are additive, never a third axis. Resolver: `scripts/resolve_human_subjects_authority.py`.
- Packet manifest (#667): `submission_packet_inventory` and `submission_packet_manifest`, replay-bound to #666; the authority triplet is all-or-none. Builder: `scripts/build_submission_packet_manifest.py`.
- Pathway trace (#669): `review_pathway_trace_request` and `review_pathway_rule_trace`; unknown facts stay unresolved and a missing profile halts at `JURISDICTION_UNRESOLVED`. Builder: `scripts/build_review_pathway_rule_trace.py`.
- Content coverage (#681): `content_coverage_advisory` (`LLM-ADVISORY`, `UNMEASURED`) binds evaluator judgments to structured expectations via evidence-row 1.1 after exact #667 replay. Finalizer: `scripts/build_content_coverage_advisory.py`.

CLI forms, gate behavior, limits, protocols, and specs are in the human-subjects detail file.

## Advisories: tortured phrases and cross-document consistency (#660, #672)

Tortured-phrase screening (#660) is local, hash-bound, and advisory-only (`HEURISTIC-ADVISORY` / `UNMEASURED`): a match requires review and a zero match is not a clean certificate. Runtime: `scripts/tortured_phrase_screening.py`; no PPS importer, fetch option, redistributed PPS list, model, or network path. Spec: `docs/design/2026-08-10-660-tortured-phrase-screening-spec.md`.

Cross-document consistency (#672) is a replay-bound `LLM-ADVISORY` / `UNMEASURED` carrier over the accepted manuscript and optional preregistration sidecar (`passport/preregistration_artifact.schema.json`); only `scripts/build_cross_document_consistency_advisory.py` may build or update that sidecar. At Stage-5 entry #660 runs first and #672 second on the same artifact; neither changes routing, and any revision stales both. Protocol: `shared/references/cross_document_consistency_advisory_protocol.md`. Witness and failure rules are in the advisories detail file.

## Review target and criteria binding (#683, #684)

`review_target/` keeps target selection author-owned: `review_target_declaration`, `criteria_registry`, `review_criteria_source_receipt`, and `review_target_context`. Targets without an exact official profile remain unresolved; the shipped registry (`shared/review_criteria_registry.json`) is a bounded proving set, not a coverage claim. Resolver: `scripts/resolve_review_target_context.py`. Spec: `docs/design/2026-08-08-683-review-target-context-spec.md`.

The #684 binding layer (`review_criteria_binding_manifest`, `constructive_review_findings`) binds that context to formative, internal-evaluator, and five-seat panel consumers without copying criterion prose. Tool: `scripts/review_criteria_binding.py`. It is workflow-conformance authority only and never supplies severity, verdict, checkpoint, or triage. Protocol: `shared/references/review_criteria_consumer_protocol.md`. Registry contents, fixtures, and CLI forms are in the advisories detail file.

## Cross-model contracts

Sealed Promotion Bakeoff (#789): `cross_model/promotion_bakeoff_sealed_commitment.schema.json` (campaign id, probe-set SHA-256, fixed 30-row aggregate only) and `promotion_bakeoff_sealed_reveal.schema.json`. Checker: `scripts/check_promotion_bakeoff_preregistration.py`. It proves repository evidence only; gate eligibility also requires the public permalink, passing CI witness, and fleet-time bounds in the run report. Lifecycle: `ars/shared/cross_model_verification.md` § Promotion Bakeoff.

Codex citation transport (#630): `cross_model/codex_citation_request.schema.json` and `codex_citation_receipt.schema.json`, runtime `scripts/cross_model_codex_transport.py`. Scoped to Stage 2.5/4.5 citation-integrity calls only, not a general DA, reviewer, judgment, or handoff transport. Protocol: `shared/cross_model_verification.md`. Design: `docs/design/2026-08-11-630-codex-subscription-citation-transport-spec.md`.

Audit artifacts (v3.6.7 Step 6): `audit/audit_jsonl`, `audit/audit_sidecar`, and `audit/audit_verdict` pair with `passport/audit_artifact_entry` as the four-schema contract written by `scripts/run_codex_audit.sh` and checked by `scripts/check_audit_artifact_consistency.py`. Spec: `docs/design/2026-04-30-ars-v3.6.7-step-6-orchestrator-hooks-spec.md` §3.

## Detail Files

- `~/workspace/custom-skills/research-workflows-lite/contracts_capability_bakeoff_detail.md` — capability-matrix collapse/provenance/anchor rules and Bakeoff checker, grandfather, and receipt rules. Open with `muse.read` when changing capability claims or Bakeoff preregistration.
- `~/workspace/custom-skills/research-workflows-lite/contracts_workflow_profiles_ledger_detail.md` — profile canonicalization, selection-receipt corrections, runtime commands, and ledger replay/locking/summary rules. Open with `muse.read` when selecting or correcting a profile or using the inquiry ledger.
- `~/workspace/custom-skills/research-workflows-lite/contracts_pdf_claim_standing_detail.md` — PDF worker/diagnostic/inode rules and all claim-standing consent, transmission, stance, text-predicate, and export rules. Open with `muse.read` when changing PDF preflight or any #655 schema.
- `~/workspace/custom-skills/research-workflows-lite/contracts_sprint_passport_audit_detail.md` — sprint dimension lists and Schema 13.1 branches, passport read-resolution dispositions, Codex transport, and audit cross-file rules. Open with `muse.read` when changing a sprint template's dimensions, a passport schema, or an audit schema.
- `~/workspace/custom-skills/research-workflows-lite/contracts_evidence_rows_detail.md` — claim-registry grammar, review-panel carrier rules, and evidence-row states, decoding, caching, rendering, CLI, and rights rules. Open with `muse.read` when building, validating, or rendering evidence rows.
- `~/workspace/custom-skills/research-workflows-lite/contracts_revision_rereview_detail.md` — revision family bindings, patch authority, bundle replay, drift disposition, and re-review versioning. Open with `muse.read` when building or replaying a revision chain.
- `~/workspace/custom-skills/research-workflows-lite/contracts_human_subjects_detail.md` — human-subjects CLI forms, gate behavior, packet limits, pathway lint, and content-coverage rules with protocols and specs. Open with `muse.read` for any #666–#669 or #681 work.
- `~/workspace/custom-skills/research-workflows-lite/contracts_advisories_review_target_detail.md` — tortured-phrase runtime limits, cross-document witness rules, review-target registry/fixtures/CLI, and criteria binding. Open with `muse.read` when running #660/#672 or resolving a review target.
