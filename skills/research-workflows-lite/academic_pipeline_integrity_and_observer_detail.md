# Academic Pipeline — Integrity, Review, and Observer Detail

Detail for `ars/academic-pipeline/WORKFLOW.md`. Open when running Stage 2.5/4.5, Stage 3/3', Stage 6, or dispatching the collaboration observer.

## Integrity review protocol (Stages 2.5 and 4.5)

5-phase protocol: references → citation context → statistical data → originality → claims.

- 5-phase citation/claim verification procedures: `ars/academic-pipeline/references/integrity_review_protocol.md`.
- Phase D originality verification, self-plagiarism, and AI text characteristics: `ars/academic-pipeline/references/plagiarism_detection_protocol.md`.
- Phase E claim verification (claim extraction, source tracing, cross-referencing, verdict taxonomy): `ars/academic-pipeline/references/claim_verification_protocol.md`.
- AI Research Failure Mode Checklist (7 modes, Lu 2026), run at Stage 2.5 + 4.5 with blocking behaviour, reported at Stage 6: `ars/academic-pipeline/references/ai_research_failure_modes.md`. The 7-mode taxonomy extends citation-hallucination checks into implementation bugs, hallucinated results, shortcut reliance, bug-as-insight, methodology fabrication, and pipeline-level frame-lock. Blocking rule: any mode `SUSPECTED`, or Modes 1/3/5/6 `INSUFFICIENT EVIDENCE`, blocks the pipeline (exceptions: Mode 4 at Stage 2.5, and Modes 1/3/5/6 after a no-experiments declaration, per the reference); the user must acknowledge (confirm / override with reasoning / revise) before the pipeline proceeds. No configuration flag silences this block; the only path past it is the recorded user acknowledgment — a trust-based control with an audit trail.
- Compliance: `compliance_agent` runs the mode-aware PRISMA-trAIce + RAISE compliance check with tier-based block semantics (`ars/shared/compliance_checkpoint_protocol.md`). Rationale requirements for FAIL-loop overrides escalate on repeated overrides under the same protocol.

## Two-stage review protocol detail

Stage 3 (full review, 5 reviewers) → Revision Coaching → Stage 4 → Stage 3' (re-review) → optional Residual Coaching → Stage 4'. Detailed stage flows and coaching dialogue limits: `ars/academic-pipeline/references/two_stage_review_protocol.md`.

Stage 3' #576 contract (default): the orchestrator emits a hash-bound input manifest, dispatches Phase 1 (criteria commitment, revision-blind) → Phase 2A (evidence verdict, persuasion-blind) → Phase 2B (claim matching, letter revealed), and invokes `scripts/check_re_review_synthesis.py` as a MANDATORY step before any decision surfaces. Outcomes are Accept / Minor / Major, a `user_review_required` deferral, or a fail-closed abort (never Reject). The sidecar's frozen `previously_missed`/`indeterminate` new-issue records forward to Stage 4.5 on both routes. Legacy single-pass re-review requires the explicit `ARS_RE_REVIEW_LEGACY=1` flag and is marked `[LEGACY-NO-CONTRACT]`. Authority: `ars/academic-pipeline/agents/pipeline_orchestrator_agent.md` § Stage 3' Re-Review Contract Dispatch + `ars/academic-paper-reviewer/references/re_review_mode_protocol.md`. Curated re-review detail files in this skill folder: `re_review_routing_and_commitments_detail.md`, `re_review_manifest_and_producers_detail.md`, `re_review_phase_records_detail.md`, `re_review_decision_and_checker_detail.md`, `re_review_output_template_detail.md`, `re_review_cross_model_detail.md`.

External (human) reviewer feedback: 4-step workflow Intake & Structuring → Strategic Revision Coaching → Revision & Response → Self-Verification; complete workflow, coaching dialogue patterns, and capability boundaries at `ars/academic-pipeline/references/external_review_protocol.md`.

## Collaboration Depth Observer (v3.5.0, advisory only — never blocks)

The `collaboration_depth_agent` observes the user's collaboration pattern with the pipeline. It is **advisory only** and **never blocks** progression at any checkpoint. It is `non-blocking` by design and carries `blocking: false` in its frontmatter as a structural guarantee.

**When invoked**: every FULL checkpoint, every SLIM checkpoint, and during Stage 6 record compilation (the whole-pipeline pass runs before the Process Record is generated and delivered, so its output can be a chapter of the record the user acknowledges). MANDATORY checkpoints (Stages 2.5 / 4.5 integrity gates) **do not** invoke the observer — those are integrity concerns and must not be diluted.

**What it does**: reads the dialogue range for the just-completed stage (at checkpoints) or the whole pipeline (during Stage 6 record compilation), scores the pattern against the canonical rubric at `ars/shared/collaboration_depth_rubric.md`, and emits an advisory block/chapter. Dimensions: Delegation Intensity, Cognitive Vigilance, Cognitive Reallocation, Zone Classification (Zone 1 / Zone 2 / Zone 3). Rubric is based on Wang & Zhang (2026) IJETHE 23:11 (DOI 10.1186/s41239-026-00585-x).

**Distinction from existing mechanisms**:

| Mechanism | What it evaluates | Blocking? |
|---|---|---|
| `integrity_verification_agent` (Stages 2.5 / 4.5) | Paper content — references, citations, data | Yes (blocking gate) |
| Stage 6 Collaboration Quality Evaluation (6 dims, 1–100) | The user's collaboration as the AI assessed it (the AI Self-Reflection Report covers the AI's own behaviour) | No, but produced once only |
| `collaboration_depth_agent` (this observer) | The **user's** collaboration pattern (delegation intensity, vigilance, reallocation) | **No — never blocks. Advisory only.** |

**Non-blocking guarantees**:

- Observer output never appears on the "Flagged" line of any checkpoint.
- The `Ready to proceed?` prompt is unchanged by observer output.
- `blocked_by: collaboration_depth_agent` is never a legal state in `state_tracker`.
- If observer frontmatter ever asserts `blocking: true`, the orchestrator must refuse to dispatch it.

**Cross-model**: when `ARS_CROSS_MODEL` is set, the observer runs on both models and flags any dimension divergence > 2 points. Scores are never silently averaged across models.

Full scoring procedure and anti-sycophancy discipline: `ars/academic-pipeline/agents/collaboration_depth_agent.md`; canonical 4-dimension rubric: `ars/shared/collaboration_depth_rubric.md`.

## Stage 6 process summary detail

Produces the final process record: paper creation journey and human–AI collaboration history, collaboration quality evaluation (6 dimensions, 1-100), and AI self-reflection report (including the full AI research failure-mode audit log from Stages 2.5/4.5). Ask the language version and whether to add a PDF; output is the record MD, plus PDF through LaTeX when wanted (bilingual). Full workflow, required content structure, scoring dimensions, and output specifications: `ars/academic-pipeline/references/process_summary_protocol.md`. Terminal semantics are in the main WORKFLOW.md (Stage 6 non-mandatory; `skipped` on decline; terminal acknowledgement completes the pipeline).

## Auditability and replay boundaries

Pipeline artifacts are versioned, hashed, and auditable. Deterministic validators can be replayed against the same bytes and configuration. LLM-generated prose and semantic judgements are stochastic and are not byte-reproducibility guarantees; record model/configuration and evidence so differences can be inspected. Standardized workflow contract, deterministic replay boundary, audit trail format, and artifact tracking: `ars/academic-pipeline/references/reproducibility_audit.md`.
