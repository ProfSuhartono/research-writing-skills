# Academic Pipeline — Opt-In Gates and Advisories Detail

Detail for `ars/academic-pipeline/WORKFLOW.md`. Open when a run sets any `ARS_*` flag below, resumes from a passport, or reaches the Stage 5 entry checkpoint where the #660 and #672 advisories run.

## Passport reset and resume (v3.6.3, opt-in)

`ARS_PASSPORT_RESET=1` promotes FULL and MANDATORY checkpoints to context-reset boundaries. Use `resume_from_passport=<hash>` in a fresh session to continue from the recorded stage. Full contract: `ars/academic-pipeline/references/passport_as_reset_boundary.md`, §"`resume_from_passport` mode contract".

Resume invocation:

```
resume_from_passport=<hash> [stage=<n>] [mode=<m>]
```

- Loads the Material Passport (Schema 9), locates the `kind: boundary` entry matching `<hash>`, and confirms it has no later `kind: resume` entry consuming it.
- If `pending_decision` is set, the decision prompt fires first to capture the user's branch choice for the audit ledger; the prompt is never skipped, even when the user supplies `stage=`.
- After the prompt (or immediately if no `pending_decision`), the next stage is determined by: (a) `stage=<n>` CLI override if provided, else (b) the matched option's `next_stage`, else (c) the `next` field recorded in the boundary entry. CLI `stage=`/`mode=` overrides win over option routing.
- **Gate (emit)**: `ARS_PASSPORT_RESET=1` must be set in the emitting session. Without the flag, no `kind: boundary` entries are written and there is nothing to resume from.
- **Gate (resume)**: No flag required. Any session can invoke `resume_from_passport=<hash>` against a passport that carries a valid boundary entry matching the hash.
- **Intent**: Invoke in a *fresh* Claude Code session. Resuming within the same session that emitted the boundary provides no token savings and may drop still-live in-session context.
- **Stage**: Any. Resumes at whatever stage the routing rules above determine.

## Audit Artifact Gate (#925, opt-in)

`ARS_AUDIT_ARTIFACT_GATE=1` enables the v3.6.7 Audit Artifact Gate: run `scripts/run_codex_audit.sh` outside the session at each transition after a `synthesis_agent`, `research_architect_agent` (survey-designer), or `report_compiler_agent` (abstract-only) deliverable; the wrapper sends that deliverable to an external model. The variable is configuration, not consent: the gate runs only after the user agrees for the run under the consent boundary in `ars/shared/cross_model_verification.md`. Off by default; the Stage 2.5 and 4.5 integrity gates run either way. See `ars/academic-pipeline/agents/pipeline_orchestrator_agent.md` § 3.5.

## Claim-faithfulness audit (v3.8, opt-in)

