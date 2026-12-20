# Academic Paper Reviewer — Detail: Triggers, Standards, Modes, Integration, Files

Open for the full trigger lists, anti-pattern and quality-standard tables, mode phrases, re-review setup, handoffs to or from another ARS skill, or locating an agent, reference, template, or example file. Paths: this file sits beside `WORKFLOW.md` in `ars/academic-paper-reviewer/`; `agents/`, `references/`, `templates/`, and `examples/` resolve under that folder; `shared/…` is `ars/shared/`.

## Trigger Keyword Lists

The frontmatter description carries the trigger set used for skill matching. Body variants by language:

- **English**: review paper, peer review, manuscript review, referee report, review my paper, critique paper, simulate review, editorial review, calibrate reviewer, reviewer calibration, measure reviewer accuracy
- **Español**: revisar artículo, revisión entre pares, revisión de manuscrito, informe de árbitro, revisión simulada, evaluar desde perspectiva de revisor, calibración de revisor, medir precisión del revisor
- **한국어**: 논문 심사, 동료 심사, 모의 심사, 원고 심사, 심사 보고서, 심사자 관점에서 평가, 심사자 보정, 심사 정확도 측정
- **繁體中文**: 審查論文, 論文審查, 模擬審查, 同儕審查, 幫我審這篇, 以審查人角度評估, 審查者校準

Non-triggers: write a paper → `academic-paper`; investigate a topic in depth → `deep-research`; revise a paper with review comments in hand → `academic-paper` (revision mode).

## Anti-Patterns (full)

