# Handoff schemas detail: Schema 6 review provenance and Schema 7 revision contracts

Detail for `ars/shared/handoff_schemas.md` Schemas 6 and 7. Open when emitting or validating review-panel provenance, a judge record, reviewer/weakness objects, the revision-roadmap machine family, author/integrity-correction sidecars, claim surfaces, or the Revision-Evidence Bundle. This file carries the full contract text; the main document carries the field-level core.

## Schema 6: Review Report (academic-paper-reviewer -> pipeline)

**Producer**: `academic-paper-reviewer/editorial_synthesizer_agent`
**Consumer**: `academic-pipeline/pipeline_orchestrator_agent` | `academic-paper/draft_writer_agent`

### Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `editorial_decision` | enum | `"Accept"` / `"Minor Revision"` / `"Major Revision"` / `"Reject"` |
| `reviewer_reports` | list[ReviewerReport] | Individual review reports |
| `consensus` | enum | `"CONSENSUS-4"` / `"CONSENSUS-3"` / `"SPLIT"` / `"DA-CRITICAL"` |
| `revision_roadmap` | object | Non-ranking immutable roadmap core; current machine form is `revision-roadmap/1.1`; a `revision-roadmap/1.0` roadmap stays readable and cannot carry `CORROBORATED` or `SINGLE-REVIEWER` (#1100) |
| `calibration_status` | const | Current Schema 6 producer emits `NOT_CALIBRATED`. `PROFILE_MEASURED` is reserved until a closed, hash-bound empirical-profile contract and replay validator can prove an exact target/topology match; a profile name or prose claim cannot upgrade this field. |

### Optional Fields

| Field | Type | Description |
|-------|------|-------------|
| `confidence_score` | integer | *(legacy/read-only)* Historical 0-100 editorial-confidence field. Current producers do not emit it; consumers cannot use it for ranking, weighting, calibration, or decision derivation. |
| `review_panel_provenance` | closed union | REQUIRED for current `reviewer_full` output; every other closed mode omits it. The exact machine contract is [`contracts/reviewer/review_panel_provenance_carrier.schema.json`](ars/shared/contracts/reviewer/review_panel_provenance_carrier.schema.json). Valid form: `{schema_version: "review-panel-provenance-carrier/1.0", status: "valid", review_mode: "reviewer_full", artifact_path, artifact_sha256, normalized_manifest_sha256, execution_topology_sha256, fresh_context_scope: "within_panel_attempt_only", axes}` only after exact raw-byte digest verification and deterministic replay. Invalid form: `{schema_version: "review-panel-provenance-carrier/1.0", status: "invalid", review_mode: "reviewer_full", reason: "absent"|"unreachable"|"digest_mismatch"|"schema_invalid"|"replay_invalid", fresh_context_scope: "within_panel_attempt_only", axes: {all six fields: "unknown"}}`; it carries no path or digest that could look verified. `scripts/review_panel_provenance.py validate-schema6` enforces required presence for `reviewer_full`, omission for the other closed modes, raw artifact digest, artifact replay, and both embedded digests. No other members are admitted. `fresh_context` never claims freshness across attempts. Never reconstruct either form from letter prose, persona labels, or intended routing. |
| `judge_record` | object | #539/#740 judge transparency: `{verification_judge, round1_panel_provenance, cross_model_pass: "ran"|"partial"|"not_configured"|"failed", cross_model_items_judged?: int, cross_model_items_total?: int (required when partial), cross_model_id?, failure_reason?, prompt_rubric_surfaces, reviewer_configuration?, evidence_seen, judging_budget_note, precommitment_hash?, routing_status?, apply_chain_witness?}`. Current `round1_panel_provenance` copies the closed Schema 6 carrier including its schema/mode/scope fields: a replay-valid reference plus raw `artifact_sha256`, `normalized_manifest_sha256`, `execution_topology_sha256`, and six axes, or an invalid state with reason `absent|unreachable|digest_mismatch|schema_invalid|replay_invalid` and six unknown axes. It never reconstructs seat identity from letter prose. Legacy strings remain read-only input. `cross_model_pass` is one typed execution fact, not a binary independence claim. `reviewer_configuration` (optional, #574/#576 pre-work) records yardstick continuity: `"round1_cards_reused"` or the verbatim `[YARDSTICK-REGENERATED: <original|revised> manuscript — <reason>]` marker per `re_review_mode_protocol.md` § Yardstick Continuity; absent = pre-yardstick-continuity report. Three #576 optional fields (absent = pre-#576 report): `precommitment_hash` (sha256 of the Phase-1 pre-commitment artifact the verdicts were committed against — the judge's fixed reference); `routing_status` (`oneOf`: the three CONSTANTS `"card_mapped"` / `"[ROUTING-DEGRADED: cards unparsable]"` / `"[ROUTING-DEGRADED: no round-1 cards]"` + one PATTERN for the parameterized unmapped-labels form `[ROUTING-DEGRADED: unmapped labels — <payload>]` per the §10 payload grammar — the payload is accountability content, never collapsed to a bare enum; `reviewer_configuration` is untouched and keeps its own two values); `apply_chain_witness` (current #576 1.1: `"pass"` / `"fail"` / `"not_run_no_reports"`; archived 1.0 alone retains `"first_link_not_run"`). Emitted by re-review (Stage 3'); absent = pre-#539 report. External motivation: Ren et al. arXiv:2607.13104 §8.1.2. |

### ReviewerReport Object

| Field | Type | Description |
|-------|------|-------------|
| `reviewer_id` | string | Reviewer identifier (e.g., `EIC`, `R1`, `R2`, `R3`, `DA`) |
| `role` | string | Reviewer role description |
| `criterion_judgements` | list[CriterionJudgement] | Current evidence-anchored judgements. Each applicable criterion appears once with `{criterion_id, criterion_source, judgement_scale, judgement, evidence_anchors, rationale, uncertainty_or_scope_limit, decision_bearing, decision_bearing_reason}`. Narrative reports use `judgement_scale: narrative` with `EXCEEDS` / `MEETS` / `PARTLY_MEETS` / `DOES_NOT_MEET` / `NOT_ASSESSED`. Sprint-contract reports use `judgement_scale: sprint_contract` and copy the contract's `block` / `warn` / `pass` / `not_assessed` value and criterion source exactly. Producers never translate between the two scales. The list is never totaled, weighted, averaged, or mechanically mapped to a decision. |
| `strengths` | list[string \| Strength] | Paper strengths identified. Current-format cards emit Strength objects `{description: string, evidence_anchor: object}` — the same typed-anchor shape as Weakness, since A2's every-finding rule covers both polarities (#574 A2; a section-level locator suffices for a strength). A bare string = legacy card (consumers treat it as description-only). |
| `weaknesses` | list[Weakness] | Paper weaknesses identified |
| `questions` | list[string] | Questions for the authors |
| `coverage_receipt` | object | *(conditional, #574 A1)* REQUIRED when `strengths` or `weaknesses` is EMPTY: `{covers: "strengths" \| "weaknesses" \| "both", rows: [{dimension: string, checked: string, basis: string}]}` — preserves the reviewer's Coverage Receipt so consumers can distinguish a reviewed-empty list from a thin or truncated review. Absent with empty lists = legacy/invalid current-format card |
| `reviewer_confidence` | integer | *(optional, #574 A3)* The reviewer's report-level Confidence Score, 1-5 (template § Confidence Score) — self-reported uncertainty/scope metadata and the legacy-card fallback source when a weakness lacks per-finding `confidence` (`[CONFIDENCE-SOURCE: report-level]`). It never weights, excludes, or resolves a finding. |
| `dimension_scores` | object | *(legacy/read-only)* Historical field name and sprint-contract compatibility input. Current narrative-review producers do not emit it. If a current sprint-contract adapter carries categorical `block` / `warn` / `pass` / `not_assessed` values under this legacy name, consumers may transport them but never interpret them as numbers. Historical numeric values cannot feed current synthesis, trajectory, or calibration. |

### Weakness Object

| Field | Type | Description |
|-------|------|-------------|
| `description` | string | What the weakness is |
| `severity` | enum | `critical` / `major` / `minor` — the CANONICAL single source for finding severity across the reviewer stack (#574 A3). Reviewer cards and templates carry it explicitly per finding (title-case `Critical`/`Major`/`Minor` on prose surfaces maps to this enum; the DA's `OBSERVATION` category is a non-defect channel that never enters `weaknesses[]`). Consumers transport it, never re-derive it; a legacy card without per-finding tags is marked `[SEVERITY-SOURCE: letter-fallback]` by the synthesizer. |
| `type` | enum | `methodology` / `theory` / `evidence` / `writing` / `structure` / `ethics` |
| `evidence_anchor` | object | *(optional, #574 A2)* Typed anchor: `{anchor_type: "text" \| "table" \| "figure" \| "equation" \| "dataset" \| "absence", locator: string, quote: string, absence_scope: string, check_performed: string}`. Conditional members: `quote` (≤ 25 words) is REQUIRED when `anchor_type = "text"`; `absence_scope` and `check_performed` are REQUIRED when `anchor_type = "absence"`; all three are omitted for other types. Critical/major weaknesses are expected to carry an adequate, applicable anchor; absent field = legacy card. |
| `confidence` | integer | *(optional, #574 A3)* Per-finding self-reported uncertainty/scope confidence 1-5 from the reporting reviewer. Absent = legacy card; consumers may display the report-level fallback with `[CONFIDENCE-SOURCE: report-level]`, but neither value may change consensus counts, severity, decision bearing, or arbitration. |
| `competence_basis` | string | *(optional, #574 A3)* One-phrase basis for `confidence` (e.g. `"core expertise: psychometrics"`, `"adjacent field: applying general standards"`). |

---

## Schema 7: Revision Roadmap (reviewer -> academic-paper revision)

**Producer**: `academic-paper-reviewer/editorial_synthesizer_agent`
**Consumer**: `academic-paper/draft_writer_agent` | `academic-pipeline/pipeline_orchestrator_agent`

### Current machine family (#670)

The immutable reviewer-owned core MUST validate against
[`contracts/revision/revision_roadmap.schema.json`](ars/shared/contracts/revision/revision_roadmap.schema.json).
Producers emit `schema_version: revision-roadmap/1.1`; consumers also accept a
valid `revision-roadmap/1.0` roadmap and keep it unchanged (#1100). It binds the exact base draft and
block manifest, carries recomputable counts, and keeps `items[]` in deterministic
source-traceability order. It contains no author decision and no user view.

Every item separates:

- transported reviewer `severity`;
- editorial `obligation_class: must_fix | should_fix | consider`;
- typed `cost_scope` (sentence/section/re-analysis/new-data/other surface, never
  hours or a deadline);
- a closed bounded `consequence` code plus typed target; and
- exact `proposed_targets[]` block/operation scopes.

Transported finding metadata remains a distinct current-contract surface.
Unless `source_kind` marks a question/editorial item with no driving finding,
the roadmap schema conditionally requires the driving finding's severity,
anchor, confidence, and competence basis.

| Field | Type | Description |
|-------|------|-------------|
| `severity` | enum | *(optional, #574 A3)* Transported Schema 6 finding severity (`critical`/`major`/`minor`) of the driving sub-claim; conditionally required when `source_kind` is absent |
| `severity_source` | string | *(optional, #574 A3)* Fallback provenance for `severity` — the verbatim tag, e.g. `[SEVERITY-SOURCE: letter-fallback]`; absent means the per-finding seat tag was direct |
| `evidence_anchor` | object | *(optional, #574 A2)* The driving finding's typed anchor — same shape as the Schema 6 Weakness `evidence_anchor`; conditionally required when `source_kind` is absent |
| `confidence` | integer | *(optional, #574 A3)* The driving finding's per-finding confidence 1-5; conditionally required when `source_kind` is absent |
| `competence_basis` | string | *(optional, #574 A3)* One-phrase basis for the transported confidence; conditionally required when `source_kind` is absent |
| `confidence_source` | string | *(optional, #574 A3)* Fallback provenance for `confidence` — the verbatim tag, e.g. `[CONFIDENCE-SOURCE: report-level]` |
| `corroborating_sources` | list[object] | *(optional, #574 A2/A3)* Remaining corroborating findings with their own reviewer, severity, anchor, confidence, basis, and fallback provenance; nothing is dropped or merged |
| `source_kind` | enum | *(optional, #574 A3)* `question` / `editorial`; when present, all transported finding fields are forbidden because no driving finding exists |

`source_refs[]` are the mechanical order key. `R<n>` is derived from that
immutable order filtered to `must_fix`; it is a transport reference, never a
rank. Current artifacts reject legacy `priority`, `type`, and
`deadline_suggestion` fields. Historical artifacts remain historical and are
not silently upgraded.

### Author-owned sidecar

Explicit author choices live separately in
[`contracts/revision/author_adjudication.schema.json`](ars/shared/contracts/revision/author_adjudication.schema.json).
The deterministic builder consumes only
[`contracts/revision/author_adjudication_input.schema.json`](ars/shared/contracts/revision/author_adjudication_input.schema.json)
plus the exact roadmap/base/claim-surface artifacts. It records one
`author_triage: will_address | wont_address | not_on_point` per item, decline
reasons, exact authorized targets, exact registered-claim replacements, and
exact declined-overlap collateral authority. No choice is inferred.

`display_order` is a full presentation-only permutation. It never changes the
roadmap array, `R<n>`, patch authority, or re-review arithmetic.

Registered claim surfaces use
[`contracts/revision/claim_surface_manifest.schema.json`](ars/shared/contracts/revision/claim_surface_manifest.schema.json).
Every surface binds an exact `(scoped_manifest_id, claim_id)`, raw UTF-8 span,
block, original text/hash, and current rung. The protected `original_text` must
equal the referenced ClaimIntent `claim_text` byte-for-byte; pairing a valid
claim id with unrelated prose is invalid. A normal accepted edit grants no
claim-strength move; an exact author authorization is additionally required.

### Integrity-correction author sidecar

`integrity-correction-list/1.0` carries proposal-only `proposed_targets`; it is
never write authority. The author input contains one `authorize` or
`stop_without_write` decision per issue and the exact `revision_patch_sha256`
the author approved. The deterministic builder copies that digest and adds
only exact base/list/round bindings in
[`contracts/revision/integrity_correction_authorization.schema.json`](ars/shared/contracts/revision/integrity_correction_authorization.schema.json).
Apply requires both `--integrity-issue-list` and
`--integrity-authorization`; a changed `new_text`, stopped issue, scope
widening, missing decision, or producer-computed replacement digest fails
before writing.

### Revision-Evidence Bundle

The complete continuous chain MUST validate against
[`contracts/revision/revision_evidence_bundle.schema.json`](ars/shared/contracts/revision/revision_evidence_bundle.schema.json).
It begins from an exact integrity-PASS draft and carries every review write,
all-declined no-op, or integrity-correction round through the exact final draft.
Current review writes use patch format 1.1 and apply-report format 1.3;
integrity rounds additionally carry the exact author patch-authorization
sidecar.
Consumers must hash-load every named artifact, rerun the current pure patch
validator/splicer for each write round, and require byte-exact replay output to
equal the carried post draft; matching reported hashes alone are insufficient.
