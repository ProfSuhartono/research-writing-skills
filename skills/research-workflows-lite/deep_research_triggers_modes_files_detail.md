# Deep Research — Triggers, Mode Selection, and File Inventory

Detail for `ars/deep-research/WORKFLOW.md`. Open for routing disputes, full trigger lists, the mode flowchart, or file lookup. Paths below resolve under `ars/deep-research/` unless they start with `shared/` (= `ars/shared/`) or name another skill.

## Trigger keywords (full lists)

Frontmatter description is the triggering surface; these lists are its expansion.

**English**: research, deep research, literature review, systematic review, meta-analysis, PRISMA, evidence synthesis, fact-check, methodology, APA report, academic analysis, policy analysis, WHY HOW WHAT papers, 3W literature scan, guide my research, help me think through, monitor this topic, set up alerts

**Español**: investigación profunda, revisión de literatura, revisión sistemática, metaanálisis, síntesis de evidencia, verificación de datos, informe APA, comparación de artículos WHY HOW WHAT, escaneo de tres vías, guía mi investigación, ayúdame a razonar, monitorear este tema, configurar alertas

**繁體中文**: 研究, 深度研究, 文獻回顧, 文獻探討, 系統性回顧, 後設分析, 證據綜整, 事實查核, 三段式文獻掃描, WHY HOW WHAT 論文比較, 研究方法, 學術分析, 政策分析, 引導我的研究, 幫我釐清, 監測這個主題, 設定追蹤

**한국어**: 심층 연구, 문헌 조사, 문헌 고찰, 체계적 문헌고찰, 메타분석, 근거 종합, 사실 확인, 팩트체크, 연구 방법 설계, 학술 분석, 연구 방향을 잡아줘, 연구 주제 정하는 것을 도와줘, 무엇을 연구할지 모르겠어, 이 주제 계속 모니터링해줘

Socratic triggers are intent-based in any language — detect meaning, not exact keywords ("guide my research", "help me think through", 「引導我的研究：少子化對私立大學的影響」「幫我釐清我的研究方向，我對高教品保有興趣但還不太確定」); see the Socratic section of the main workflow.

## Mode selection flowchart

```
User Input
    |
    +-- Already have a clear research question?
    |   +-- Yes --> Need PRISMA-compliant systematic review / meta-analysis?
    |   |           +-- Yes --> systematic-review mode
    |   |           +-- No --> Need a full report?
    |   |                      +-- Yes --> full mode
    |   |                      +-- No --> Only need literature?
    |   |                                 +-- Yes --> Need rapid paper comparison?
    |   |                                            +-- Yes --> three-way-scan mode
    |   |                                            +-- No --> lit-review mode
    |   |                                 +-- No --> quick mode
    |   +-- No --> Want to be guided through thinking?
    |              +-- Yes --> socratic mode
    |              +-- No --> full mode (Phase 1 will be interactive)
    |
    +-- Already have text to review? --> review mode
    +-- Only need fact-checking? --> fact-check mode
```

Detailed guide: `references/mode_selection_guide.md`. Spectrum (`shared/mode_spectrum.md`): fidelity = template-heavy, predictable; balanced = default; originality = exploratory, template-light. Mode spectrum assignments: socratic originality; full and review balanced; quick, lit-review, three-way-scan, fact-check, systematic-review fidelity.

## Agent definition files

`agents/research_question_agent.md`, `agents/research_architect_agent.md`, `agents/bibliography_agent.md`, `agents/source_verification_agent.md`, `agents/synthesis_agent.md`, `agents/report_compiler_agent.md`, `agents/editor_in_chief_agent.md`, `agents/devils_advocate_agent.md`, `agents/ethics_review_agent.md`, `agents/socratic_mentor_agent.md`, `agents/risk_of_bias_agent.md`, `agents/meta_analysis_agent.md`, `agents/monitoring_agent.md`. Also on disk: `agents/timeline_extraction_agent.md` — Phase 2 sidecar agent producing `phase2_investigation/timeline.yaml`, `citation_provenance.yaml`, and `version_records.yaml` (temporal facts, Crossref `issued` + cover-scan provenance, preprint→proceedings→journal version families); read-only toward the annotated bibliography, writes Phase 2 only.

## Reference files

