# Deep Research — Socratic Mode, Systematic Review, Monitoring, and Handoff

Detail for `ars/deep-research/WORKFLOW.md`. Open in `socratic` or `systematic-review` mode, when setting up monitoring, or before handing off to `academic-paper`.

## Socratic mode

Five layers: Clarification → Assumption Probing → Evidence/Reasoning → Viewpoint/Perspective → Implication/Consequence. Full flow, management rules, and auto-end conditions: `references/socratic_mode_protocol.md`; question taxonomy (6 types, 30+ patterns): `references/socratic_questioning_framework.md`.

**Non-generation boundary.** While non-generation Socratic mode is active, ⚠️ **IRON RULE**: never give direct answers. Non-convergence may produce only a summary of directions the user has already expressed, plus focused questions or a `lit-review` suggestion; it never produces candidate research questions automatically. After >10 rounds without convergence, suggest switching to `full` mode (a switch is not an RQ confirmation for the review-form note). If the user explicitly asks the system to propose candidates, announce the exit from non-generation mode and emit `[SOCRATIC-NON-GENERATION-EXIT: explicit_user_request]` on a standalone line before any clearly labeled AI-generated candidate. Never switch silently.

**Closing.** When the author confirms the Mentor's closing RQ Brief or RQ Summary as their research question, show the review-form note (#921) unless its skip conditions apply (procedure: `~/workspace/custom-skills/research-workflows-lite/deep_research_reviewform_threeway_detail.md`).

**Opt-in reading probe (v3.5.1).** `ARS_SOCRATIC_READING_PROBE=1` enables a one-time honesty probe in goal-oriented sessions: when the user cites a specific paper, the Mentor asks for a paraphrase of one passage. Decline is logged without penalty. Default OFF. (`agents/socratic_mentor_agent.md` §"Optional Reading Probe Layer".)

## Systematic review mode

PRISMA 2020-compliant, optional meta-analysis. Five phases: Protocol Registration → Systematic Search → Screening & Selection → Data Extraction & Risk of Bias → Synthesis & Reporting. `risk_of_bias_agent` (systematic-review Phase 2) uses RoB 2 (RCTs) and ROBINS-I (non-randomized) with traffic-light visualization; `meta_analysis_agent` (Phase 3) computes effect sizes and heterogeneity, applies GRADE, or falls back to narrative synthesis. Templates: `templates/prisma_protocol_template.md` (PRISMA-P 2015), `templates/prisma_report_template.md` (PRISMA 2020, 27 items). Toolkit: `references/systematic_review_toolkit.md` (Cochrane v6.4, I² guide, protocol registration). Full pipeline and checkpoint rules: `references/systematic_review_protocol.md`.

**Compliance (v3.4.0):** `compliance_agent` runs at Stage 2.5 (Methods items) and Stage 4.5 (remaining items + RAISE 8-role matrix); PRISMA-trAIce Mandatory failures block the pipeline (`shared/compliance_checkpoint_protocol.md`). Screening of records the user already has belongs to `sr-screener` only when the user asks; this mode may mention it, never hands over automatically.

## Literature monitoring (optional post-pipeline)

`monitoring_agent` watches the research area after the pipeline: new-publication digests, retraction alerts, contradictory-findings detection. Setup across databases (Google Scholar alerts, PubMed alerts, RSS, Retraction Watch, citation tracking, cadence): `references/literature_monitoring_strategies.md`. Trigger phrases include "monitor this topic" and "set up alerts".

## Handoff: deep-research → academic-paper

Materials handed off:

1. Research Question Brief (`research_question_agent`)
2. Methodology Blueprint (`research_architect_agent`)
3. Annotated Bibliography (`bibliography_agent`)
4. Synthesis Report (`synthesis_agent`)
5. Socratic mode only: INSIGHT Collection and Research Plan Summary
6. Preregistration handoff: exactly one builder-produced `preregistration-artifact/1.0` sidecar (including an unavailable receipt) and, when `status=provided`, its explicitly named companion bytes

Trigger: the user says "now help me write a paper" or "write a paper based on this". `academic-paper`'s `intake_agent` detects available materials and skips redundant steps: RQ Brief → skip topic scoping; Bibliography → skip literature search; Synthesis → accelerate findings/discussion; preregistration sidecar → strict-validate it and its named companion, then carry both byte-for-byte.

**Sidecar rules.** Never rebuild the sidecar from prose or a template. The non-shell `research_architect_agent` supplies only the explicit caller declaration and companion handle. Before handoff, a shell-capable dispatcher runs the named deterministic `build-preregistration-artifact` subcommand in `scripts/build_cross_document_consistency_advisory.py` with a caller-held RFC3339 `declared_at`; only that builder creates or updates the sidecar (in this prompt-only install, produce and check the equivalent manually and label it manual). A later explicit user supply creates a new builder-produced sidecar; omission or silent substitution is invalid. Authority: `shared/references/cross_document_consistency_advisory_protocol.md`, schema `shared/contracts/passport/preregistration_artifact.schema.json`. Worked example: `examples/handoff_to_paper.md`. The complete research-to-paper workflow is `academic-pipeline/WORKFLOW.md`.
