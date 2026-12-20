# Academic Paper Reviewer — Detail: Contracts, Provenance, Criteria Binding, Invocation, Tiering

Open before a sprint-contract run, a cross-model run, a criteria-bound target review, a phase-by-phase (Mode B) run, or when `ARS_MODEL_TIERING` is set. Paths: this file sits beside `WORKFLOW.md` in `ars/academic-paper-reviewer/`; `shared/…` is `ars/shared/`. This install is prompt-only and ships no upstream scripts or hooks: where a step names a script, validator, or hook, do the equivalent check by hand, label it manual, and report what was skipped. Environment variables apply only when the client actually provides them.

## Sprint Contract Hard Gate (v3.6.2)

- **Reviewer hard gate.** All reviewer modes that ship with contracts (`reviewer_full`, `reviewer_methodology_focus`) run two-call orchestration: Phase 1 paper-content-blind, then Phase 2 paper-visible. See `references/sprint_contract_protocol.md`.
- **Schema 13.2 sprint contract.** Each dimension carries `eligible_roles` and `owner_role`. Reviewer Phase 1 commits only eligible scoring plans; Phase 2 marks ineligible dimensions `not_assessed`. Mandatory dimensions pre-commit `what_triggers_fatal`; fatality is never synthesized post hoc. Validator: `scripts/check_sprint_contract.py`. Schema: `shared/sprint_contract.schema.json`.
- **Executable conformance and panel checkers.** Before synthesis, `scripts/check_phase_conformance.py` verifies role binding, plan grammar, manuscript blindness, trigger binding, dissent cap, and evidence anchors. After synthesis, `scripts/check_panel_synthesis.py` recomputes role-scoped two-stage arithmetic, verifies `dimension_verdicts`, and enforces the DA-CRITICAL terminal gate. Manual equivalent: check each listed item against the Phase 1/Phase 2 artifacts and the synthesis arithmetic, and record the result.
- **Synthesizer three-step mechanical protocol.** Build the per-dimension eligible-seat matrix → apply each condition's quantifier per dimension, then its dimension quantifier → resolve precedence by severity. Majority with one assessed eligible seat means that seat decides. Forbidden operations are explicit in `agents/editorial_synthesizer_agent.md`. Under a sprint contract this mechanical v2 engine governs the decision (`references/editorial_decision_standards.md` §0); no qualitative matrix overrides a fired action.
- **methodology_focus reduced panel.** `reviewer_methodology_focus` runs a 2-reviewer panel (Journal-Fit Reviewer, internal role `eic`, + methodology only) instead of the default 5.
- **Templates:** `shared/contracts/reviewer/full.json` (panel 5) and `shared/contracts/reviewer/methodology_focus.json` (panel 2). Reserved modes (`reviewer_calibration`, `reviewer_guided`) keep pre-v3.6.2 behaviour until follow-up patch templates land. `reviewer_re_review` left the Schema 13 enum with #576 Spec B and is governed by the dedicated contract family `shared/contracts/re_review/`.

## Cross-Model Reviewer Track (#540)

In ordinary review modes the track applies to `full` only: `methodology-focus` has a two-seat contract, and `re-review`/`quick` have no Reviewer 2 seat, so the track and its provenance mandate do not apply there. Calibration is the explicit exception: it uses the canonical calibration-specific non-sprint, single-call Reviewer 2 transport and attempt-atomic substrate plan in `shared/cross_model_verification.md`, and never borrows the `reviewer_full` two-call sprint payload.

In ordinary `full`, when cross-model verification is active for the session — `ARS_CROSS_MODEL` configured **and** the user has given explicit cross-model consent (the env var is configuration, not consent; the manuscript is uploaded to the external provider) — Reviewer 2 runs on the cross-model family. This is a substrate swap inside the fixed five-seat panel, not the retired 6th-reviewer design. Authority: `shared/cross_model_verification.md` § Cross-Model Reviewer Track, including the #523 dispatching-layer transport and the two-call sprint-contract split. Otherwise all five personas share one model family on the normal primary-family routing, including any active `ARS_MODEL_TIERING` policy.

For every `reviewer_full` run, the dispatching layer records actual seat-level observations and builds then replay-validates `review-panel-provenance/1.0` using `scripts/review_panel_provenance.py` before synthesis. Missing observations remain `unknown`; an intended route, persona label, or configured provider never fills them. The Editorial Decision Letter renders all six axes separately and includes the derived same-family or family-unknown correlated-error disclosure when required. A dispatch failure records the actual fallback execution, never a silent or inferred swap. The artifact proves only its named provenance dimensions; it never establishes independent error processes. Manual equivalent: write the six-axis record from what actually ran (role separation, invocation-context freshness, peer-output visibility, model family, provider, accountable human identity), mark unobserved axes `unknown`, and include the correlated-error disclosure when the seats share a family or the family is unknown. Semantics: `references/review_panel_provenance_protocol.md`.

## Review-Target Criteria Binding (#684)

