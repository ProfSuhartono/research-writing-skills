# Academic Pipeline — Error Recovery, Formatting, and Reference Index

Detail for `ars/academic-pipeline/WORKFLOW.md`. Open when a stage fails, when finalizing Stage 5 output, or when locating a reference, template, or example.

## Error recovery

| Stage | Error | Handling |
|-------|-------|---------|
| Intake | Cannot determine entry point | Ask user what materials they have and their goal |
| Stage 1 | deep-research not converging | Suggest mode switch (socratic -> full) or narrow scope |
| Stage 2 | Missing research foundation | Suggest returning to Stage 1 to supplement research |
| Stage 2.5 | Still FAIL after 3 correction rounds | List unverifiable items; user decides whether to continue |
| Stage 3 | Review result is Reject | Provide options: major restructuring (Stage 2) or abandon |
| Stage 4 | Revision incomplete on all items | List unaddressed items; ask whether to continue |
| Stage 3' | Verification still has major issues | Enter Stage 4' for final revision |
| Stage 4' | Issues remain after revision | Mark as Acknowledged Limitations; proceed to Stage 4.5 |
| Stage 4.5 | Final verification FAIL | Fix and re-verify (max 3 rounds) |
| Any | User leaves midway | Save pipeline state; can resume from breakpoint next time |
| Any | Skill execution failure | Report error; suggest retry, pause, or mode switch. Do not skip mandatory integrity or failure-mode gates |

## Stage 5 formatting detail

Stage 5 dispatches academic-paper in format-convert mode:

- Step 1: Consume the citation-style decision recorded at the Stage 5 entry gate; ask which academic formatting style (APA 7.0 / Chicago / IEEE, etc.) only when no gate decision exists (direct format-convert / mid-entry invocation).
- Then the Stage 5 output process in `ars/academic-pipeline/agents/pipeline_orchestrator_agent.md`: MD first, then only the files the user wants (a DOCX via Pandoc when available, otherwise conversion instructions; a PDF compiled from LaTeX generated from the MD, using the corresponding document class, e.g. apa7 for APA 7.0; the .tex source only when asked for), content confirmation, PDF. If tectonic is unavailable, say so instead of substituting another route.
- Fonts: Times New Roman (English) + Source Han Serif TC VF (Chinese) + Courier New (monospace).
- ⚠️ IRON RULE: PDF must be compiled from LaTeX (HTML-to-PDF is prohibited).

