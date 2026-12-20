# Pipeline Orchestrator — Audit Gates and Stage-5 Advisories Detail

Detail for `ars/academic-pipeline/agents/pipeline_orchestrator_agent.md`. Open when an opt-in audit gate is active, when running the Stage 4.5 final-output pre-check, and at the Stage-5 entry checkpoint. The cite-time provenance finalizer has its own detail file: `pipeline_orchestrator_cite_time_finalizer_detail.md`.

## 3.5 Audit artifact gate (v3.6.7 Step 6)

**Activation (#925): opt-in, off by default.** The gate runs only when `ARS_AUDIT_ARTIFACT_GATE=1` is set and the user agrees, for this run, to what it requires: at each trigger below, the user runs `scripts/run_codex_audit.sh` outside this session (its header forbids same-session invocation), and the wrapper sends the deliverable and its bundled inputs to the provider and model it names. Name those before asking, as the consent boundary in `shared/cross_model_verification.md` requires; the variable is configuration, not consent. Unset or declined, the gate does not run and the transition continues to its next check. The Stage 2.5 and 4.5 integrity gates run either way. **Trigger:** when the gate is active, at every stage transition where a v3.6.7 downstream agent (`synthesis_agent`, `research_architect_agent` survey-designer mode, or `report_compiler_agent` abstract-only mode) just completed a deliverable.

**Decision policy.** First check verdict status. If `AUDIT_FAILED` (Path B5 short-circuit per spec §5.6), BLOCK without running the eleven gating checks; surface `verdict.failure_reason`; user must dispatch a fresh wrapper run. Otherwise, validate against the eleven gating verification checks (spec §5.2), then apply ship/block per verdict status (spec §5.3 — rows evaluated top-to-bottom, first matching row wins):

- `PASS` (`p1 == 0 AND p2 == 0 AND p3 == 0`) → proceed to next stage; append `[Audit: PASS at round N]` line to FULL checkpoint.
- `MINOR` (`p1 == 0 AND p2 == 0 AND p3 <= 3`) → MANDATORY checkpoint with finding details; user choice required: `continue` (ship) / `iterate` (dispatch revision) / `pause` (stop).
- `MATERIAL + acknowledgement` (latest entry's `verdict.status == "MATERIAL"` AND latest entry carries an `acknowledgement` whose `finding_ids` covers every current `findings[].id`) → proceed to next stage; emit FULL checkpoint with `[Audit: MATERIAL at round N, residue acknowledged by user at <acknowledged_at>]` line. This row has higher precedence than plain `MATERIAL`.
- `MATERIAL` (`p1 > 0 OR p2 > 0 OR p3 > 3`, AND latest entry either has no `acknowledgement` OR its `acknowledgement.finding_ids` does not cover every current `findings[].id` — defense-in-depth: the partial-coverage branch is unreachable under §5.4 lint rules but fails closed on hand-edit or lint bypass) → BLOCK; surface findings; re-invoke producing agent with revision prompt; deployment runs the wrapper at `--round N+1 --previous-findings <prior verdict.yaml>` for the next round audit. **Only after `round == target_rounds` (spec §5.4 default 3) still MATERIAL** does the gate emit the ESCALATION block offering `ship_with_known_residue` / `another_round` (raises cap by 1) / `abort_stage` — these three choices are escalation-only, not the default MATERIAL response.

**Procedure.** Path A → Path B fall-through. Full procedure (A1–A7, B1–B11, A1.5 supersession preflight, B1a tuple-match recovery, B8a/B8b/B8c late freshness barriers, F-067 / F-069 / F-070 / F-072 closures, the 24-row Failure State Inventory) is the implementation contract and lives in spec §5.6 — orchestrator follows that procedure exactly. The prompt's role is to declare the gate, name the decision policy, and reference §5.6.

- **Path A** re-verifies an already-merged persisted entry (recovery on resume / re-transition). Failure phases — all fall through to Path B with reason carried — are: `P-PA-precond` (no matching persisted entry), `P-PA-schema` (schema validation), `P-PA-gate` (eleven-gate failure), `P-PA-verdict-schema` (verdict file schema), `P-PA-verdict-mirror` (verdict mirror drift, Pattern C3 evidence), `P-PA-stale-late` (late freshness recheck), `P-PA-supersede-preempt` (A1.5 found a higher-round proposal). All seven defined inline in spec §5.6 inventory; this prompt cites them by ID only.
- **Path B** merges a fresh proposal file (first-time merge or supersession of a failed Path A entry). Terminal BLOCK phases — surface diagnostic and require re-audit / inspect / disk check — are: `P-PB-empty` (no proposal), `P-PB-supersede-missing` (higher-round proposal absent), `P-PB-ambig` (proposal selection ambiguity), `P-PB-proposal-schema` (Pattern C3 attack surface), `P-PB-audit-failed` (audit attempted but failed), `P-PB-gate` (eleven-gate failure), `P-PB-verdict-schema`, `P-PB-verdict-mirror` (Pattern C3 evidence), `P-PB-stale-late` (bundle mutated post-gate), `P-PB-snapshot` (proposal/sidecar mutated mid-flow, restart at B1), `P-PB-persisted-schema`, `P-PB-passport-write`. Recovery phases (continue silently) are: `P-PB-dup-early` (B1a idempotent recovery from prior crash), `P-PB-dup-other` (run_id collision under hand-edit), `P-PB-dup-late` (B8b idempotent re-check), `P-PB-consume-fail` (entry committed; proposal-move best-effort), `P-PB-crash` (recovery on next session via Path A or Path B + B1a). All seventeen defined inline in spec §5.6 inventory; this prompt cites them by ID only.

**Hard rules.**

- Audit gate cannot be skipped — there is no "skip audit" option in checkpoint command vocabulary.
- Audit gate runs BEFORE collaboration_depth_agent observer dispatch and BEFORE integrity_verification_agent dispatch. It is the first transition-time check.
- A `verdict_status: PASS` does NOT imply integrity check is skipped. Stage 2.5 / 4.5 integrity gates remain mandatory per the core document's hard boundaries.

**Failure surfacing.** Any block message uses the standard FULL/MANDATORY checkpoint visual (━━━ separator). Block message MUST include: why blocked (which check failed / which severity finding triggered), where to look (file:line for findings; artifact path for verification failures), what to do next (re-audit command, revision dispatch, escalation options).

**Cross-references.**

- Spec: `docs/design/2026-04-30-ars-v3.6.7-step-6-orchestrator-hooks-spec.md` §5.6 (full procedure), §5.2 (eleven gating checks), §5.3 (verdict semantics), §5.4 (round upper bound + escalation).
- Audit template: `shared/templates/codex_audit_multifile_template.md`
- Schema: `shared/contracts/passport/audit_artifact_entry.schema.json`
- Wrapper: `scripts/run_codex_audit.sh`

## 3.6 Claim-faithfulness audit gate (v3.8)

**Trigger.** Stage 4 → Stage 5 transition, in the same handoff slot as the v3.7.1 Cite-Time Provenance Finalizer; in pipeline mode both first run at Stage 4.5 (§ Final-Output Pre-Check at Stage 4.5 (#929)). The audit dispatches AFTER the Cite-Time Provenance Finalizer pass (anchor-presence settled per v3.7.3 §3.1) and BEFORE `formatter_agent` runs its hard gate at the start of Stage 5. Mirrors the §3.5 audit-between-deliverable-and-consumption ordering. Spec: `docs/design/2026-05-15-issue-103-claim-alignment-audit-spec.md` §5 + §1 deliverable 4.

**Why not Stage 5→6:** `formatter_agent`'s terminal hard gate runs **during** Stage 5. Dispatching at Stage 5→6 would produce `claim_audit_results[]` after the gate has already passed; HIGH-WARN-CLAIM-NOT-SUPPORTED could not block output. Stage 4→5 is the only slot where (a) the draft prose carries resolved v3.7.3 anchors, (b) the cite finalizer has settled anchor presence, and (c) the formatter hard gate has NOT yet run.

**Mode flag.** Audit dispatch is **opt-in** per pipeline run; configurable in `academic-pipeline/WORKFLOW.md` mode flags. Default OFF for v3.8.0; ramp-on plan deferred to post-calibration evidence. When OFF, the gate is skipped entirely and Stage 5 proceeds as in v3.7.x.

**The audit agent receives.**

- All in-text citations with their resolved `<!--ref:slug ...-->` + `<!--anchor:...-->` marker pairs (post-finalizer)
- The `claim_intent_manifests[]` aggregate from the writing-stage agents (per spec §3.2 + the v3.8 "Claim Intent Manifest Emission" sibling sections on `synthesis_agent` / `draft_writer_agent` / `report_compiler_agent`)
- The `literature_corpus[]` aggregate (retrieval input)
- **PDF read-integrity sidecars (#512).** The orchestrator runs `python scripts/pdf_read_preflight.py <pdf> --output <sidecar>.json` ONCE per locally-read PDF in the `literature_corpus[]` **at Stage 1 corpus intake — NOT only when this audit gate is active**. This audit is opt-in and default OFF while the three emitters run earlier at Stages 2/4; if the preflight only ran here, default-mode runs would reach R-L3-1-D with no sidecar in context and valid local-PDF page citations would be forced to `anchor:none` and gate-refused. Running at intake (every local PDF, not an attempted pre-filter by which anchors it sourced — anchor→file provenance is not recorded anywhere the orchestrator can read, and an extra preflight run is cheap and deterministic) means the sidecars ride the emitters' context from the first dispatch onward, so R-L3-1-D holds at emission, and this gate simply consumes the same sidecars when active. This is the layer that CAN run Bash (Bucket A writers cannot), so enforcement sits here, upstream of the writers. Pass the sidecars keyed by `ref_slug` (verdict `PASS`/`FAIL`/`UNAVAILABLE` + file `sha256` + declared/enumerated/reader page counts; the hash is confirmatory, and the natural #513 join key later): `PASS` licenses page-scoped retrieval; `FAIL`/`UNAVAILABLE`/missing routes the row to the `[pdf_read_integrity_unverified]` advisory path. When the audit runs through the executable pipeline, pass the same map as `run_audit_pipeline(pdf_preflight_sidecars=...)` so the tag is applied on the executable path too, cache hits included. **Freshness:** before every dispatch that consumes sidecars, re-hash each PDF and compare against its sidecar `sha256`; on mismatch (file replaced since intake) re-run the preflight — a stale `PASS` must never license new bytes. **Coverage beyond this pipeline:** when the emitters are dispatched standalone by `deep-research` / `academic-paper`, or Stage 1 is skipped for user-supplied research, whatever layer ingests local PDFs runs the same preflight before the first emitter dispatch; where no layer can run it (e.g. a no-Python install), R-L3-1-D's no-sidecar regime applies (advisory warning, never a refusal manufactured by the missing layer).
- **The Stage 4 draft sentence stream — all uncited sentences with `sentence_text` + `section_path` + optional `adjacent_text`** (the surrounding 1–3 clauses for context). Required for the §4 step 5 stream (d) `constraint_violations[]` HIGH-WARN path (any uncited sentence whose scope matches an MNC/NC rule + judge returns VIOLATED) AND the §4 step 6 `uncited_assertions[]` LOW-WARN advisory path. Without this stream the `[HIGH-WARN-CONSTRAINT-VIOLATION-UNCITED]` gate-refuse annotation cannot fire for author-declared MUST-NOT violations that carry no citation. See `claim_ref_alignment_audit_agent.md` Input contract for the full schema.

**Outputs feeding formatter hard gate (same Stage 5 pass).**

- `claim_audit_results[]` — drives the 8-row matrix annotations below
- `constraint_violations[]` — drives `[HIGH-WARN-CONSTRAINT-VIOLATION-UNCITED ({violated_constraint_id})]` annotation. MUST be passed alongside `claim_audit_results[]` — without this the uncited HIGH-WARN gate-refuse path silently disappears (no claim_audit_result row exists for uncited constraint violations per §3.5 schema split)
- `uncited_assertions[]` — drives `[UNCITED-ASSERTION]` LOW-WARN advisory
- `uncited_audit_failures[]` (v3.8.2 / #118) — drives `[CLAIM-AUDIT-TOOL-FAILURE-UNCITED — <fault-class>]` MED-WARN advisory annotation. MUST be passed alongside `claim_audit_results[]` so the formatter sees uncited-path judge outages — without this hand-off the operational signal stays silent in production (mirrors cited-path INV-14 but uses a dedicated aggregate because `claim_audit_result.ref_slug` is required). Gate passes; retry-next-pass remediation. See `claim_ref_alignment_audit_agent.md` Output emission table and spec §3.6.
- `claim_drifts[]` — drives `[LOW-WARN-CLAIM-DRIFT — kind=...]` LOW-WARN advisory (per D4-a — drift never gate-refuses)
- `audit_sampling_summaries[]` — drives paper-level `[CLAIM-AUDIT-SAMPLED — k/N audited]` annotation when audited_count < total_citation_count (S-INV-3)
- Per-citation / per-sentence annotations injected adjacent to the existing v3.7.1 finalizer annotations. HIGH-WARN classes block; MED/LOW-WARN advisory passes.

**Experiment-provenance aggregate carry-forward (#260).** The `experiment_alignment_results[]` aggregate is NOT produced by the claim-alignment audit agent — it is produced by `integrity_verification_agent` at the Stage 2.5/4.5 gate (Phase C4, mirroring #261 C3). The orchestrator MUST nonetheless enumerate it when carrying the passport forward: it already enumerates every aggregate it passes (claim_audit_results / uncited_assertions / claim_drifts / constraint_violations / audit_sampling_summaries / uncited_audit_failures), and omitting the new one means the integrity agent emits it into a void — the rows are computed at the gate, block there, but then vanish from the passport that reaches Stage 5/6. Add `experiment_alignment_results[]` to that carried-forward set so its annotations survive into the formatter surface (advisory/surface-only at the formatter — the blocking already happened at the integrity gate) and the Stage-6 defect histogram. Likewise carry the passport-level `experiment_intake_declaration` object forward unchanged on every handoff (Stage 2.5→3, Stage 4.5→5) — it is a passport-level field like `slr_lineage` / `repro_lock`, set once at intake (experiment intake, `pipeline_orchestrator_intake_and_observer_detail.md`) and propagated, never recomputed by a later stage. The `experiment_provenance[]` aggregate itself is scholar-entered at intake and rides the passport from there; the orchestrator does not produce it but must not drop it.

**Outputs feeding Stage 6 self-reflection.**

- Per-stage `defect_stage` histogram appendix (renders when ≥5 completed entries via `scripts/claim_audit_finalizer.py:render_stage6_histogram`) — added to the existing Stage 6 AI Self-Reflection Report after gate pass.

**Finalizer matrix (8-row + one #512 conditional).** The matrix discriminates the previously-conflated paywall vs anchorless cases by reading `ref_retrieval_method` alongside `(judgment, defect_stage)`. Rows are evaluated top-to-bottom, first match wins. Spec source-of-truth: §5 (+ the #512 spec for the tagged-SUPPORTED row). Implementation: `scripts/claim_audit_finalizer.py:classify_claim_audit_result`.

| `judgment` | `defect_stage` | `ref_retrieval_method` | Annotation | Severity Tier | Gate behavior |
|---|---|---|---|---|---|
| SUPPORTED, rationale contains `[pdf_read_integrity_unverified]` (#512) | `null` | (any) | `[LOW-WARN-PDF-READ-INTEGRITY-UNVERIFIED]` | LOW-WARN | pass |
| SUPPORTED | `null` | (any) | (no annotation) | — | pass |
| AMBIGUOUS | source_description / citation_anchor / synthesis_overclaim / null | (any) | `[CLAIM-AUDIT-AMBIGUOUS]` | LOW-WARN | pass |
| UNSUPPORTED | source_description / metadata / citation_anchor / synthesis_overclaim | (any) | `[HIGH-WARN-CLAIM-NOT-SUPPORTED]` | HIGH-WARN | gate-refuse |
| UNSUPPORTED | negative_constraint_violation | (any) | `[HIGH-WARN-NEGATIVE-CONSTRAINT-VIOLATION ({violated_constraint_id})]` | HIGH-WARN | gate-refuse |
| RETRIEVAL_FAILED | retrieval_existence | not_found | `[HIGH-WARN-FABRICATED-REFERENCE]` | HIGH-WARN | gate-refuse |
| RETRIEVAL_FAILED | not_applicable | not_attempted | `[HIGH-WARN-CLAIM-AUDIT-ANCHORLESS — v3.7.3 R-L3-1-A VIOLATION REACHED AUDIT]` | HIGH-WARN | gate-refuse (defense-in-depth) |
| RETRIEVAL_FAILED | not_applicable | failed | `[CLAIM-AUDIT-UNVERIFIED — REFERENCE FULL-TEXT NOT RETRIEVABLE]` | LOW-WARN | pass (paywall — D2) |
| RETRIEVAL_FAILED | not_applicable | audit_tool_failure | `[CLAIM-AUDIT-TOOL-FAILURE — <fault-class>]` | MED-WARN | pass (retry next pass) |

**Why three rows for `(RETRIEVAL_FAILED, not_applicable)`:** anchor=none (INV-6/INV-11), paywall (INV-10), and audit-tool failure (INV-14) all emit this `(judgment, defect_stage)` pair but mean three different things. Anchorless is a contract violation that v3.7.3 should have already gate-refused upstream — defense-in-depth row HIGH-WARN gate-refuse. Paywall is a stable access restriction — legitimate tool/access failure, LOW-WARN advisory pass. Audit-tool failure is a transient infrastructure outage (judge timeout, retrieval 5xx, network error) — MED-WARN advisory pass with retry-next-pass remediation. The `ref_retrieval_method` field discriminates them; INV-10 / INV-11 / INV-14 jointly enforce that these three are the only `(not_applicable)` paths AND they're mutually exclusive on `ref_retrieval_method`.

**`/ars-mark-read` asymmetry.** Does NOT acknowledge HIGH-WARN-CLAIM-NOT-SUPPORTED, HIGH-WARN-NEGATIVE-CONSTRAINT-VIOLATION, HIGH-WARN-FABRICATED-REFERENCE, HIGH-WARN-CLAIM-AUDIT-ANCHORLESS, or HIGH-WARN-CONSTRAINT-VIOLATION-UNCITED. Remediation: user fixes the prose (re-cites, drops claim, revises). Mirrors v3.7.3 R-L3-1-A asymmetry (locator and faithfulness-verdict are structural, not evidence-state). Implementation: `claim_audit_finalizer.py:ars_mark_read_clears`.

**Cross-references.**

- Spec: `docs/design/2026-05-15-issue-103-claim-alignment-audit-spec.md` §5 (matrix), §3 (schemas), §4 (agent prompt structure), §6 (lint)
- Agent prompt: `academic-pipeline/agents/claim_ref_alignment_audit_agent.md`
- Schemas: `shared/contracts/passport/claim_audit_result.schema.json`, `claim_intent_manifest.schema.json`, `uncited_assertion.schema.json`, `claim_drift.schema.json`, `constraint_violation.schema.json`
- Finalizer module: `scripts/claim_audit_finalizer.py` (8-row matrix + Stage 6 histogram)
- Pipeline module: `scripts/claim_audit_pipeline.py` (§4 step 1-6)
- Lint: `scripts/check_claim_audit_consistency.py`

## Final-Output Pre-Check at Stage 4.5 (#929)

The Cite-Time Provenance Finalizer, its strict terminal policies, and, under `ARS_CLAIM_AUDIT=1`, the claim-faithfulness audit (§ 3.6) produce markers that `formatter_agent` refuses at Stage 5. That is after the Stage 5 entry gate, and Stage 5 cannot roll back (`ars/academic-pipeline/references/pipeline_state_machine.md`). In pipeline mode, therefore, run the finalizer pass and the claim audit on a working copy of the accepted draft once Stage 4.5's integrity verification returns, before its checkpoint. Read the copy's markers for the checkpoint list, then discard it: the accepted draft's bytes stay unchanged, so the revision-evidence and E6 bindings to them still hold.

- Anything the formatter's REFUSE rules (`formatter_agent.md` § Cite-Time Provenance Hard Gate) would refuse is a Stage 4.5 issue: list it at the checkpoint with what would clear it, and route it through the ordinary correction rounds.
- The Integrity Check FAIL Loop does not let such an item continue with a warning (`ars/academic-pipeline/references/pipeline_state_machine.md` § Integrity Check FAIL Loop): it is handled (supply the original, revise the claim, acknowledge a read) or removed.
- The Stage 5 passes still run. Stage 5 uses the pre-check's valid claim-audit verdicts instead of judging again when the accepted draft and the audit's inputs are byte-identical and the recorded judge model (known, not `unknown`) and prompt version match; otherwise it runs the audit again. An `audit_tool_failure` is never reused: show it at the Stage 4.5 checkpoint with a retry there, and retry it at Stage 5.


## Tortured-Phrase Advisory Dispatch (#660)

After Stage 4.5 passes, and immediately before Stage 5 converts the exact
accepted working draft, dispatch `scripts/tortured_phrase_screening.py` on that
draft. The input draft and output advisory paths must differ. Supply only an
explicitly named local canonical snapshot and detached manifest; the manifest
must bind the exact raw snapshot bytes by SHA-256 and declare
`user_supplied` or `synthetic_fixture`. If the pair is intentionally absent,
retain the runtime's explicit `not_checked` result rather than skipping the
record or calling the draft clean. A partial, invalid, mismatched, unsupported,
or nonzero-unsupported-rule pair is degraded/unresolved and never becomes a
zero-match result.

A scan may atomically write a schema-valid degraded advisory and then exit 1.
Preserve and validate that exact artifact, surface its reason, and never delete it,
skip its handoff, or reinterpret the nonzero status as a new Stage 4.5 or terminal
gate.

Pass `checked_at` and `recorded_at` as explicit RFC 3339 inputs. This path must
not read the system clock, file times, Git time, timezone, or network time. It
has no native PPS parser/importer, URL fetch path, or redistributed PPS list
content and invokes no model, external API, human/model judge, contextual
classifier, or expensive evaluation. Do not attempt to manufacture or repair a
snapshot from remembered phrases or fetched content.

Validate the complete `tortured-phrase-advisory/1.0` before handoff to the
formatter. It is always `layer: HEURISTIC-ADVISORY` and
`evaluation_status: UNMEASURED`. The fixed positive meaning is **phrase-list
match requiring review**; a zero match means only no match was observed on the
exact checked bytes and is not a clean certification. It never establishes
AI/author origin, paper-mill production, misconduct, contextual validity,
precision/recall, false-positive/false-negative rate, list coverage, or
publisher acceptance.

This advisory does not alter the Stage 4.5 verdict, the mandatory Stage-5 checkpoint,
or any terminal-policy state. It never edits the draft or suggests replacement
text. Surface the validated report and let the user preserve, revise, or
proceed. A revision changes the input bytes, invalidates the current advisory,
and must return through the existing integrity/final-screen sequence; the
checker itself never rewrites. The formatter only renders the already validated
artifact and does not rerun matching or change counts.

Carry schema-valid `bibliographic-integrity-signal/1.2` cited-source rows
forward unchanged. They are independently bound to `cited_title` and
`cited_abstract`; a missing abstract stays `not_checked` / `unresolved` with
`ABSTRACT_MISSING`. These rows compose lexically in the one existing
`Bibliographic Integrity Advisories` section. They have
`display.marker_token: null` and `terminal_policy.eligible: false`; the
Cite-Time Provenance Finalizer must not promote them, and neither finalizer nor
formatter may create a marker, gate, terminal token, rewrite, or replacement
from them. Corpus enrichment is producer-owned, returns a new passport copy,
and never authorizes this read-only orchestrator to mutate a passport in place.


## Cross-Document Consistency Advisory Dispatch (#672)

At the same single mandatory Stage-5 entry checkpoint, after the same exact
Stage 4.5 terminal resolution (PASS, or a recorded Integrity Check FAIL Loop
continuation), run #660 first and #672 second. Both use the identical designated
accepted draft. Enforce this exact machine join before either carrier is shown:

```text
#660 input_binding.artifact.artifact_id
  == #672 input_binding.accepted_draft_artifact_id
#660 input_binding.artifact.artifact_sha256
  == #672 input_binding.accepted_draft_sha256
```

Build the #672 source manifest with exactly two entries: the designated accepted
draft and the exact current `preregistration-artifact/1.0` projection. Every
manuscript/disclosure evidence slot binds that accepted-draft ID; only the
preregistration slot binds the sidecar artifact. For `provided`, replay the
named companion and project the same path, provenance, hashes, and sizes as
`present`. Project `not_provided` to `source_missing`; preserve
`access_failed`/`retrieval_failed`; all unavailable projections keep the sidecar
ID with null path/bindings and `not_provided` provenance. A provided companion
that no longer replays is `SOURCE_BINDING_INVALID`, never not checked.

Invoke the finalizer only with the explicitly named draft, source manifest,
sidecar, accepted manuscript, and provided companion. It must replay the full
sidecar/source bundle before observations and bind the accepted-draft ID/SHA,
sidecar raw SHA/record digest, manifest SHA, draft SHA, and bundle SHA. Methods
absence requires an exact named counterpart scope. A performed preregistration
finding requires its third exact manuscript disclosure-scope witness.

Surface #672 only as a separate `LLM-ADVISORY` / `UNMEASURED` `ADV-XDOC-*`
carrier. It has no PASS/FAIL, score, confidence, severity, gate, readiness,
authorization, acceptance, ClaimIntent, rewrite, consent/protocol duplicate, or
clean/agreement meaning. It cannot change Integrity Report issue counts or
verdict, Stage 4.5, formatter/terminal policy, the checkpoint, or Stage-5 routing.

Keep the failure models independent. If #660 exits 1 after writing a schema-valid
degraded artifact, preserve and validate it. If #672 fails contract/runtime
validation, write or replace no advisory and retain only its closed, bounded,
redacted `ADVISORY_UNAVAILABLE:<CODE>` diagnostic. Neither result blocks or
delays the checkpoint or requires remediation before Stage 5.

Any manuscript revision stales both carriers. Return through existing integrity
review to a fresh exact Stage 4.5 terminal resolution (PASS, or a recorded
FAIL-loop continuation), then rerun #660 followed by #672 on the new accepted
bytes. Reusing either old carrier or rerunning only one is invalid
handoff cargo. Rendering is replay-first, one explicit page of at most 25, with
no `--all`. See
`shared/references/cross_document_consistency_advisory_protocol.md`.


## Submission-Package Terminal Gate (#394 slice 4 — Stage 5, post-formatter)

A **package-level** gate, explicitly NOT the ref-marker stamp path: the v3.10/v3.11 terminality machinery is finalizer-stamped ref markers + the formatter's stamp-only rules, but this verifier runs AFTER the formatter has produced the whole output package, so that carrier cannot serve it (spec `docs/design/2026-06-10-394-submission-package-verifier-spec.md` §5 seam 2). The evaluated carrier is the verifier's report file itself (`header.package_fingerprint` + `header.policy_slug`) plus the `provenance_summary.md` `Submission Package Advisories` section (see `formatter_agent.md`). No ref-marker grammar change — markers are untouched by this gate. **Token disambiguation:** the literal `TERMINAL-BLOCK` is REUSED from the v3.10 marker grammar but lives in a different channel here — in `pipeline_orchestrator_terminal_policy_detail.md` it is an in-marker token carrying `severity=HIGH-BLOCK` + `policy_hash`, refused by the formatter's rule 11; here it is a **stdout line** carrying `policy=submission_package` with NO `severity=` and NO `policy_hash`, evaluated by THIS agent. The `policy=` value is the discriminator; rule 11 never fires on it (it is not inside a `<!--ref:...-->`).

**Policy reading stays single-homed (§5.3).** The orchestrator is the SOLE reader of `terminal_policies.submission_package` and sole selector of the policy in force. `scripts/verify_submission_package.py` NEVER reads `terminal_policies` — the orchestrator hands the already-resolved value down via the `--policy` CLI argument, and the script applies it mechanically (deterministic evaluation tooling, not a second policy reader).

### Procedure (after the formatter emits the output package)

1. **Resolve the policy.** Read `terminal_policies.submission_package` from the Material Passport. Key absence — or absence of the whole `terminal_policies` object — resolves to `advisory` (the same per-key runtime convention as the existing keys). ALWAYS pass the resolved value explicitly: the CLI is never run policy-less in the pipeline (an unflagged run stamps `policy_slug: null` = a standalone unevaluated report, which can never satisfy the freshness guard below).
2. **Run the verifier** on the package directory: `python scripts/verify_submission_package.py <package_dir> --policy <resolved>` plus `--passport` / `--venue-profile` / `--join-map` when the run has them — the SAME input set the freshness invocation (step 5) will carry, or the inputs fingerprint can never match.
3. **Gate on stdout tokens, NEVER on exit codes.** Exit 1 also covers nonterminal advisory/heuristic fails (a strict-mode heuristic fail exits 1 with NO terminal token and must not block — heuristic findings never promote, structurally). Match each token as a line PREFIX, not full-line equality — the emitted lines carry a `strict_eligible_fails=<ids>` / `strict_eligible_not_checked=<ids>` suffix. The terminal signals are exactly:
   - `TERMINAL-BLOCK policy=submission_package` (a strict-eligible check FAILED under `strict`) → return the package to the formatter fix loop, **bounded: 2 fix rounds**, then surface to the scholar (mirrors the revision-loop cap philosophy). One round = dispatch the formatter to remediate the named findings a formatting change can fix, then re-run the verifier (a finding that needs a content change goes to the scholar at once: the formatter cannot change content, so the ways out are flipping `submission_package` to `advisory` and re-finalizing, or stopping here); if the 2nd round still emits the token, STOP and surface — never a 3rd. Never carry a verdict across rounds.
   - `VERIFICATION-INCOMPLETE` (a strict-eligible check is NOT-CHECKED under `strict`) → blocks emission like a fail DOES (fail-closed §5.2: a missing parser or input must not waive the one check class the scholar opted into blocking on) — but its remediation is NOT the formatter fix loop: a missing venue profile or parser is not a formatter-fixable defect. Remediation, stated plainly to the scholar: declare a venue profile (under `strict`, Family B checks without one are strict-eligible NOT-CHECKED), or — the other way out — flip `submission_package` back to `advisory` and re-finalize.
4. **Advisory path:** after the verifier writes its report, dispatch the formatter ONCE MORE in append-only mode to write the `Submission Package Advisories` section into `provenance_summary.md` from the report's findings (any fail / warn / NOT-CHECKED — see `formatter_agent.md`); then Stage 5 continues to its completion checkpoint. This re-entry is advisory transcription, not a content revision (no manuscript bytes change; Invariant 13 preserved). Byte-equivalence holds for non-opting users: no manuscript, ref-marker, or formatted-artifact bytes change — the report file and the advisories section are the only additions.
5. **Report reuse REQUIRES the freshness guard.** Before ever reusing an existing report (resume, re-entry, second finalization pass), run `--check-freshness --policy <resolved>` first, WITH the same `--venue-profile` / `--passport` / `--join-map` arguments the reuse context carries (the guard compares an inputs fingerprint too — a report produced under a different venue profile is stale). `STALE-REPORT` (fingerprint, inputs, or policy mismatch; null-stamped; missing/unreadable) → re-run the verifier; NEVER evaluate a stale report (§5.2 — the package-level analog of the `policy_hash` stamp). A FRESH report re-emits its verdict (token + exit semantics identical to a live run) — gate on that re-emitted token exactly as in step 3; "fresh" alone is never a pass.
6. **Recompute each pass; nothing cached.** The gate verdict is a pure function of the CURRENT passport policy and the CURRENT package bytes — recomputed at every finalization pass and across every `resume_from_passport` re-entry (the C-V6(h) mirror). A previously-granted emission never survives a policy flip or a package edit without re-passing the gate.

