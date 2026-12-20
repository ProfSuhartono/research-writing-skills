# Re-Review — Output Template Detail

Detail for `ars/academic-paper-reviewer/references/re_review_mode_protocol.md`. Open this file when emitting the Verification Review Report. The machine-readable counterpart is the traceability sidecar (`shared/contracts/re_review/traceability.schema.json`) — Schema 11 prose remains the human surface; the sidecar is what the checker recomputes from.

## Socratic dialogue prompts (Major Revision coaching)

On Major Revision, Residual Coaching activates and the Journal-Fit Reviewer guides the user through this Socratic dialogue:

1. Gap analysis — "How many issues did the first round of revisions resolve? Why are the remaining ones hard to address?"
2. Root cause diagnosis — "Is it insufficient evidence, unclear argumentation, or a structural problem?"
3. Trade-off decisions — "Which ones can be marked as research limitations?"
4. Action plan — Plan revision approach for each residual issue

Maximum 5 rounds of dialogue; the user can say "just fix it" to skip guidance.

## Template

```markdown
# Verification Review Report

[Legacy runs ONLY: `[LEGACY-NO-CONTRACT]` as the first line]

## Judge Record (#539)

- **Verification judge**: [model family/id running this re-review — the session's own]
- **Round-1 panel provenance**: [`review-panel-provenance/1.0` artifact reference + raw `artifact_sha256` + `normalized_manifest_sha256` + `execution_topology_sha256` + six axes, copied from the Schema 6 carrier only after digest verification and replay validation; otherwise the closed invalid status/reason with all axes `unknown`]
- **Blind cross-model pass**: [ran — [family/id], see the Cross-model matrix column / partial — N/M items judged, [family/id] / not_configured / failed — [reason]; not_configured and failed apply the run-level same-family disclosure, partial applies it per unavailable row; this status is not a binary independence claim]
- **Pre-committed criteria**: [`precommitment_hash` of the Phase-1 artifact the verdicts were committed against — the fixed reference the cross-model judge received; legacy runs: "none (legacy — no contract)"]
- **Prompt/rubric surfaces**: [the re-review protocol's three-gate + decision-derivation sections used, by file reference; rubric/contract version]
- **Reviewer configuration**: [`round1_cards_reused` / `[YARDSTICK-REGENERATED: <original|revised> manuscript — <reason>]` — same two values as Schema 6 `judge_record.reviewer_configuration`]
- **Routing**: [`card_mapped` / `[ROUTING-DEGRADED: unmapped labels — <payload>]` / `[ROUTING-DEGRADED: cards unparsable]` / `[ROUTING-DEGRADED: no round-1 cards]`; orthogonal to Reviewer configuration]
- **Apply-report chain**: [`apply_chain_witness`: pass / fail / not_run_no_reports; original manuscript is hard-required]
- **Evidence seen by the judge**: [revised manuscript + original manuscript + Response to Reviewers (Phase 2B only) + Revision Roadmap + apply report(s) when present / list deviations]
- **Judging budget**: [approx. calls/tokens spent on verification, separate from generation]

[Single-family runs: include the disclosure line verbatim here — "This verification round ran on the same model family that drove the revisions; over-optimization to this judge's latent biases is possible (Ren et al. 2026, arXiv:2607.13104 §8.1.2)."]

## Decision
[Accept / Minor Revision / Major Revision / DEFERRED — user_review_required (pending items listed below)]

## Revision Response Checklist

### must_fix — Required Revisions

| Transport ref | Original Review Comment | Author triage | Author's Claim | Response Status | Revision Location | Verified? | Cross-model (#539) | Quality Assessment |
|---|------------------------|---------------|---------------|-----------------|-------------------|-----------|--------------------|--------------------|
| R1 | [Original text] | will_address | [What the author claims; "—" when letter absent] | FULLY_ADDRESSED | Section X.X | ✅ Yes | agree | Adequately addressed against committed evidence criteria |
| R2 | [Original text] | wont_address — [exact author reason] | [Author's stated position] | NOT_ADDRESSED | — | ❌ No | diverges: NOT_ADDRESSED | Decline is preserved; it grants no manuscript or claim authority |

Response Status vocabulary: FULLY_ADDRESSED / PARTIALLY_ADDRESSED / NOT_ADDRESSED / MADE_WORSE / CANNOT_VERIFY (fail-closed — Verified? maps FULLY→YES, PARTIALLY→PARTIAL, NOT_ADDRESSED→NO, MADE_WORSE→NO, CANNOT_VERIFY→CANNOT_VERIFY). Verdicts adjusted after Phase 2A carry their adjustment id in Quality Assessment. Cross-model cell vocabulary (must_fix rows only — the pass does not evaluate should_fix/consider, whose tables omit the column): `agree` / `diverges: <verdict>` / `unavailable` (dispatch failed — single-family disclosure applies) / `not_configured` (cross-model not active — every must_fix row carries it, single-family disclosure applies).

### should_fix — Suggested Revisions

| # | Original Review Comment | Response Status | Notes |
|---|------------------------|-----------------|-------|
| S1 | [Original text] | FULLY_ADDRESSED | -- |
| S2 | [Original text] | NOT_ADDRESSED | Author explanation: [reason — recorded, but does not count toward should_fix_addressed_rate] |

### consider — Nice to Fix

| # | Original Review Comment | Response Status |
|---|------------------------|-----------------|
| N1 | [Original text] | FULLY_ADDRESSED |

## New Issues (Discovered During Revision)

| # | Attribution | Severity | Location | Description |
|---|-------------|----------|----------|-------------|
| NEW-1 | regression / previously_missed / indeterminate | [Schema 6 severity] | Section X.X | [Description — frozen at Phase 2A commit] |

## Decision Rationale
[Rationale based on the checklist + the Decision Derivation steps; state which B-rule fired]

## Residual Issues (If Any)
[List unresolved items, suggest marking as Acknowledged Limitations]
```
