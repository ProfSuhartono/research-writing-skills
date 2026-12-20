---
scenario: Major Revision decision, 5 items including a DA-CRITICAL, one item marked DELIBERATE_LIMITATION
mode: revision (within pipeline Stage 4)
demonstrates: Revision tracking, Response to Reviewers, and re-review leading to Accept
---

# Revision Recovery Example

This example follows a Major Revision decision through the Revision Roadmap, the Revision Tracking Template, and the Response to Reviewers letter to a re-review verdict of Accept with Minor Edits. Verbatim manuscript excerpts and the full response letter live in the detail files listed at the end.

## Context

**Paper**: "Augmenting Academic Advising: How AI-Driven Recommendation Systems Reshape Student Pathway Decisions in Research Universities" — 8,400 words (IMRaD), 52 references (APA 7.0). Pipeline state: Stage 2.5 (INTEGRITY) passed, Stage 3 (REVIEW) completed.

## Starting Point: Stage 3 Review Decision

Domain: Higher Education Technology / Student Affairs. Paradigm: post-positivism (mixed methods) — quantitative quasi-experiment plus semi-structured interviews.

Reviewers: Journal-Fit Reviewer (serialized source ID EIC), a *Journal of Higher Education* editor specializing in student success and retention; Reviewer 1, a quantitative methodologist (quasi-experimental design, causal inference); Reviewer 2, a higher education technologist (AI in student services); Reviewer 3, a sociologist of education (equity and access); and the Devil's Advocate, who challenges the core premise and surfaces overlooked counter-evidence.

`calibration_status: NOT_CALIBRATED`

| Dimension | Panel judgement | Decision-bearing basis |
|---|---|---|
| Originality | PARTLY_MEETS | The replacement framing overstates the gap and is challenged by the DA finding. |
| Methodological Rigor | DOES_NOT_MEET | The three-university sample cannot support the stated generalization and selection is unclear. |
| Evidence Sufficiency | PARTLY_MEETS | Relevant theoretical alternatives and required statistical reporting are missing. |
| Argument Coherence | PARTLY_MEETS | The central strawman weakens the question-to-contribution chain. |
| Writing Quality | MEETS | The manuscript is reviewable; paragraph-length concerns are non-core. |

The methodology, evidence, and framing criteria are unresolved and substantial but repairable, so the synthesis supports **Editorial Decision: Major Revision**.

### Revision Roadmap

