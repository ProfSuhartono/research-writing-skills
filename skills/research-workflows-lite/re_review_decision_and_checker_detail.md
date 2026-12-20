# Re-Review — Decision, Checker, and Next-Roadmap Detail

Detail for `ars/academic-paper-reviewer/references/re_review_mode_protocol.md`. Open this file when invoking the checker, handling a declined-only Major, or building the next roadmap from `previously_missed` new issues.

## Decision derivation tables

Derivation runs in three ordered steps; within each step, FIRST match wins. Declared order: `Accept < Minor Revision < Major Revision`.

**Step 1 — gates (abort / defer):**

| # | Condition | Outcome |
|---|-----------|---------|
| G0 | Input manifest incomplete or hash-mismatched | `[RE-REVIEW-ABORT: manifest_incomplete \| manifest_hash_mismatch]` |
| G1 | Any row (any obligation_class) where `final_verdict != phase2a_verdict` without an `adjustment_id` — a SILENT verdict change, the one unrecoverable state | `[RE-REVIEW-ABORT: criteria_drift]` |
| G2 | Any PENDING user-input state: (a) a tripped dissent bound while ANY dissent record lacks its own adjudication; (b) a must_fix `diverges`-derived row with no COVERING cross-model resolution; (c) a `pending` escalation exception; (d) an `original_upheld` adjudication whose mandated reapplication concluded `CANNOT_VERIFY` and has no user resolution | `decision_state: user_review_required` — matrix + pending items delivered, decision deferred |

**Step 2 — base decision (first match; total by construction):**

| # | Condition | Base |
|---|-----------|------|
| B1 | Any must_fix `MADE_WORSE` with driving-finding severity `critical`, OR any `regression`-attributed new issue with severity `critical` | **Major Revision** + `reject_recommended: true` |
| B2 | ≥ 50% of must_fix items in `{NOT_ADDRESSED, MADE_WORSE}` (zero must_fix items → B2 does NOT trigger) | **Major Revision** + `reject_recommended: true` |
| B3 | Any must_fix in `{NOT_ADDRESSED, MADE_WORSE, CANNOT_VERIFY}`, OR any `regression`-attributed new issue with severity `major` | **Major Revision** |
| B4 | Any must_fix OR should_fix `PARTIALLY_ADDRESSED` with `residual_obligation_class: must_fix` | **Major Revision** |
| B5 | Any must_fix `PARTIALLY_ADDRESSED` with `residual_obligation_class: should_fix \| consider`, OR `should_fix_addressed_rate < 80%`, OR any should_fix `MADE_WORSE`, OR any `regression`-attributed new issue with severity `minor` | **Minor Revision** |
| B6 | Residual (all must_fix `FULLY_ADDRESSED` incl. `addressed_by_rebuttal`; `should_fix_addressed_rate ≥ 80%`; no should_fix `MADE_WORSE`; no should_fix `PARTIALLY_ADDRESSED` with a `must_fix` residual; no regression-attributed new issues) | **Accept** |

**Step 3 — floors:** `decision_state = max(base, every approved escalation exception's mechanical_decision_impact)` under the declared order. Pending or rejected approvals contribute nothing.

## Deferral loop and reapplication witness

**Deferral loop (the ONLY place user input enters the derivation):** a pending user-answerable state never aborts and never races the checker — it DEFERS. Each iteration is atomic and ordered: the answer is recorded → any mandated scoped Phase 2B′ re-verification is dispatched and completes → the sidecar is re-persisted (`revision: n+1`, `supersedes_hash`) → the checker re-runs → the recomputed `decision_state` re-surfaces. The loop repeats until no pending state remains.

**Reapplication witness rule:** re-applying a criterion is a verification judgment the orchestrator must never make. Every `original_upheld` adjudication and every divergence resolution is witnessed by a `ReapplicationRecord` — from a scoped fenced 2B′ call (the Response Letter and all other items withheld) — with ONE exception: on a dissent-ONLY item under active cross-model, the judge's §9.3 blind application of the ORIGINAL criterion IS recorded as that adjudication's `ReapplicationRecord` (the judge-output shortcut — no extra call). Divergence rows — including coalesced dissent+divergence items — NEVER take the shortcut: their reapplication is always a fresh seat-verifier 2B′ call, because the judge's own divergent pass is the thing being examined and cannot double as the witness. A `CANNOT_VERIFY` reapplication resolves nothing — the row stays pending until the user accepts the fail-closed outcome or a re-examination succeeds.

## Rate, notes, and aborts

**`should_fix_addressed_rate`:** numerator = |should_fix items with `final_verdict ∈ {FULLY_ADDRESSED, PARTIALLY_ADDRESSED}`|; denominator = |should_fix items|; zero should_fix items → vacuously 100%. Computed over FINAL (post-2B) verdicts — safe because every adjustment is typed and evidence-bound. This deliberately REPLACES the ambiguous "at least 80% should have a response" reading: a numerator counting author explanations would let a persuasive letter buy the rate without manuscript change. A `NOT_ADDRESSED` item's author explanation is still recorded in the matrix; it does not count toward the rate.

