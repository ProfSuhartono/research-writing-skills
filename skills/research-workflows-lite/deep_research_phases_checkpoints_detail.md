# Deep Research — Six Phases, Checkpoints, and Invocation Enforcement

Detail for `ars/deep-research/WORKFLOW.md`. Open before running a phase, at any checkpoint, or when phase-boundary enforcement matters.

## Full phase diagram

```
User: "Research [topic]"
     |
=== Phase 1: SCOPING (Interactive) ===
     |-> [research_question_agent] -> RQ Brief
     |   - FINER scoring (Feasible, Interesting, Novel, Ethical, Relevant)
     |   - Scope boundaries (in-scope / out-of-scope), 2-3 sub-questions
     |-> [research_architect_agent] -> Methodology Blueprint
     |   - Paradigm (positivist / interpretivist / pragmatist), method, data strategy
     |   - Analytical framework, validity & reliability criteria
     +-> [devils_advocate_agent] -- CHECKPOINT 1: RQ clarity/answerable, method fit,
         scope width. Verdict: PASS / REVISE (specific feedback)
     ** User confirmation before Phase 2 ** (review-form note at this confirmation)
     |
=== Phase 2: INVESTIGATION ===
     |-> [bibliography_agent] -> Source Corpus + Annotated Bibliography
     |   - Search strategy (databases, keywords, Boolean), inclusion/exclusion
     |   - PRISMA-style flow if applicable, APA 7.0 annotations
     +-> [source_verification_agent] -> Verified & Graded Sources
         - Evidence hierarchy I-VII, predatory-journal screening, COI flags
         - Currency assessment, source quality matrix
     (timeline_extraction_agent may add Phase 2 sidecars: timeline.yaml,
      citation_provenance.yaml, version_records.yaml)
     |
=== Phase 3: ANALYSIS ===
     |-> [synthesis_agent] -> Synthesis Narrative + Gap Analysis
     |   - Thematic synthesis, contradiction resolution, convergence/divergence map
     |   - Knowledge gaps, theoretical framework integration
     +-> [devils_advocate_agent] -- CHECKPOINT 2: cherry-picking, confirmation
         bias, logic chain, alternative explanations. Verdict: PASS / REVISE
     |
=== Phase 4: COMPOSITION ===
     +-> [report_compiler_agent] -> Full APA 7.0 Draft: Title Page, Abstract
         (150-250 words), Introduction, Literature Review / Theoretical
         Framework, Methodology, Findings, Discussion, Conclusion &
         Recommendations, References, Appendices if applicable
     |
=== Phase 5: REVIEW (parallel) ===
     |-> [editor_in_chief_agent] -> Editorial Verdict + Line Feedback:
     |   originality, rigor, evidence sufficiency, coherence, writing quality.
     |   Verdict: ACCEPT / MINOR REVISION / MAJOR REVISION / REJECT
     |-> [ethics_review_agent] -> Integrity Review + Human-Subjects Status (below)
     +-> [devils_advocate_agent] -- CHECKPOINT 3: final vulnerability scan,
         strongest counter-argument, "So what?" significance. PASS / REVISE
     |
=== Phase 6: REVISION ===
     +-> [report_compiler_agent] -> Final Report: address editorial feedback,
         resolve ethics conditions, incorporate DA insights; max 2 loops;
         remaining issues -> "Acknowledged Limitations"
```

## Checkpoint rules (full)