| # | Issue | Reviewer | Type | Priority | Target section |
|---|-------|----------|------|----------|----------------|
| 1 | Sample limited to 3 universities; insufficient for claims about "research universities" as a category; selection criteria unclear | R1 | Major | must_fix | Methodology (Section 3) |
| 2 | Missing competing frameworks: Transformative Learning Theory (Mezirow, 2000) and Self-Determination Theory (Ryan & Deci, 2020) | R2 | Major | must_fix | Literature Review (Section 2) |
| 3 | Core premise "AI replaces human judgment in advising" is a strawman no serious scholar or practitioner holds | DA | DA-CRITICAL | must_fix | Introduction (Section 1) + Discussion (Section 5) |
| 4 | Table 3 lacks confidence intervals; Table 5 lacks effect sizes (Cramer's V) | R1 | Minor | should_fix | Results (Section 4) |
| 5 | Several Discussion paragraphs exceed 200 words; APA 7.0 readability concern | R3 | Minor | consider | Discussion (Section 5) |

## Revision Tracking

Revision Round 1, 2026-03-06. Previous decision: Major Revision. Target journal: *Journal of Higher Education*. Word count: 8,400 → 10,150 (+1,750). New references: +8. New figures/tables: 0 (2 tables reformatted). Outcome: 5 items — 4 RESOLVED, 1 DELIBERATE_LIMITATION, 0 unresolvable, 0 reviewer-disagree.

| # | Resolution | Location of change | Status |
|---|------------|--------------------|--------|
| 1 | Sample expanded 3 → 8 universities via secondary dataset integration; explicit selection criteria added (Carnegie R1/R2, geographic distribution, enrollment size bands); generalizability claims softened | Section 3.1 (para 1-3), Section 3.2 (new), Section 5.3 limitations | RESOLVED |
| 2 | New Section 2.3 integrates TLT and SDT through autonomy, competence, and relatedness; 5 new references | Section 2.3 (new, 850 words), Section 5.1 (para 3-4) | RESOLVED |
| 3 | "Replacement vs augmentation" binary replaced with an "augmentation spectrum" model; strawman replaced by the genuine tension between algorithmic efficiency and relational advising | Section 1 (para 3-5 rewritten), Section 5.1 (para 1-2 rewritten), Section 5.4 (new synthesis paragraph) | RESOLVED |
| 4 | 95% CIs added to Table 3; Cramer's V added to Table 5; interpretation footnotes added | Table 3, Table 5, table footnotes | RESOLVED |
| 5 | Most Discussion paragraphs restructured to 150-190 words; three retained at 210-220 words where splitting would disrupt a sustained multi-source argument | Section 5.1 para 2 (215 words), Section 5.2 para 4 (218), Section 5.4 para 1 (212) | DELIBERATE_LIMITATION |

Item 5's recorded reason: each retained paragraph integrates 3-4 sources, so splitting would force artificial transitions and weaken coherence. APA 7.0 gives a readability guideline, not a strict rule, and the 10-20 word excess is marginal; argument integrity takes priority. The choice is justified in the Response to Reviewers and acknowledged in the Limitations section.

## What Changed, Item by Item

Verbatim before/after excerpts, the full Section 2.3 text, new-reference citations, and both versions of Tables 3 and 5 are in `~/workspace/custom-skills/research-workflows-lite/ars/academic-paper/examples/revision_recovery_manuscript_changes.md`.

**Item 1 — sample.** The dataset grows from 3 universities (n = 1,247) to 8 Carnegie R1 (n = 5) and R2 (n = 3) universities (n = 3,812; treatment 1,946, comparison 1,866): five primary-data sites plus three secondary-data sites under data sharing agreements (IRB details in Appendix B). Selection is stratified purposive sampling on region (2 Northeast, 2 Midwest, 2 South, 2 West), enrollment size (3 large, 3 medium, 2 small), and deployment maturity (4 at 1-2 years, 4 at 3+ years); new Section 3.2 explains the rationale and excludes sites with under one year of deployment. Section 5.3 now bounds claims to U.S. Carnegie-classified research universities, and Table 1 profiles all eight institutions.

**Item 2 — theory.** New Section 2.3 (2 pages, 850 words) keeps TAM and Nudge Theory for adoption mechanics and adds TLT and SDT for the cognitive and motivational processes they miss. TLT frames an unexpected AI pathway recommendation as a "disorienting dilemma" prompting premise reflection (with Eschenbacher & Fleming's "productive dissonance" as the design analogue); SDT explains acceptance through autonomy, competence, and relatedness, including Niemiec & Ryan's finding that autonomy-supportive framing raises acceptance and satisfaction. Five references are added, and Section 5.1 applies SDT to the findings.

**Item 3 — DA-CRITICAL reframing (the most significant revision).** Sections 1 and 5.1 are rewritten around an augmentation spectrum: at one end AI surfaces data for human interpretation, at the other it shapes choices through defaults and nudges, raising the guidance-versus-coercion question. The hypotheses become H1 (AI-augmented advising improves completion and time-to-degree), H2 (improvement varies with interface influence), and H3 (decision-making agency moderates the acceptance-satisfaction link). The Discussion's centerpiece is now the H3 tension: high-influence interfaces (single default pathway) yield better short-term outcomes but lower perceived autonomy, while low-influence interfaces (multiple compared pathways) yield slightly lower outcomes but higher autonomy and satisfaction. A new Section 5.4 synthesis argues the right degree of influence is contextual (advisor ratios, advising culture). The title needs no change ("Augmenting" already implies non-replacement); the abstract is revised to spectrum language, with Lowenstein (2021) and Museus & Ravello (2010) added.

**Item 4 — statistics.** Table 3 gains 95% bootstrap CIs (5,000 iterations) for all four predictors (N = 3,812, R² = .34). Table 5 gains Cramer's V for all three chi-square tests (.07, .06, .05 — all small), with a Cohen (1988) footnote cautioning that significance at this sample size must be read for practical significance.

**Item 5 — paragraph length (DELIBERATE_LIMITATION).** 14 of 17 Discussion paragraphs are restructured to 150-190 words. Each retained paragraph (locations and counts in the tracking table) carries a sustained argument: H3 statistics plus interview data, the eight-institution ratio comparison, and the DA-response synthesis. The Limitations section acknowledges the APA 7.0 Section 3.08 guideline excess and the coherence reason for keeping them.

## Response to Reviewers

Manuscript No. JHE-2026-0287-R1, revision date 2026-03-06; revisions are marked in blue. Every item follows R-A-C format — Reviewer comment, Author response, Changes made with page references. Accepted items state what was done and why; the DELIBERATE_LIMITATION item states what was done (14/17 restructured), what was not done (3 retained), and why. The DA-1 response accepts the strawman finding in full and presents the spectrum reframing as the paper's substantive contribution. The complete letter, including each response's page-level change list, is in `~/workspace/custom-skills/research-workflows-lite/ars/academic-paper/examples/revision_recovery_response_letter.md`.

## Stage 3' Re-Review Verdict

Re-review (Loop 1/2) loads the reviewer skill in re-review mode and passes the revised draft, Response to Reviewers, original Roadmap, Editorial Decision Letter (#539), apply report(s) (#390), and the Round-1 Reviewer Configuration Cards for yardstick continuity. The Journal-Fit Reviewer verifies each roadmap item against the manuscript under the Traceability Rule; the panel is not re-convened and field_analyst is not re-run.

| # | Original issue | Verdict | Basis |
|---|---------------|---------|-------|
| 1 | 3-university sample | Adequate | 8 institutions, stratified criteria, softened claims, full Table 1, IRB documentation |
| 2 | Missing TLT/SDT | Adequate | Substantive 850-word Section 2.3, five peer-reviewed references, SDT applied in Section 5.1 |
| 3 | Strawman (DA-CRITICAL) | Adequate | Full reframing to the augmentation spectrum; the paper no longer argues against a position no one holds |
| 4 | Missing CIs / effect sizes | Adequate | Bootstrap CIs and Cramer's V added, with practical-significance caution |
| 5 | Paragraph length | Adequate (DELIBERATE_LIMITATION) | 14/17 restructured; three retentions justified and documented |

| Dimension | Pre-revision | Post-revision | Change |
|---|---|---|---|
| Originality | PARTLY_MEETS | MEETS | IMPROVED — spectrum framing establishes a defensible contribution |
| Methodological Rigor | DOES_NOT_MEET | MEETS | IMPROVED — expanded, bounded sample; clarified selection |
| Evidence Sufficiency | PARTLY_MEETS | MEETS | IMPROVED — theory, CIs, and effect sizes integrated |
| Argument Coherence | PARTLY_MEETS | MEETS | IMPROVED — question and conclusions share one substantive framing |
| Writing Quality | MEETS | MEETS | UNCHANGED — documented exceptions do not impair interpretation |

DA-CRITICAL before/after: framing moves from the replacement binary to the augmentation spectrum; the central question from "can AI replace advisors?" to "what degree of influence optimizes outcomes and agency?"; theory from TAM + Nudge to TAM + Nudge + TLT + SDT; the contribution from "augmentation beats replacement" to the autonomy-outcome tension by interface design and institutional context. DA verdict: CRITICAL → resolved.

The synthesizer rates revision quality as strong. Two non-blocking residual suggestions remain: S1, add a figure depicting the augmentation spectrum; S2, smooth the Section 2.2 → 2.3 transition with a signpost for TLT. With all decision-bearing criteria met and every SERIOUS/CRITICAL item resolved, the paper is cleared for finalization after minor edits: **Accept with Minor Edits**.

## Pipeline Continues

At the Stage 3' checkpoint (5/5 items addressed: 4 RESOLVED, 1 DELIBERATE_LIMITATION; four dimensions improved, Writing Quality unchanged), Accept routes the paper directly to Stage 4.5 (FINAL INTEGRITY), skipping Stage 4'. Suggestions S1 and S2 are handled in Stage 5 (FINALIZE). Progress stands at Research → Writing → Integrity → Review → Revision → Re-review done, Final Integrity next, Finalization pending. The user confirms: "Continue!"

## Key Takeaways

1. **DA-CRITICAL findings drive the most valuable revisions.** The strawman challenge forced a foundational reframing — from a binary no one disputed to a spectrum addressing a genuine gap — rather than surface polishing.
2. **DELIBERATE_LIMITATION is a legitimate status** when it has a principled reason (coherence over a readability guideline), a Limitations-section acknowledgment, and a transparent Response explanation. Re-review accepted it as reasonable.
3. **R-A-C keeps responses auditable.** Each response quotes the comment, answers it, and lists changes with locations; partial compliance states done / not done / why.
4. **Criterion improvements track to specific revisions.** Rigor improves through the sample and statistics, Evidence through theory and data, Originality and Coherence through the DA reframing — no total score is needed to inspect the changes.
5. **The tracking template is the audit trail.** Status, resolution, and location per item let re-review verify the Response against the manuscript item by item.

## Detail Files

- `~/workspace/custom-skills/research-workflows-lite/ars/academic-paper/examples/revision_recovery_manuscript_changes.md` — verbatim reviewer concerns, before/after manuscript excerpts for Items 1-3, the full Section 2.3 text, Item 2's five references, Tables 3 and 5 before/after, and Item 5's retained-paragraph justifications. Open with `muse.read` when you need the exact wording or numbers behind a summarized change.
- `~/workspace/custom-skills/research-workflows-lite/ars/academic-paper/examples/revision_recovery_response_letter.md` — the complete Response to Reviewers letter (JHE-2026-0287-R1) in R-A-C format with page references for every change. Open with `muse.read` when you need the exact response text for any item, especially DA-1.
