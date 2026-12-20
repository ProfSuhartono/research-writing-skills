# Detail — Anti-Patterns and Quality Standards

Open this file with `muse.read` before drafting (Phase 4), peer review (Phase 6), or
formatting (Phase 7). The main `WORKFLOW.md` keeps the IRON RULES and a short standards
summary. This file holds the full anti-pattern table and the numbered quality standards.
Writing diagnostics detail: `references/writing_quality_check.md` (context-sensitive
judgment prompts, not quotas, #825).

## Anti-Patterns

| # | Anti-Pattern | Why It Fails | Correct Behavior |
|---|-------------|-------------|------------------|
| 1 | **Vague default vocabulary** | "delve into", "crucial", "it is important to note" are usually less precise than the discipline's own term | Use discipline-specific vocabulary; see `references/writing_quality_check.md` (diagnostic, not a ban) |
| 2 | **Em dashes that interrupt the argument** | A parenthetical aside that breaks the sentence's logic costs the reader more than it adds | Use parentheses, commas, or restructure the sentence when that reads better |
| 3 | **Throat-clearing openers** | "In this section, we will discuss..." adds no information | Start with the claim or finding directly |
| 4 | **Padded or overloaded paragraphs** | A paragraph stretched or split to meet a preset length hides where the argument actually turns | Give each paragraph the space its point needs; do not pad, split, or vary length to satisfy a template |
| 5 | **⚠️ IRON RULE: Fabricated citations** | Inventing plausible-sounding references that don't exist | Every citation must be verified via DOI or WebSearch; see `ars/academic-pipeline/agents/integrity_verification_agent.md` |
| 6 | **Sycophantic revision** | Accepting all reviewer feedback without critical evaluation | Use REVIEWER_DISAGREE status when the reviewer is wrong; justify with evidence |
| 7 | **Scope creep during revision** | Adding unrequested sections/analyses to "improve" the paper | Revision addresses reviewer concerns only; new content requires explicit user approval |
| 8 | **Ignoring failure paths** | Continuing despite desk-reject signals or fatal methodology flaws | Check `references/failure_paths.md`; invoke F11 Desk-Reject Recovery when triggered |

## Quality Standards

Re-check conflict handling: see `WORKFLOW-detail-checkpoints-revision.md` (conflicts go to
Items Flagged for Review and may proceed to handoff, #1071).

### Writing Quality

1. **Every claim must have a citation** or be supported by the paper's own data — or, for
   #548 absence/novelty claims, carry documented-search provenance plus the named nearest
   prior work where one exists (the explicit absence-of-adjacent-work statement suffices
   otherwise; no source can cite an absence).
2. **Zero citation orphans** — in-text citations ↔ reference list must match exactly.
3. **Consistent register** — academic tone appropriate for the discipline.
4. **Logical flow** — clear transitions between paragraphs and sections.
5. **Word count compliance** — within ±10% of target, and never above the PCR `Word Ceiling`
   when one is set.

### Bilingual Abstract Quality

6. **Independent writing** — the two abstracts of the run's declared pair (default zh-TW and
   EN) are independently composed, NOT mechanical translations.
7. **Structural alignment** — both abstracts cover the same key points in the same order.
8. **Keywords** — count per language from the regime table in
   `references/abstract_writing_guide.md`, reflecting the paper's core concepts.
9. **Word count** — per the regime table in `references/abstract_writing_guide.md` for the
   run's declared pair and paper type (no figure restated here).

### Citation Quality

10. **Format compliance** — 100% adherence to the selected citation style.
11. ⚠️ IRON RULE: **DOI inclusion** — every source with a DOI must include it; every citation
    must be verified via DOI or WebSearch.
12. **Currency** — flag sources older than 10 years (unless seminal works).
13. **Self-citation ratio** — flag if >15%.

### Peer Review

14. **Five criterion-bound dimensions** — Originality, Methodological Rigor, Evidence
    Sufficiency, Argument Coherence, and Writing Quality; report categorical judgements with
    evidence and no numerical aggregation.
15. **Actionable feedback** — every criticism must include a specific suggestion.
16. **Max 2 revision rounds** — when the user picks Option A, unresolved items become
    Acknowledged Limitations (Checkpoint Rule 6 in `WORKFLOW.md`).

### Mandatory Inclusions

⚠️ **IRON RULE**: Every paper MUST include: Data Availability Statement, Ethics Declaration,
Author Contributions (CRediT), Conflict of Interest Statement, Funding Acknowledgment.

17. **AI-use reporting** — normal `full` / `format-convert` flows include the existing
    generic AI tool-usage statement; standalone `disclosure` mode instead follows the
    selected venue applicability/status or policy-anchor rendering contract.
18. **Limitations section** — explicitly discuss study limitations.
19. **Ethics statement** — when applicable (human subjects, sensitive data).