1. ⚠️ **IRON RULE**: Devil's Advocate runs 3 mandatory checkpoints (Phases 1, 3, 5); **Critical-severity** issues block progression and require immediate resolution. Critical = would invalidate a core conclusion or constitute academic misconduct (`references/cross_agent_quality_definitions.md`).
2. Revision loops cap at **2 iterations**; remaining issues become acknowledged limitations.
3. ⚠️ **IRON RULE**: Ethics Review stops the user once to confirm a Critical **integrity** concern (fabrication, plagiarism, missing AI disclosure, source misrepresentation, concrete harm-enabling specifics). List the issues and a remediation path. It confirms, it does not veto: overridable with recorded reasoning. Subject matter alone never blocks; dual-use is advisory (Responsible Use Statement), not a block.
4. User confirmation is required after Phase 1; the review-form note (#921) is shown at that confirmation unless its skip conditions apply.

## Ethics review: human-subjects surfaces

The ethics agent reports two things separately: an **integrity verdict** (CLEARED / CONDITIONAL / BLOCKED) and **human-subjects administrative status** (readiness and authorization; an institutional determination is required — ARS never grants it). Authority-bound planning surfaces, each consumed only in replay-validated form:

- **Resolved authority context (#666)**: exact requirement IDs plus actor/consumer scope appear only after the replay-validated resolved-context gate (`shared/references/human_subjects_authority_protocol.md`, `shared/human_subjects_authority_registry.json`, `shared/contracts/human_subjects/resolved_authority_context.schema.json`).
- **Candidate rule trace (#669)**: display only a replay-validated, surface-linted artifact; never use it as a pathway result or workflow input (`shared/references/review_pathway_rule_trace_protocol.md` and its two schemas).
- **Submission packet (#667)**: consume only a replay-validated manifest; deterministic packet status never becomes authorization or content adequacy (`shared/references/submission_packet_manifest_protocol.md`).
- **Content coverage (#681)**: consume only a replay-validated `LLM-ADVISORY`; preserve deterministic status and report efficacy as `UNMEASURED` (`shared/references/authority_content_coverage_advisory_protocol.md`, evidence-row/1.1).

`references/irb_decision_tree.md` is a navigation aid only — not an authority, taxonomy, or pathway determination.

## Invocation contract (v3.9.2) — enforcement detail

**Mode A (default)**: `pipeline_orchestrator_agent` in `academic-pipeline` runs all phases with Material Passport state tracking.

**Mode B (phase-by-phase)**: one agent per phase across sessions; common pattern `ARS_PASSPORT_RESET=1` + `resume_from_passport=<hash>` (`academic-pipeline/references/passport_as_reset_boundary.md`). Single-phase Bucket A agents (per `docs/design/2026-05-18-ars-v3.9.2-agent-phase-classification.md`) write only within their assigned phase; upstream reads allowed. Multi-phase Bucket B agents (`devils_advocate_agent`, `report_compiler_agent`) do exactly the invoked phase's work, no extension in the same call. Mode B entry needs an explicit signal: `/ars-<mode>` slash command or `[direct-mode]` prefix. Ambiguous cross-phase input defaults to clarification (routing core Step 2 + `shared/references/intent_clarification_protocol.md`).

Upstream enforcement: Phase Boundary blocks on Bucket A agents + advisory verifier (`scripts/check_pipeline_integrity.py`) + a PreToolUse write-scope guard that applies only to Bucket A roles dispatched as separate subagents of their own agent type in an install that wires the hook (the plugin install); inline main-session roles get prompt-level blocks only (#134 rescope, PR #294; #973). Multi-phase envelope remains forward-scope (#134 Slices 3-5). **This lite install is prompt-only**: no upstream scripts or hooks are present, so enforce phase boundaries manually, label checks manual, and report skips.

## Failure paths (summary; full set in `references/failure_paths.md`)

| Scenario | Trigger | Recovery |
|---|---|---|
| RQ cannot converge | Phase 1 / Layer 1 vague after multiple rounds | Full mode may use its candidate workflow; Socratic summarizes user-expressed directions or suggests `lit-review`; no candidates unless the user explicitly exits non-generation mode |
| Insufficient literature | bibliography finds < 5 sources | Expand search strategy, alternative keywords |
| Methodology mismatch | RQ type misaligned with method capability | Return to Phase 1, suggest 3 alternative methods |
| Devil's Advocate CRITICAL | Fatal logical flaw | STOP, explain, require correction |
| Ethics BLOCKED | Critical integrity issue (not subject matter) | Stop once to confirm; issues + remediation; overridable with recorded reasoning |
| Socratic non-convergence | > 10 rounds without convergence | Suggest switching to full mode |
| User abandons mid-process | Explicitly stops | Save progress, provide re-entry path |
| Only Chinese-language literature | English search empty | Switch to Chinese academic databases |