When the caller supplies the author-confirmed #683 `ReviewTargetContext`, this skill consumes one unchanged pointer-only `ReviewCriteriaBindingManifest` per target review. It never resolves a target from the manuscript, reviewer preference, or model memory. The lifecycle is normative in `shared/references/review_criteria_consumer_protocol.md`.

- The paper-content-blind Phase 1 payload for each seat includes the same manifest, the Target Criteria Brief, and a role-specific marker: `EIC`, `R1`, `R2`, `R3`, or `DA`. Each output commits the ordered criterion ids and keeps every interdisciplinary `parallel_conflicts[]` group separate; it does not decide manuscript applicability.
- Phase 2 receives the unchanged Phase 1 artifact plus manuscript content and may then assess applicability. Every Critical/Major bound finding also follows the closed constructive sidecar contract: exact pointers, typed manuscript anchor, separate scholarly/target relevance, minimum remedy, optional stronger option, costs/trade-offs, and author-choice status.
- Before synthesis, all five Phase 1 artifacts are recorded as the single `external_panel` receipt. The synthesizer requires matching markers for all five seats and never silently substitutes a field-general target.

Scientific validity, venue fit, and submission readiness remain separate. No reviewer may invent evidence or results or replace author intent. Binding conformance may stop a mismatched handoff but never supplies a severity, editorial verdict, failure condition, checkpoint decision, or author triage. Without a resolved binding, every seat discloses `criteria_binding_unavailable` and the panel makes no venue-alignment claim.

## Phase-by-Phase Invocation Contract (v3.9.2)

The reviewer runs 3 phases internally (Phase 0 field analysis → Phase 1 panel review → Phase 2 editorial synthesis). Within the full ARS pipeline this skill sits at the orchestrator's Phase 5 (Review), but each agent inside the reviewer skill is single-phase relative to the skill's own numbering.

- **Mode A — orchestrator-driven (default):** `pipeline_orchestrator_agent` (in `academic-pipeline`) dispatches `academic-paper-reviewer` as part of the full ARS pipeline Stage 3 (Review).
- **Mode B — phase-by-phase (cross-session resume):** the user invokes one reviewer agent per phase across sessions, or runs the full reviewer panel standalone via the `/ars-review` equivalent.

In Mode B, single-phase agents (Bucket A per `docs/design/2026-05-18-ars-v3.9.2-agent-phase-classification.md`) stay strictly within their assigned phase for writes. The 6 Bucket A agents are `eic_agent`, `methodology_reviewer`, `domain_reviewer`, `perspective_reviewer`, `devils_advocate_reviewer` (all Phase 1 panel) and `editorial_synthesizer` (Phase 2 synthesis). Reading the full paper draft is expected for all reviewers; without context they cannot evaluate. The 1 Bucket D agent (`field_analyst`, Phase 0) is meta — it configures the panel; no boundary fence is needed.

The v3.6.2 Sprint Contract Protocol (paper-blind Phase 1 + paper-visible Phase 2 + data delimiter) additionally constrains all reviewer agents' within-phase discipline. Phase Boundary (phase scope) and Sprint Contract (within-phase discipline) both apply; neither overrides the other.

Routing into Mode B requires an explicit user signal — an `/ars-<mode>` slash command or a `[direct-mode]` prefix. Ambiguous cross-phase input defaults to clarification per the routing core in `WORKFLOW.md` (Step 2) and `shared/references/intent_clarification_protocol.md`.

**Enforcement (v3.9.2):** phase-boundary blocks on Bucket A agents, an advisory verifier (`scripts/check_pipeline_integrity.py`), and a PreToolUse write-scope guard that applies only to Bucket A roles dispatched as separate subagents of their own agent type in an install that wires the hook (the plugin install). Roles run inline in the main session by default, where only the prompt-level blocks apply (#134 rescope, PR #294; #973). The multi-phase envelope remains forward-scope (#134 Slices 3–5). In this prompt-only install only the prompt-level blocks apply.

## Model Tiering (#517, optional)

When `ARS_MODEL_TIERING` is set, the dispatching session routes this skill's agents per `shared/model_tiering.md` (canonical: the full 43-agent judgment/execution table and rules). Compact rule:

- **Unset (default):** every agent inherits the session model — byte-equivalent pre-#517 behavior, including dispatch shapes.
- **`economy`** (frontier-tier session): execution-type agents dispatch one tier below the session model — floor Opus-class, never lower; judgment-type agents stay on the session model. No-op at or below the floor (announce once).
- **`quality-boost`** (below-frontier session): judgment-type agents at the checkpoint surfaces (Stage 2.5/4.5 gates, the opt-in Stage 4→5 claim–ref audit, final review) jump up to the frontier tier, however many tiers away, not a single increment; nothing is ever downgraded. No-op at the frontier (announce once).
- Unknown values: warn once, behave as unset. Tiers are relative positions, never hard-pinned model ids. When a direction is active, route repeated same-stage calls to the same worker so its prompt cache accumulates; unset means dispatch shapes stay byte-equivalent too.