Dispatched-skill modes by stage: Stage 1 deep-research — socratic (guided research exploration), full (complete research report), quick (quick research summary). Stage 2 academic-paper — plan (Socratic chapter-by-chapter guidance), full (complete paper writing, stopping after Phase 6; Phase 7 formatting runs at Stage 5). Stage 2.5 `integrity_verification_agent` Mode 1 pre-review; Stage 4.5 Mode 2 final-check. Stage 3 academic-paper-reviewer full (5-person review: Journal-Fit Reviewer + R1/R2/R3 + Devil's Advocate). Stage 3' re-review (verification review focused on revision responses). Stages 4/4' academic-paper revision mode. Stage 5 academic-paper format-convert mode.

## Reference files

| Reference | Purpose |
|-----------|---------|
| `ars/academic-pipeline/references/pipeline_state_machine.md` | Complete state machine definition: all legal transitions, preconditions, actions; Stage 5 boundary semantics; Stage 6 terminal semantics |
| `ars/academic-pipeline/references/passport_as_reset_boundary.md` | `resume_from_passport` mode contract |
| `ars/academic-pipeline/references/plagiarism_detection_protocol.md` | Phase D originality verification protocol + self-plagiarism + AI text characteristics |
| `ars/academic-pipeline/references/mode_advisor.md` | Unified cross-skill decision tree: maps user intent to optimal skill + mode |
| `ars/academic-pipeline/references/claim_verification_protocol.md` | Phase E claim verification protocol: claim extraction, source tracing, cross-referencing, verdict taxonomy |
| `ars/academic-pipeline/references/claim_audit_calibration_protocol.md` | v3.8 #103 claim_ref_alignment audit calibration: gold-set shape (T-C3), threshold gates FNR<0.15 / FPR<0.10 (T-C1), per-class FNR/FPR reporting (T-C2). Re-run via `PYTHONPATH=. python3 -m unittest scripts.test_claim_audit_calibration -v` |
| `ars/academic-pipeline/references/ai_research_failure_modes.md` | 7-mode AI research failure checklist (Lu 2026), run at Stage 2.5 + 4.5 with blocking behaviour, reported at Stage 6 |
| `ars/academic-pipeline/references/team_collaboration_protocol.md` | Multi-person team coordination: role definitions, handoff protocol, version control, conflict resolution |
| `ars/academic-pipeline/references/integrity_review_protocol.md` | Stage 2.5 + 4.5 integrity verification: 5-phase protocol details |
| `ars/academic-pipeline/references/two_stage_review_protocol.md` | Two-stage review: Stage 3 full review + Stage 3' verification review |
| `ars/academic-pipeline/references/external_review_protocol.md` | External (human) reviewer feedback: 4-step intake/coaching/revision/verification |
| `ars/academic-pipeline/references/process_summary_protocol.md` | Stage 6: collaboration quality evaluation + AI self-reflection report |
| `ars/academic-pipeline/references/reproducibility_audit.md` | Standardized workflow contract, deterministic replay boundary, and audit trail format |
| `ars/academic-pipeline/references/progress_dashboard_template.md` | ASCII progress dashboard template |
| `ars/academic-pipeline/references/reinforcement_content.md` | Stage-specific reinforcement focus table for transitions |
| `ars/academic-pipeline/references/changelog.md` | Full version history |
| `ars/academic-pipeline/references/score_trajectory_protocol.md` | Criterion Trajectory Protocol (design contract; orchestrator performs the narrative regression check, no trajectory object emitted) |
| `ars/academic-pipeline/references/adapters/overview.md` | Adapter contract for producing Material Passport `literature_corpus[]` entries (stable since v3.6.4) |
| `ars/academic-pipeline/references/literature_corpus_consumers.md` | Consumer protocol for reading `literature_corpus[]` (v3.6.5) |
| `ars/shared/handoff_schemas.md` | Cross-skill data contracts: 9 schemas for all inter-stage handoff artifacts |
| `ars/shared/collaboration_depth_rubric.md` | Collaboration Depth Observer rubric (v1.0): 4 dimensions based on Wang & Zhang (2026) IJETHE 23:11 |
| `ars/shared/references/routing_core.md` | Canonical routing core (#892), repeated in WORKFLOW.md |
| `ars/shared/references/intent_clarification_protocol.md` | Clarification message template for cross-phase / ambiguous intent |
| `ars/shared/ground_truth_isolation_pattern.md` § 2A | Authority for the instruction-data boundary |
| `ars/shared/compliance_checkpoint_protocol.md` | PRISMA-trAIce + RAISE compliance tiers; FAIL-loop override rationale escalation |
| `ars/shared/cross_model_verification.md` | Consent boundary for the #925 audit artifact gate |
| `ars/shared/model_tiering.md` | Canonical 43-agent judgment/execution tiering table + rules |

## Templates and examples

| File | Purpose |
|------|---------|
| `ars/academic-pipeline/templates/pipeline_status_template.md` | Progress Dashboard output template |
| `ars/academic-pipeline/examples/full_pipeline_example.md` | Complete pipeline conversation log (Stage 1-5, with integrity + 2-stage review) |
| `ars/academic-pipeline/examples/mid_entry_example.md` | Mid-entry example starting from Stage 2.5 (existing paper -> integrity check -> review -> revision -> finalization) |
| `ars/academic-pipeline/examples/integrity_failure_recovery.md` | Integrity failure recovery example |

Agent definition files are listed in the Agents table in `ars/academic-pipeline/WORKFLOW.md`; skill version, maintainer, and dependent-skill versions are in its closing version line.
