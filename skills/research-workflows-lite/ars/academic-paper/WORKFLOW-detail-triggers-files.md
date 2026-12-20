# Detail — Multilingual Triggers, File Inventory, and Integration Combos

Open this file with `muse.read` for routing checks in any language, when locating a
reference/template/example file, when running `disclosure` mode venue lookup, or when
combining `academic-paper` with another skill. Skill triggering itself uses the frontmatter
`description` in `WORKFLOW.md`; the lists below are the full keyword sets for routing checks
after the skill loads. The main `WORKFLOW.md` keeps the agent and mode tables.

Paths: `agents/`, `references/`, `templates/`, `examples/` mean
`ars/academic-paper/agents/` etc.; `shared/` means `ars/shared/`. Counts below were verified
against the directory on 2026-12-15; the directory listing is authoritative if a count and
the tree disagree.

## Trigger keywords — English

write paper, academic paper, paper outline, write abstract, revise paper, literature review
paper, check citations, convert to LaTeX, convert format, format paper, conference paper,
journal article, thesis chapter, research paper, guide my paper, help me plan my paper, step
by step paper, draft manuscript, write methodology, write discussion, parse reviews, revision
roadmap, help me with my revision, I got reviewer comments, should we push back, conference
rebuttal, grant panel response, convert citations

## Trigger keywords — Español

redactar artículo, trabajo académico, esquema de artículo, escribir resumen, enmendar mi
artículo, artículo de revisión bibliográfica, verificar citas, convertir a LaTeX, convertir
formato, artículo de conferencia, artículo de revista, capítulo de tesis, artículo de
investigación, guía mi artículo, ayúdame a planificar mi artículo, escribir artículo paso a
paso, redactar manuscrito, escribir metodología, escribir discusión, analizar opiniones de
revisores, ruta de revisión, ayúdame con mi revisión, recibí comentarios de revisores,
convertir formato de citas

Routing note: "revisar artículo" is the `academic-paper-reviewer` trigger, not this skill's
(see routing core Step 1 in `WORKFLOW.md`).

## Trigger keywords — 繁體中文

寫論文, 學術論文, 論文大綱, 寫摘要, 修改論文, 文獻回顧論文, 檢查引用, 轉 LaTeX, 轉換格式,
研討會論文, 期刊文章, 學位論文, 研究論文, 引導我寫論文, 幫我規劃論文, 逐步寫論文, 寫方法論,
寫討論, 審查意見, 修訂路線圖, 幫我修改, 我收到審查意見, 轉換引用格式

## Trigger keywords — 한국어

논문 작성, 논문 초안, 논문 개요, 초록 작성, 논문 수정, 인용 확인, 인용 형식 검사, LaTeX 변환,
서식 변환, 학위논문 작성, 학술지 논문 작성, 학회 논문 작성, 논문 계획을 도와줘, 단계별로 논문
쓰기, 심사 의견을 받았어, 심사 의견 반영, 답변서 점검, AI 사용 고지

## File inventory

**Agent definitions** — `agents/{agent_name}.md`, 12 files matching the Agent Team table in
`WORKFLOW.md`: `intake_agent`, `literature_strategist_agent`, `structure_architect_agent`,
`argument_builder_agent`, `draft_writer_agent`, `citation_compliance_agent`,
`abstract_bilingual_agent`, `peer_reviewer_agent`, `formatter_agent`, `socratic_mentor_agent`,
`visualization_agent`, `revision_coach_agent`.

**References** — 29 files in `references/`:

- Citation: `apa7_extended_guide`, `apa7_chinese_citation_guide`, `citation_format_switcher`
- Writing: `academic_writing_style`, `writing_quality_check`, `writing_judgment_framework`
- Structure: `paper_structure_patterns` (6 types), `abstract_writing_guide`,
  `intro_title_rhetoric_guide` (CARS moves + title checklist)
- Domain: `hei_domain_glossary` (bilingual), `journal_submission_guide`,
  `latex_template_reference`, `domain_evidence_profiles` (advisory screening profiles)
- Process: `failure_paths` (12 scenarios), `mode_selection_guide` (11 modes),
  `plan_mode_protocol`, `workflow_phase_details`, `revision_patch_protocol` (#390 Mode B
  commands + marker lifecycle), `committee_correspondence_protocol`
- Ethics: `credit_authorship_guide` (CRediT 14 roles), `funding_statement_guide`,
  `statistical_visualization_standards`
- Disclosure (v3.2): `disclosure_mode_protocol` (default venue applicability/status bundle:
  `REQUIRED`, `ACTION_ONLY`, `NOT_REQUIRED`, `UNKNOWN`, plus typed halts; separate
  policy-anchor rendering), `venue_disclosure_policies` (v2 database: ICLR, NeurIPS, Nature,
  Science, ACL, EMNLP, plus medical-publishing policy targets — ICMJE, NEJM, The Lancet,
  JAMA, BMJ, PLOS, Frontiers, publisher-wide Chinese Nursing Journals Publishing House
  中华护理杂志社, journal-level International Eye Science 国际眼科杂志)
- Integrity (v3.3): `anti_leakage_protocol` (knowledge isolation), `vlm_figure_verification`
  (optional VLM figure check)
- Policy anchors (#108): `policy_anchor_table`, `policy_anchor_disclosure_protocol`
- Meta: `changelog` (version history; upstream history ends at v2.5, 2026-03-27 — body
  protocols in `WORKFLOW.md` carry newer tags such as v3.6.6 and v3.9.2)
- Also: `ars/deep-research/references/apa7_style_guide.md` (base reference, extended here)

**Templates** — 11 files in `templates/`: `imrad`, `literature_review`, `case_study`,
`theoretical_paper`, `policy_brief`, `conference_paper`, `latex_article_template.tex`,
`bilingual_abstract`, `credit_statement`, `funding_statement`, `revision_tracking`
(4 status types). File names on disk carry the `_template` suffix (for example
`imrad_template.md`); `latex_article_template.tex` is the LaTeX article template.

**Examples** — 10 files in `examples/`: `imrad_hei_example`, `literature_review_example`,
`plan_mode_guided_writing`, `chinese_paper_example`, `revision_mode_example`,
`revision_recovery_example`, `clinical_citation_verification_checklist`,
`clinical_epistemic_status_example`, `version_family_reconciliation_example`,
`commitment_ledger_example`.

**Workflow detail files beside `WORKFLOW.md`** (read before the step each governs):

- `WORKFLOW-detail-v366-contract.md` — v3.6.6 lint enumerations and call inventories.
- `WORKFLOW-detail-checkpoints-revision.md` — re-check cases, Rule 6 cases, patch mechanics.
- `WORKFLOW-detail-triggers-files.md` — this file.
- `WORKFLOW-detail-quality-standards.md` — anti-pattern table and 19 quality standards.

## Integration with other skills

Upstream combinations (use only when the named skill is actually available in the current
install; the lite router `SKILL.md` governs what is present):

```
academic-paper + tw-hei-intelligence  -> Evidence-based HEI paper with real MOE data
academic-paper + deep-research        -> Deep research phase -> paper writing phase (auto-handoff)
academic-paper + report-to-website    -> Interactive web version of the paper
academic-paper + notebooklm-slides-generator -> Presentation slides from paper
academic-paper + academic-paper-reviewer -> Peer review -> revision loop
```

In this install the bundled siblings are `deep-research`, `academic-paper-reviewer`,
`academic-pipeline`, `sr-screener`, and `experiment-agent` under `ars/`. The deep-research
handoff and the reviewer revision loop are specified in `WORKFLOW.md`; the other combos need
skills outside this bundle.