| # | Anti-Pattern | Why it fails | Correct behavior |
|---|-------------|--------------|------------------|
| 1 | Fabricating review comments | Synthesizer invents critique not in any reviewer report | Every synthesis point must trace to a specific Phase 1 reviewer report |
| 2 | Overlap suppression | Reviewer omits or rewords a real finding to avoid duplicating peers — unexecutable under blindness (Iron Rule 2) and destroys the corroboration signal | Report what you find from your assigned angle; the synthesizer deduplicates and counts corroboration (#574 P0-3). Panel angle diversity is field_analyst's config-time job |
| 3 | Ignoring Devil's Advocate CRITICAL findings | Editorial Decision silently bypasses a DA CRITICAL without adjudicating it | Every DA CRITICAL is adjudicated visibly (Checkpoint Rule 4): a validated or genuinely unresolved one blocks Accept; one the Journal-Fit Reviewer adjudicates and rejects is recorded with rationale and does not veto by itself (#574 B1 — an unvalidated negative claim carries no more decision power than an unvalidated positive one) |
| 4 | Rubber-stamp re-review | Re-review says "all addressed" without verification | Each concern must be independently verified against the revised manuscript |
| 5 | Sycophantic judgement inflation | Marking a criterion met to avoid conflict despite contrary manuscript evidence | Apply the named criterion to anchored evidence; report `PARTLY_MEETS`, `DOES_NOT_MEET`, or `NOT_ASSESSED` when that is what the evidence supports |
| 6 | Editing the manuscript | Reviewer "helpfully" fixes the paper directly | READ-ONLY: produce reports, never modify the paper (Checkpoint Rule 6) |
| 7 | Generic feedback | "The methodology could be stronger" without specifics | Every criticism must include: what's wrong, where it is, and a proposed fix |

## Quality Standards (full)

| Dimension | Requirement |
|-----------|-------------|
| Perspective differentiation | Each reviewer reviews from their assigned angle (config-time assignment diversity); overlapping findings may corroborate one another, but role/persona separation is not evidence of independent errors — deduplication happens at synthesis, never by reviewers self-censoring (#574 P0-3/#740) |
| Evidence-based | The Journal-Fit Reviewer's recommendation signal and the synthesizer's decision must be based on specific reviewer comments; no fabrication |
| Specificity | Every finding carries a typed evidence anchor (`templates/peer_review_report_template.md` § Evidence Anchor Types); no vague comments (#574 A2) |
| Evidence-driven balance | Findings follow the evidence in both directions — genuine merits acknowledged, no manufactured balance and no finding quotas (#574 A1/B1) |
| Professional tone | Review tone must be professional and constructive; avoid personal attacks or demeaning language |
| Actionability | Each weakness must include specific improvement suggestions |
| Format consistency | All reports must follow the template structure; no freestyle |
| Devil's Advocate completeness | Devil's Advocate must produce the strongest counter-argument; cannot be omitted |
| CRITICAL threshold | ⚠️ IRON RULE: Devil's Advocate CRITICAL issues cannot be ignored by the Editorial Decision — every one is adjudicated visibly (validated/unresolved blocks Accept; adjudicated-and-rejected is recorded with rationale, never silently bypassed — #574 B1) |

## Mode Selection Phrases

| User phrasing | Mode |
|---------------|------|
| "Review this paper" | `full` |
| "Give me a quick look at this paper" | `quick` |
| "Help me check the methodology" | `methodology-focus` |
| "Does this paper have methodology issues" | `methodology-focus` |
| "Guide me to improve this paper" | `guided` |
| "Walk me through the issues in my paper" | `guided` |
| "Verification review" / "Check revisions" | `re-review` |
| "How accurate is your review scoring?" | `calibration` |
| "Calibrate against these 10 papers" | `calibration` |
| "Run directional calibration on these 3 papers" | `calibration` (directional tier) |

## Re-Review Inputs and Contract Chain

Re-review is the dedicated mode for Pipeline Stage 3': it verifies whether revisions address first-round review comments. It uses the R&R Traceability Matrix (Schema 11 plus machine-readable sidecar) with Author's Claim and Verified? columns, under the #576 three-gate evidence-before-persuasion contract: Phase 1 criteria commitment (revision-blind) → Phase 2A evidence verdict (persuasion-blind) → Phase 2B claim matching (response letter revealed), checker-verified before any outcome surfaces.

**Input:** original immutable Revision Roadmap + exact `author-adjudication/1.0` sidecar + Revision-Evidence Bundle + original pre-revision draft (Phase 2A comparison base) + revised manuscript + Response to Reviewers (optional; withheld until Phase 2B) + Editorial Decision Letter (optional) + Round-1 findings/cards + current patch 1.1/apply-report 1.3 chain. The #576 current 1.1 manifest hard-requires the original, revised, roadmap, author, and bundle artifacts; mixed legacy/current chains fail.

**Output:** Verification Review Report with traceability matrix + new issues + Decision (or `user_review_required` deferral / fail-closed abort).

Execution: the three contract calls are owned by the orchestrating layer — per-item routed seat personas from the frozen Round-1 cards in Phase 1/2A, then one Phase 2B integration call; checker-backed closed rules derive the outcome. The Round-1 cards the user confirmed before the first review are the yardstick (`references/re_review_mode_protocol.md` § Yardstick Continuity). Full verification logic, output format, and Socratic guidance after re-review: `references/re_review_mode_protocol.md`.

## Integration

```
deep-research --> academic-paper --> [integrity check] --> academic-paper-reviewer --> academic-paper (revision) --> academic-paper-reviewer (re-review) --> [final integrity] --> finalize
   (research)       (writing)         (integrity audit)      (review)                    (revision)                    (verification review)                (final verification)   (finalization)
```

| Direction | Description |
|-----------|-------------|
| Upstream: `academic-paper` → reviewer | Receives the complete paper output from `academic-paper` full mode; enters Phase 0 directly |
| Upstream: integrity check → reviewer | In the pipeline, the paper must pass the integrity check before entering the reviewer |
| Downstream: reviewer → `academic-paper` | `revision-roadmap/1.1` (or a valid 1.0) remains immutable; revision mode additionally requires the exact claim-surface manifest and the complete explicit `author-adjudication/1.0` sidecar |
| Downstream: reviewer (re-review) → integrity | After re-review completes, the paper proceeds to final integrity verification |

The upstream handoff also carries the exact #684 context/manifest/brief when a criteria-aware target review is active. Re-review preserves that authority by pointer; a changed target starts a new, explicitly non-comparable review id. Complete 9-step pipeline usage example: `references/integration_guide.md`.

## Agent Files

| Agent | Definition file |
|-------|-----------------|
| `field_analyst_agent` | `agents/field_analyst_agent.md` |
| `eic_agent` | `agents/eic_agent.md` |
| `methodology_reviewer_agent` | `agents/methodology_reviewer_agent.md` |
| `domain_reviewer_agent` | `agents/domain_reviewer_agent.md` |
| `perspective_reviewer_agent` | `agents/perspective_reviewer_agent.md` |
| `devils_advocate_reviewer_agent` | `agents/devils_advocate_reviewer_agent.md` |
| `editorial_synthesizer_agent` | `agents/editorial_synthesizer_agent.md` |

## Reference Files

| Reference | Purpose | Used by |
|-----------|---------|---------|
| `references/review_criteria_framework.md` | Structured review criteria framework, differentiated by paper type | all reviewers |
| `references/top_journals_by_field.md` | Top journal lists for major academic fields (Journal-Fit Reviewer role calibration) | field_analyst, eic |
| `references/editorial_decision_standards.md` | Accept/Minor/Major/Reject criteria and decision matrix; §0 is the canonical per-mode decision authority table | eic, editorial_synthesizer |
| `references/statistical_reporting_standards.md` | Statistical reporting standards + APA 7.0 format quick reference + red flag list | methodology_reviewer |
| `references/quality_rubrics.md` | Criterion-bound narrative judgement for 7 review dimensions; every current live seat and Schema 6 package remains `NOT_CALIBRATED` because candidate-profile application is not wired | all reviewers |
| `references/review_quality_thinking.md` | Cognitive framework for review quality: three lenses (internal validity, external validity, contribution), common reviewer traps, calibration questions | all reviewers |
| `references/re_review_mode_protocol.md` | Full re-review verification logic (three-gate contract), R&R traceability output format, Socratic guidance after re-review | orchestrating layer; routed-seat Phase 1/2A calls; Phase 2B integration call |
| `references/guided_mode_protocol.md` | Guided mode dialogue flow, progressive revelation sequence, dialogue rules | all reviewers |
| `references/calibration_mode_protocol.md` | Calibration mode: explicit 3-paper directional tier plus the default 5–20-paper full measurement tier, Minor/Major boundary matrix, tier-scoped session disclosure | all reviewers |
| `references/review_panel_provenance_protocol.md` | Closed six-axis execution-provenance semantics, correlated-error disclosure, deterministic build/replay rules; no binary independence reduction | dispatcher, editorial_synthesizer, re-review consumer |
| `references/reviewer_sprint_prompt_source.md` | Canonical marked source for the five inline sprint-reviewer Phase 1/2 prompt fragments and the synthesizer protocol; runtime mirrors stay inline for bare dispatch and are exact-sync linted | five panel reviewers, editorial_synthesizer |
| `references/sprint_contract_protocol.md` | Sprint contract protocol: two-call paper-blind/paper-visible orchestration, conformance and synthesis checks | dispatcher, panel reviewers, editorial_synthesizer |
| `references/integration_guide.md` | Complete 9-step pipeline usage example | — |
| `references/changelog.md` | Full version history | — |

## Templates

| Template | Purpose |
|----------|---------|
| `templates/peer_review_report_template.md` | Review report template used by each reviewer, including Evidence Anchor Types |
| `templates/editorial_decision_template.md` | Editorial Decision Letter template, produced by `editorial_synthesizer_agent` in Phase 2 — not by the Journal-Fit Reviewer (#574 C2) |
| `templates/author_letter_template.md` | Author letter template: the review rewritten for the author in the user's language, after the package is complete (dispatching session, `full` mode, #1078) |
| `templates/revision_response_template.md` | Revision response template for authors (R→A→C format) |

## Examples

| Example | Demonstrates |
|---------|--------------|
| `examples/hei_paper_review_example.md` | Full review example: "Impact of Declining Birth Rates on Management Strategies of Taiwan's Private Universities" |
| `examples/interdisciplinary_review_example.md` | Cross-disciplinary review example: "Using Machine Learning to Predict University Closure Risk in Taiwan" |
| `examples/subclaim_decomposition_example.md` | Editorial-synthesis sub-claim decomposition on one compound weakness (§F.3.2 partial-evidence trap, #214; DA-row overlap #1098) |
