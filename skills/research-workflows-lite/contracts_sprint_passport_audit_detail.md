# Contracts detail: sprint, passport, Codex transport, and audit artifacts

Detail for `ars/shared/contracts/README.md`. Open for sprint dimension lists and Schema 13.1 branches, passport dispositions, Codex citation transport, or audit artifact schemas.

## Codex subscription citation transport (#630)

- `cross_model/codex_citation_request.schema.json` — closed, bounded data-only request for one citation; no path or caller-authored prompt is representable.
- `cross_model/codex_citation_receipt.schema.json` — closed verdict plus exact app-server search-result bindings and a fixed containment receipt.

Runtime: `scripts/cross_model_codex_transport.py`. Protocol and limitations: `shared/cross_model_verification.md`. Frozen design: `docs/design/2026-08-11-630-codex-subscription-citation-transport-spec.md`. The adapter is scoped to Stage 2.5 / 4.5 citation-integrity calls and is not a general DA, reviewer, judgment, or handoff transport.

## Sprint contracts (v3.6.2+)

Schema, validator, spec, protocol, template counts, reserved modes, and the add-a-template steps are in the README sprint section. Below are the dimension lists and Schema 13.1 branch rules the README omits.

**v3.6.6 / suite v3.6.8 (generator-evaluator family)**:

- `writer/full.json` — single-agent writer, 7 dimensions (D1 section_completeness / D2 citation_density / D3 argument_blueprint_fidelity / D4 total_word_count / D5 per_section_word_count / D6 acknowledged_limitations / D7 register_consistency), 5 failure conditions (F1 / F4 / F2 / F3 / F0). No `scoring_plan` field.
- `evaluator/full.json` — single-agent evaluator, 5 dimensions (D1 originality / D2 methodological_rigor / D3 evidence_sufficiency / D4 argument_coherence / D5 writing_quality), 7 failure conditions (F1 / F2 / F3 / F6 / F4 / F5 / F0). Carries full `scoring_plan` + `disagreement_handling`.

Both writer + evaluator templates ship under Schema 13.1 (allOf branches 11/12 require `pre_commitment_artifacts` for `writer_full` and `disagreement_handling` for `evaluator_full`; branches 5/6 pin `failure_conditions[].action` to mode-specific enums; branches 8/9 pin F0 contains to the mode's accept variant). Orchestration block lives in `academic-paper/WORKFLOW.md` § "v3.6.6 Generator-Evaluator Contract Protocol" + the writer/evaluator agent files.

Re-review (#576 Spec B) is governed by the dedicated `re_review/` family — four schemas plus `scripts/check_re_review_synthesis.py` — not by a Schema 13 template.

## Passport contracts (v3.6.4+)

The README passport list names every schema with its one-line contract. Below are the facts that list omits.

- `passport/bibliographic_integrity_signal.schema.json` (#678/#651/#660) — the v1.2 profile includes resolver disagreement/reinstatement, judgment context, freshness, and opt-in finalizer policy eligibility. The separate `retraction_status_cache_v1` namespace and pure resolver live in `scripts/retraction_status.py`.
- `passport/audit_artifact_entry.schema.json` (v3.6.7 Step 6) — records one cross-model audit run per downstream-agent deliverable. Spec: `docs/design/2026-04-30-ars-v3.6.7-step-6-orchestrator-hooks-spec.md` §3.1-§3.2.
- `passport/version_records.schema.json` (Kong #258) — deliberately a sidecar: `literature_corpus_entry.schema.json` stays adapter-owned and unmodified.
- `passport/human_read_log.schema.json` (#513/#738) — ledger file `<passport-stem>_human_read_log.yaml`; new marks require scope, legacy scope absence stays compatible. Declaration-only: it is not verified reading or comprehension.
- `passport/user_attested_read_resolution.schema.json` (#738) — the closed output of `scripts/human_read_attestation_resolver.py`; only `state: covered` is `ok_eligible`, while absence, rescind, partial/unknown coverage, unresolved anchors, and invalid ledgers remain explicitly non-promoting. This output is a `transient_routing_decision`, not a persisted audit receipt: it carries no input digest and must be recomputed from the current ledger and exact anchor on each finalizer pass. Its closed `finalizer_disposition` keeps absent or rescinded marks as unacknowledged LOW-WARN, partial/unknown active marks as acknowledged-partial, anchor failures on the locator-precedence route, and invalid ledgers on a blocking route.

## Audit artifact contracts (v3.6.7 Step 6)

The `audit/` directory carries the three wrapper-emitted artifact schemas that pair with the passport-side `audit_artifact_entry.schema.json` above. Together they form the four-schema contract that `scripts/run_codex_audit.sh` (Phase 6.1) writes and the orchestrator agent reads at every per-agent audit gate.

- `audit/audit_jsonl.schema.json` — Layer 2 evidence: per-row schema for the codex CLI 0.125+ `--json` event stream (`thread.started` / `turn.started` / `item.completed` / `turn.completed` / `error`). One JSONL line per event row.
- `audit/audit_sidecar.schema.json` — Layer 3 evidence: runner / timing / process / stream / prompt metadata. Cross-file rules linking sidecar fields to JSONL events, on-disk files, and passport entries (B1-B7 in spec §3.7 family B) are enforced by `scripts/check_audit_artifact_consistency.py` (Phase 6.3), not by this schema alone.
- `audit/audit_verdict.schema.json` — verdict file shape (PASS / MINOR / MATERIAL / AUDIT_FAILED). The artifact orchestrator parses for ship/block decisions; cross-field consistency with `finding_counts` and `failure_reason` is lint-enforced per spec §3.7 A1 / A2 / A5 / A6.

Spec: `docs/design/2026-04-30-ars-v3.6.7-step-6-orchestrator-hooks-spec.md` §3.
