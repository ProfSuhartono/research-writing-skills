# Academic Pipeline — Handoffs, Checkpoints, and Budgets Detail

Detail for `ars/academic-pipeline/WORKFLOW.md`. Open when running a stage transition, presenting a FULL checkpoint, or estimating the run budget.

## Stage transition handoffs (Step 4 detail)

After user confirmation at a checkpoint:

1. Pass the previous stage's deliverables as input to the next stage.
2. Trigger the handoff protocol defined in each skill's WORKFLOW.md:
   - **Stage 1 → 2**: deep-research handoff (RQ Brief + Methodology Blueprint + Bibliography + Synthesis).
   - **#672 cargo on every transition**: the exact builder-produced `preregistration-artifact/1.0` receipt and its named companion when provided; validate and carry byte-for-byte.
   - **Stage 2 → 2.5**: Pass the complete paper to `integrity_verification_agent`.
   - **Stage 2.5 → 3**: Pass the Stage 2.5 paper to the reviewer (verified, or carrying the recorded FAIL-loop partially-unverified warning).
   - **Stage 3 → 4**: Pass the Revision Roadmap to academic-paper revision mode.
   - **Stage 4 → 3'**: Pass the revised draft, the hard-required original pre-revision draft (#576 current 1.1 §3.1 Phase 2A comparison base), the exact author-adjudication sidecar, the fully replayed Revision-Evidence Bundle, Response to Reviewers, Editorial Decision Letter, Round-1 findings, the immutable Roadmap, the exact ordered patch/report pairs projected by the bundle, and Round-1 Reviewer Configuration Cards. Missing original/roadmap/author/bundle is `manifest_incomplete`; this is the default contract re-review transfer. A user-requested fresh full review at 3' remains a separate full-mode branch.
   - **Stage 3' → 4'**: Pass the new Revision Roadmap + R&R Traceability Matrix (Schema 11) to academic-paper revision mode; the traceability sidecar (frozen `previously_missed`/`indeterminate` records, #576 §8) rides through 4' toward Stage 4.5.
   - **Stage 3' → 4.5 (Accept/Minor direct path)**: Pass the verified revised draft + the traceability sidecar's frozen records to `integrity_verification_agent` as gate input.
   - **Stage 4/4' → 4.5**: Pass the revision-completed paper to `integrity_verification_agent` (final verification); on the Major-via-4' path the Stage 3' traceability sidecar travels along as gate input.
   - **Stage 4.5 → 5**: Pass the accepted final draft (verified, or carrying the recorded FAIL-loop partially-unverified warning) to the one mandatory Stage-5 entry checkpoint; run #660 then #672 against that same accepted artifact ID/SHA-256 before format-convert dispatch (see `academic_pipeline_opt_in_gates_detail.md`).
   - **Stage 5 → 6**: Pass the final deliverables list + the Process-Summary projection of pipeline state history, omitting the #673 activity projection of terminal root `run_id`, pending/sealed activity fields, selected-store data, renderer output, and diagnostics (the user may decline Stage 6 at the Stage 5 completion checkpoint).
3. Begin the next stage.

Cross-skill data contracts: `ars/shared/handoff_schemas.md` (9 schemas for all inter-stage handoff artifacts). Complete state transitions, preconditions, and actions: `ars/academic-pipeline/references/pipeline_state_machine.md`.

## Mid-conversation reinforcement protocol

At every stage transition, the orchestrator MUST inject a brief core principles reminder. This prevents context rot in long conversations.

Template (adapt to the upcoming stage):

````
--- STAGE TRANSITION: [Current] → [Next] ---

🔄 Core Principles Reinforcement:
1. [Most relevant IRON RULE for the next stage]
2. [Most relevant Anti-Pattern to avoid in the next stage]
3. Quality check: Is the output of [Current Stage] at least as good as [Previous Stage]? If not, PAUSE.

Checkpoint: [MANDATORY/ADVISORY] — [What user needs to confirm]
---
````

Stage-specific reinforcement content: `ars/academic-pipeline/references/reinforcement_content.md` (full transition → reinforcement focus table).

## Decision dashboard (FULL checkpoints)

```
━━━ Stage [X] [Name] Complete ━━━

Metrics:
- Word count: [N] (target: [T] +/-10%; ceiling: [C] if set)    [OK/OVER/UNDER — OVER whenever N > C]
- References: [N] (min: [M])              [OK/LOW]
- Coverage: [N]/[T] sections drafted       [COMPLETE/PARTIAL]
- Criterion status: [named criterion + evidence-anchored categorical judgement, or `NOT_COMPARABLE`]

Deliverables:
- [Material 1]
- [Material 2]

Flagged: [any issues detected, or "None"]

Ready to proceed to Stage [Y]? You can also:
1. View progress (say "status")
2. Adjust settings
3. Pause pipeline
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

ASCII progress dashboard shown at FULL checkpoints: template at `ars/academic-pipeline/references/progress_dashboard_template.md`; output template `ars/academic-pipeline/templates/pipeline_status_template.md`.

## Self-check questions (at every FULL checkpoint)

Before presenting the checkpoint to the user, the orchestrator asks itself:

1. **Citation integrity**: Are there any unverified citations in the latest output?
2. **Sycophantic concession**: Did the latest stage uncritically accept all feedback without pushback?
3. **Criterion trajectory**: For each applicable named criterion, did the evidence-anchored status improve, remain unchanged, regress, or become non-comparable? Never reduce this to a hidden scalar or `latest >= previous`. Pause and flag any unresolved decision-bearing regression; use `NOT_COMPARABLE` when the criterion or evidence base changed.
4. **Scope discipline**: Did the latest stage add content not requested by the user or the revision roadmap, or that an active standing constraint rules out?
5. **Completeness**: Are all required deliverables for this stage present?

If ANY answer raises concern, include it in the checkpoint presentation to the user.

## Budget transparency (v3.2; interaction-count extension #89/#388)

At pipeline start, estimate token cost based on paper length, mode, and cross-model toggle. Present the estimate and ask for user confirmation before Stage 1 begins.

Alongside the token estimate, present the **interaction-count budget**: long-horizon document corruption compounds with the number of document round-trips, not with token volume (DELEGATE-52, arXiv:2604.15597). Enumerate the round-trip caps the pipeline already enforces — 2 full revision loops (Early-Stopping criterion), 8 + 5 Socratic coaching rounds (Stage 3→4 / 3'→4'), and the integrity-gate fix→re-verify loop at Stages 2.5/4.5 — and state the worst-case round-trip total those caps imply for the chosen mode. At each stage checkpoint, report the accumulated round-trip count next to the stage status. **Advisory only**: the count never blocks; the per-loop caps remain the enforcement layer. A run that exceeds its stated worst case signals a loop the caps do not cover — surface that explicitly rather than silently continuing.

## Stage 2 parallelization (optional)

Within Stage 2, the academic-paper skill's Phase 1 (`literature_strategist_agent`) and the `visualization_agent` can operate in parallel after Phase 2 (`structure_architect_agent`) completes the outline:

- Once the outline includes a visualization plan, `visualization_agent` can begin figure generation.
- Simultaneously, `argument_builder_agent` can build CER chains.
- `draft_writer_agent` waits for both to complete before beginning Phase 4.

This mirrors PaperOrchestra's parallel execution of Plot Generation (Step 2) and Literature Review (Step 3) after Outline (Step 1), which reduces overall pipeline latency. Sequential execution remains the default for simplicity.

## Checkpoint adaptive rules

- First checkpoint: always FULL.
- After 2+ consecutive "continue" without review: prompt user awareness ("You've continued [N] times in a row. Want to review progress?").
- Integrity boundaries (Stage 2.5, 4.5): always MANDATORY (presented with FULL content).
- Review decisions (Stage 3, 3'): always MANDATORY.
- Before finalization (Stage 5 entry gate): always MANDATORY — the checkpoint between Stage 4.5 PASS and the Stage 5 dispatch, where the user explicitly confirms proceeding and makes the finalization-format decision (citation style); the in-stage LaTeX question and content confirmation stay inside Stage 5 execution. The Stage 5 completion checkpoint (Final Paper delivered, before Stage 6) is FULL — never SLIM. See `ars/academic-pipeline/references/pipeline_state_machine.md` § Stage 5 boundary semantics.
- All other stages: start FULL, downgrade to SLIM if the user says "just continue" or "fully automatic" (SLIM = one-line status + explicit continue/pause prompt, for non-critical checkpoints).
- MANDATORY checkpoints cannot be auto-skipped even if the previous stage result is perfect; explicit user input is required.
- At FULL and MANDATORY checkpoints, users can modify the mode or settings for the next step. Users can pause at any checkpoint and resume later.
- Awareness guard: after 4+ consecutive continue responses, the system inserts a FULL checkpoint regardless of stage type to ensure the user remains engaged.

## Invocation modes and phase classification (v3.9.2)

**Mode A — orchestrator-driven (default):** `pipeline_orchestrator_agent` runs all stages end-to-end with state tracking via Material Passport. `state_tracker_agent`, `integrity_verification_agent`, `collaboration_depth_agent`, and `claim_ref_alignment_audit_agent` are dispatched by the orchestrator at the appropriate checkpoints.

**Mode B — phase-by-phase (cross-session resume):** The user invokes one phase agent at a time across sessions, typically via `ARS_PASSPORT_RESET=1` + `resume_from_passport=<hash>` (see `academic_pipeline_opt_in_gates_detail.md`). In Mode B, single-phase agents (Bucket A per `docs/design/2026-05-18-ars-v3.9.2-agent-phase-classification.md`) in the downstream skills (deep-research, academic-paper, academic-paper-reviewer) stay strictly within their assigned phase for writes. The 5 agents in academic-pipeline itself are all cross-phase / meta by design (Bucket C/D) — they have no fence by design:

- `pipeline_orchestrator_agent` (D — orchestrator, full pipeline visibility)
- `state_tracker_agent` (D — meta state, all phases)
- `integrity_verification_agent` (C — Stage 2.5 / 4.5 cross-skill gate)
- `collaboration_depth_agent` (C — FULL/SLIM checkpoints + Stage 6 record compilation, advisory-only)
- `claim_ref_alignment_audit_agent` (C — opt-in claim audit, phase-orthogonal)

Routing into Mode B requires an explicit user signal — `/ars-<mode>` slash command or `[direct-mode]` prefix. Ambiguous cross-phase input defaults to clarification per the routing core in WORKFLOW.md (Step 2) + `ars/shared/references/intent_clarification_protocol.md`. Critically, if `pipeline_orchestrator_agent` is dispatched on ambiguous cross-phase materials, the orchestrator itself currently cannot reconcile (this is the v3.10 conductor #134 work) — v3.9.2 routes such cases to clarification BEFORE the orchestrator runs.

## Phase-boundary enforcement (v3.9.2)

Enforcement: Phase Boundary blocks on downstream Bucket A agents + advisory verifier (`scripts/check_pipeline_integrity.py`) + a PreToolUse write-scope guard that applies only to Bucket A roles dispatched as separate subagents of their own agent type in an install that wires the hook (the plugin install); roles run inline in the main session by default, where only the prompt-level blocks apply (#134 rescope, PR #294; #973). Multi-phase envelope + orchestrator structured intake remain forward-scope (#134 Slices 3-5). The v3.10 active conductor (#134) will handle cross-phase clarification via structured intake; v3.9.2 asks. Agent phase classification: `docs/design/2026-05-18-ars-v3.9.2-agent-phase-classification.md`.