`ARS_CLAIM_AUDIT=1` enables the L3 claim-faithfulness audit gate at the Stage 4 → Stage 5 transition (in pipeline runs it first runs at Stage 4.5, so a finding can still be corrected; #929). When the flag is set, the orchestrator dispatches `claim_ref_alignment_audit_agent` after the v3.7.1 Cite-Time Provenance Finalizer and before `formatter_agent`'s hard gate. The audit emits `claim_audit_results[]` + `uncited_assertions[]` + `claim_drifts[]` + `constraint_violations[]` + `audit_sampling_summaries[]` aggregates per the 8-row matrix; HIGH-WARN classes gate-refuse output via the formatter REFUSE rules 6-10. Default OFF for v3.8.0 — ramp-on plan deferred to post-calibration evidence (spec §5 mode flag rationale). See `ars/academic-pipeline/agents/claim_ref_alignment_audit_agent.md` and the orchestrator §3.6 prose. Calibration protocol: `ars/academic-pipeline/references/claim_audit_calibration_protocol.md` (gold-set shape T-C3, threshold gates FNR<0.15 / FPR<0.10 T-C1, per-class FNR/FPR reporting T-C2; re-run via `PYTHONPATH=. python3 -m unittest scripts.test_claim_audit_calibration -v`).

## Inquiry Branch Ledger (#743 alpha, opt-in)

`ARS_INQUIRY_LEDGER=1` enables the bounded `inquiry-branch-ledger/1.0` memory surface. Unset or `0` emits no ledger artifact, pointer, prompt, or summary. Even when enabled, one linear branch does not materialize a ledger; the second recorded branch is the first lawful publication point.

The orchestrator owns the interaction surface and the deterministic runtime `scripts/inquiry_branch_ledger.py` owns validation, replay, append, profile-budget checks, pointer binding, and crash recovery. Replay receives the exact profile file for every ledger binding; it never substitutes a current fallback for missing historical bytes. AI facets enter `parked` and can become author-owned only through an explicit origin-bound adoption receipt. Reopening marks only author-recorded first-degree artifacts stale and never rewrites them.

Render the runtime's compact summary only at the Stage 1 design-freeze checkpoint, the Stage 2.5 and 4.5 MANDATORY checkpoints, or immediately after a recorded reopen-condition signal. With the flag off or at most one branch, omit the block completely. Every shown interaction offers `skip`, `off`, and reset-to-simple-path; these hide future surfaces without deleting the ledger. The summary is advisory state memory and never changes an integrity verdict or checkpoint requirement. Full protocol and crash semantics: `docs/design/2026-08-17-743-inquiry-branch-ledger-design.md`.

## Tortured-phrase advisory (#660)

After the exact Stage 4.5 pass and immediately before Stage 5 formatting, the orchestrator runs the deterministic #660 checker over the exact accepted working draft using an explicit user-supplied or synthetic-fixture snapshot and detached manifest bound to the raw snapshot SHA-256; omitted supply produces an explicit `not_checked` artifact. The path ships no native PPS content/importer/fetcher or redistributed phrase list and uses no live model, external API, human or model judge, or ambient clock; timestamps are explicit inputs. Its own-draft result is `HEURISTIC-ADVISORY` / `UNMEASURED`, never changes the Stage 4.5 PASS or Stage 5 gate, never rewrites prose, and must be re-run only after a revision has re-entered the existing integrity/screen sequence.

For the literature corpus, a non-in-place producer emits one current v1.2 advisory row per `cited_title` and `cited_abstract`; a missing abstract remains explicitly `not_checked` / `unresolved` with `ABSTRACT_MISSING`. Downstream consumers are read-only and compose every row into the one existing `Bibliographic Integrity Advisories` section. The advisory mints no marker, triggers no terminal policy, gate, finalizer promotion, ranking, citation rewrite, or replacement text, and supports no clean-draft, origin, papermill, contextual-validity, publisher-acceptance, or matcher-accuracy claim.

## Cross-document consistency advisory (#672)

The Stage-1 shell-capable dispatcher is the only consumer that may invoke `scripts/build_cross_document_consistency_advisory.py build-preregistration-artifact`. The non-shell research architect supplies only the caller declaration and named companion handle. The resulting exact sidecar and provided companion are replay-validated and carried byte-for-byte through every handoff. Omission, silent substitution, template replacement, or digest repair is invalid.

After the same exact Stage 4.5 PASS, the single mandatory Stage-5 entry checkpoint runs #660 first and #672 second. Both bind the identical accepted draft; #660 `input_binding.artifact.artifact_id/artifact_sha256` must equal #672 `input_binding.accepted_draft_artifact_id/accepted_draft_sha256`. They remain separate carriers with separate failure semantics: preserve a schema-valid #660 degraded artifact on exit 1; a #672 contract/runtime failure writes no artifact and records only bounded `ADVISORY_UNAVAILABLE:<CODE>`.

#672 is always `LLM-ADVISORY` / `UNMEASURED`. It has no score, pass/fail, gate, readiness, authorization, ClaimIntent, rewrite, consent/protocol duplicate, or clean/agreement meaning. It cannot change Stage 4.5, block or delay the existing checkpoint, or alter Stage-5 routing after user confirmation. A manuscript revision stales both advisories and must re-enter integrity before #660 and #672 rerun, in that order, against the new accepted bytes.

## Cross-run adjudication activity (#673, opt-in advisory side channel)

The state tracker section "Adjudication-activity metadata" is the single producer/state authority. Each run receives one stable explicit `run_id`. Structured handlers first durably apply their existing author-choice, compliance-override, explicit-request, or MANDATORY-checkpoint routing/state effect and only then best-effort append a data-minimized binding to the five-row `pending_adjudication_activity_bindings[]` inventory. A refused MANDATORY skip leaves state unchanged before the optional receipt stores `skip_refused`. Author groups use `artifact_group_stage` and may preserve both Stage 3 and Stage 3-prime; receipt stages use the complete Stage 1-through-6 closed enum, with no Stage 0. Compliance permits a plain report-only captured-zero group and requires the paired action receipt only for a fully qualifying override.

Terminal behavior is unchanged and runs first. After the completed/aborted state is durable, and only for a user-selected local store, the orchestrator passes explicit state/artifact-root paths and the explicit pending five rows to `seal_terminal_inventory(state_path, artifact_root, pending_bindings)`, then best-effort runs sealed-inventory `build-input`, idempotent `append-run`, and optional `render`. The helper computes hashes; it does not read pending state, accept caller hashes, infer sources, or scan. Root `run_id` plus sealed root `adjudication_activity_sources` are exact authority. Any activity failure is an advisory diagnostic and cannot affect the already-durable terminal outcome.

Activity data never enters a Material Passport, handoff, Process Record, reviewer/model/observer/compliance input, gate, verdict, checkpoint input, or stage transition. No live model, judge, eval, network/API, ambient clock, directory scan, or glob participates. Full details and frozen receipt schemas remain in `docs/design/2026-08-10-673-cross-run-adjudication-activity-spec.md` and `ars/shared/contracts/activity/`.

## Model tiering (#517, optional)

When `ARS_MODEL_TIERING` is set, the dispatching session routes this skill's agents per `ars/shared/model_tiering.md` (canonical: the full 43-agent judgment/execution table + rules). Compact rule:

- **Unset (default):** every agent inherits the session model — byte-equivalent pre-#517 behavior.
- **`economy`** (frontier-tier session): execution-type agents dispatch ONE tier below the session model — floor Opus-class, never lower; judgment-type agents stay on the session model. No-op at or below the floor (announce once).
- **`quality-boost`** (below-frontier session): judgment-type agents at the checkpoint surfaces (Stage 2.5/4.5 gates; the opt-in Stage 4→5 claim–ref audit; final review) jump UP to the frontier tier (however many tiers away — not a single increment); nothing is ever downgraded. No-op at the frontier (announce once).
- Unknown values → warn once, behave as unset. Tiers are relative positions, never hard-pinned model ids. When a direction is active, route repeated same-stage calls to the SAME worker so its prompt cache accumulates, where the protocol permits (never merging seats that must stay blind; `ars/shared/model_tiering.md`); unset means dispatch shapes stay byte-equivalent too.