Notes:

- `CANNOT_VERIFY` on a must_fix caps the decision at Major (B3): acceptance requires positive verification, and fail-closed beats benefit-of-the-doubt. On should_fix it counts against `should_fix_addressed_rate`; on consider it is recorded, not decision-driving.
- `MADE_WORSE` per obligation_class: must_fix → B1/B3; should_fix → B5 Minor floor (and it counts against `should_fix_addressed_rate`); consider → recorded, next-round seed, no decision effect.
- `previously_missed` and `indeterminate` new issues NEVER appear in Step 2 (goalpost guard) — only `regression` attribution can move the decision.
- consider items never affect any step (existing semantics, unchanged).
- `reject_recommended: true` (B1/B2, or a `research_integrity`-class approved exception) tells the user at the Stage 3' checkpoint that severity warrants considering abandonment — abandonment is the standing any-stage user exception, not a state-machine transition.

**Abort taxonomy:** `[RE-REVIEW-ABORT: <reason>]` with closed reasons `phase1_lint_failed`, `phase2a_lint_failed`, `phase2b_lint_failed`, `manifest_incomplete`, `manifest_hash_mismatch`, `criteria_drift`, `synthesis_mismatch`. Every abort is fail-closed: no decision is emitted, the pipeline surfaces the abort to the user at the Stage 3' checkpoint. Distinct from aborts, `decision_state: user_review_required` is a DEFERRED outcome — the matrix is delivered, the decision is not.

## Checker invocation (mandatory runtime step)

The governing contract family is `shared/contracts/re_review/{precommitment,verdict_record,traceability,input_manifest}.schema.json` + `scripts/check_re_review_synthesis.py` (`reviewer_re_review` was removed from the `sprint_contract.schema.json` enum; it is not a Schema 13 mode).

The orchestrating layer invokes `scripts/check_re_review_synthesis.py` with the current manifest, precommitment, verdict, traceability, immutable roadmap, exact `--author-adjudication`, exact `--revision-evidence-bundle`, and its explicit `--revision-evidence-root` immediately after Phase 2B persistence and BEFORE any outcome surfaces; ordered letter/report flags follow manifest presence. Re-run it on every deferral-loop iteration.

The checker hash-loads and fully replays the bundle, binds its final draft to the revised manuscript and its current round to the exact roadmap/author pair, then validates raw roadmap/base sidecar bindings and exact per-row author-field copies before deriving any decision.

## Declined items and the next roadmap (#927)

When `scripts/check_re_review_synthesis.py` reports `declined-only Major (#927)`, the Major comes only from must_fix items the author declined (`wont_address` or `not_on_point`) and the verifier judged `NOT_ADDRESSED`: counted as addressed, the decision would fall below Major. The verdicts and the decision stand.

Each such item enters the next immutable roadmap with a `proposed_targets` entry in the paper's limitations section (an existing limitations block with `replace_block`, or `insert_after` that section's last block; with no limitations section, `insert_after` the last block of the Discussion, or of the final body section when there is no Discussion, to start one) and a `suggested_action` to state the concern as a limitation. Its other targets stay; when it already targets that block, add the operation to that target instead of a second entry for the same block. The reviewer side proposes this alternative; the author authorizes it, or not, at the Stage 4' author checkpoint.

## `previously_missed` new issues — closed next-roadmap mapping

A `previously_missed` new issue (present in the original manuscript, missed in Round 1, anchored in BOTH versions) is reported and cannot escalate the decision. On a Major Revision it enters the next immutable roadmap through this CLOSED current mapping:

- `id = REV-PM-<n>`
- `source_refs = [{seat: found_by, channel: finding, ordinal: <n>, subclaim_ordinal: 0}]`
- description is `[PREVIOUSLY-MISSED: NEW-<n>] ` plus the frozen description
- reviewer is `found_by`
- `obligation_class = consider`
- `cost_scope = {kind: section, locator: <location_anchor section>}`
- `consequence_if_unaddressed = {code: reader_traceability_reduced, target: {kind: section, locator: <location_anchor>}}`; target section derives from `location_anchor`
- suggested action is "assess; address or record as a limitation"
- consensus is `SINGLE-VERIFIER`
- verification criteria require resolution or explicit limitation
- severity/evidence/confidence/competence copy the frozen record
- `proposed_targets` is the unique exact current block resolved from `location_anchor`, with the minimally applicable operation set; no unique block means the new roadmap cannot be emitted and must request reconciliation
- Legacy `type` is not emitted

On Accept/Minor the frozen records reach Stage 4.5 as sidecar cargo.