| Reference | Purpose | Used by |
|---|---|---|
| `references/apa7_style_guide.md` | APA 7th edition quick reference | report_compiler, editor_in_chief |
| `references/source_quality_hierarchy.md` | Evidence pyramid + grading rubric (§Grading Rubric, §Field-Specific Adjustments; discipline-relative grading) | source_verification, bibliography |
| `references/methodology_patterns.md` | Research design templates | research_architect |
| `references/logical_fallacies.md` | 30+ fallacies catalog | devils_advocate |
| `references/ethics_checklist.md` | AI disclosure, attribution, dual-use | ethics_review |
| `references/interdisciplinary_bridges.md` | Cross-discipline connection patterns | synthesis, research_architect |
| `references/socratic_questioning_framework.md` | 6 Socratic question types + 30+ prompt patterns | socratic_mentor |
| `references/socratic_mode_protocol.md` | Full 5-layer dialogue flow, management rules, auto-end conditions | socratic_mentor, research_question |
| `references/failure_paths.md` | 12 failure scenarios with triggers and recovery paths | all agents |
| `references/mode_selection_guide.md` | Mode selection flowchart and comparison table | orchestrator |
| `references/systematic_review_protocol.md` | Full PRISMA pipeline, checkpoint rules, meta-analysis procedures | risk_of_bias, meta_analysis, bibliography, report_compiler |
| `references/systematic_review_toolkit.md` | Cochrane v6.4, PRISMA 2020, RoB 2, ROBINS-I, I², GRADE, protocol registration | risk_of_bias, meta_analysis, bibliography, report_compiler |
| `references/equator_reporting_guidelines.md` | EQUATOR reporting guideline mapping | research_architect, report_compiler |
| `references/preregistration_guide.md` | Preregistration decision tree + platforms + checklist | research_architect |
| `references/argumentation_reasoning_framework.md` | Toulmin model, Bradford Hill causal reasoning, inference to best explanation, epistemic status | synthesis, devils_advocate, source_verification, socratic_mentor, research_architect |
| `references/cross_agent_quality_definitions.md` | Peer-reviewed source tiers, currency standards, severity definitions | all agents |
| `references/literature_monitoring_strategies.md` | Google Scholar/PubMed alerts, RSS, Retraction Watch, citation tracking, cadence | monitoring_agent |
| `references/irb_decision_tree.md` | Portable human-subjects navigation aid; not an authority or pathway determination | ethics_review, research_architect |
| `references/arxiv_api_protocol.md`, `references/crossref_api_protocol.md`, `references/openalex_api_protocol.md`, `references/semantic_scholar_api_protocol.md`, `references/chinese_literature_api_protocol.md` | Database API search protocols | bibliography |
| `references/changelog.md` | Full version history | — |
| `shared/references/human_subjects_authority_protocol.md` | Authority selection, replay validation, actor/consumer filtering, fail-closed resolved-context gate (#666) | ethics_review, research_architect |
| `shared/human_subjects_authority_registry.json` | Bounded jurisdiction profiles, exact requirement IDs, obligated actors, consumer scopes | ethics_review, research_architect |
| `shared/contracts/human_subjects/resolved_authority_context.schema.json` | Pointer-only resolved-context shape; replay validation still required | ethics_review, research_architect |
| `shared/references/review_pathway_rule_trace_protocol.md` | Candidate-name ownership, predicate partition, replay, render, surface lint, non-consumer boundary (#669) | ethics_review, research_architect |
| `shared/contracts/human_subjects/review_pathway_trace_request.schema.json` | Closed caller-owned candidate mapping | dispatching layer |
| `shared/contracts/human_subjects/review_pathway_rule_trace.schema.json` | Closed candidate-only predicate trace | ethics_review, research_architect |
| `shared/references/submission_packet_manifest_protocol.md` | Deterministic packet inventory, authority replay, status, non-authorization boundary (#667) | ethics_review, research_architect |
| `shared/contracts/human_subjects/submission_packet_manifest.schema.json` | Pointer-only packet-manifest shape | ethics_review, research_architect |
| `shared/references/authority_content_coverage_advisory_protocol.md` | Replay-bound content observations, evidence-row/1.1 provenance, noninterference (#681) | ethics_review, research_architect |
| `shared/contracts/human_subjects/content_coverage_advisory.schema.json` | Closed `LLM-ADVISORY` carrier | ethics_review, research_architect |
| `shared/contracts/evidence/evidence_row_v1_1.schema.json` | Bounded excerpt rows for the #681 advisory | ethics_review |
| `shared/references/cross_document_consistency_advisory_protocol.md` | Preregistration sidecar ownership/replay, #672 advisory, #660 coexistence | research_architect, academic-paper intake, pipeline orchestrator |
| `shared/contracts/passport/preregistration_artifact.schema.json` | Closed persistent preregistration handoff receipt | dispatching layer, intake, pipeline orchestrator |
| `shared/references/review_form_note.md` | Canonical review-form note (#921), verbatim texts | lit-review, full, socratic |
| `shared/references/routing_core.md` | Canonical routing core (#892) | all dispatch |
| `shared/references/per_source_method_weaknesses.md` | Canonical method-weakness rules (#916) | three-way-scan, bibliography |
| `shared/references/intent_clarification_protocol.md` | Clarification message template (routing Steps 2–3) | dispatch |
| `shared/compliance_checkpoint_protocol.md` | Systematic-review compliance stages 2.5/4.5, PRISMA-trAIce gates | systematic-review |
| `shared/model_tiering.md` | 43-agent judgment/execution tiering table (#517) | dispatch |
| `shared/ground_truth_isolation_pattern.md` | Data-not-instructions authority (§2A) | all agents |

## Templates

`templates/research_brief_template.md` (quick output), `templates/literature_matrix_template.md` (source × theme), `templates/evidence_assessment_template.md` (per-source quality card; §4 carries the #916 method-weakness block), `templates/preregistration_template.md` (OSF 21-item), `templates/prisma_protocol_template.md` (PRISMA-P 2015), `templates/prisma_report_template.md` (PRISMA 2020, 27 items).

## Examples

`examples/exploratory_research.md` (full 6-phase walkthrough), `examples/systematic_review.md` (PRISMA), `examples/policy_analysis.md` (comparative policy), `examples/socratic_guided_research.md` (12-round Socratic dialogue), `examples/handoff_to_paper.md` (full → academic-paper), `examples/review_mode.md` (3-agent review of policy text), `examples/fact_check_mode.md` (per-claim verdicts on HEI claims), `examples/idea_diversity_coverage_gap_advisory.md` (#257 Socratic wording + lit-review skew advisories).

## Skill combinations

deep-research + tw-hei-intelligence → evidence-based HEI policy research; + report-to-website → interactive report; + podcast-script-generator → research podcast; + academic-paper → research-to-publication pipeline; socratic + academic-paper plan → guided research + paper planning; systematic-review + academic-paper → PRISMA paper. Full research-to-paper pipeline: `academic-pipeline/WORKFLOW.md`.
