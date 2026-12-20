# Re-Review — Input Manifest and Producer Obligations Detail

Detail for `ars/academic-paper-reviewer/references/re_review_mode_protocol.md`. Open this file when emitting or checking the input manifest, handling an absent optional input, pairing patches with apply reports, or producing the Round-1 roadmap, author sidecar, or decision letter that re-review consumes.

## Input manifest (hash-bound, freshness-checked)

The dispatching layer emits current `input_manifest.schema.json` version 1.1 BEFORE Phase 1; its hash rides through the artifact chain. It carries exactly eleven keys. `original_manuscript`, `revised_manuscript`, `revision_roadmap`, `author_adjudication`, and `revision_evidence_bundle` are hard-required; absence, raw hash drift, or any mixed 1.0/1.1 artifact fails closed. The bundle already carries the exact matched round's pre draft, so a current caller or manifest cannot discard it to weaken regression or attribution evidence.

Other optional inputs retain visible absence policies:

- `response_to_reviewers` absent → Phase 2B runs claim-matching-empty (`authors_claim` = "—"); `acknowledgment_only` commitments keep their author-declared status but carry `[COMMITMENT-EVIDENCE-ABSENT: acknowledgment_only — no response letter]`.
- `editorial_decision_letter` absent → the criterion chain runs without its level-2 layer, `[CRITERIA-LAYER-ABSENT: no decision letter]` (the same degraded state, `[CRITERIA-LAYER-ABSENT: letter/roadmap ordinal mismatch]`, applies when the letter is present but its `R<n>` block sequence is non-contiguous against the roadmap's must_fix order).
- `round1_findings` absent → level-3 degrades to the Schema 7 transported fields, `[ROUND1-FINDINGS-ABSENT]`.
- `round1_config_cards` absent → `[YARDSTICK-REGENERATED]` path (the marker makes the continuity break visible to the decision-maker and the user instead of hiding it).
- A current apply report must be exactly format 1.3 with patch digest, replayed authorization witness, and the explicit E6 unregistered-claim boundary. Older reports require the archived legacy loader and are rejected by the current checker.
- `revision_patches[]` / `apply_reports[]` co-presence (the by-position pairing): the two arrays discriminate at the ARRAY level and travel together — `apply_reports` present with `revision_patches` absent or length-mismatched → `manifest_incomplete`, G0. `{present: false}` IS the canonical zero-reports encoding (⟺ the witness's `not_run_no_reports`). Each report's `patch_digest` must equal its paired `revision_patches[i]` entry's sha256 (content-bound, not order-trusted).

## Apply-chain witness

Current contract 1.1 hard-requires the original manuscript, and the ordered-chain rule yields the closed composite `apply_chain_witness ∈ {pass, fail, not_run_no_reports}` (precedence `fail > not_run_no_reports > pass`), carried in `DecisionInputs` and on the Judge Record's `Apply-report chain` line. `first_link_not_run` belongs only to archived 1.0 artifacts.

## Contract inputs and producer obligations

The checker consumes two Round-1 producer surfaces whose grammar is therefore a PRODUCER OBLIGATION, not a checker preference (the producing surfaces are the editorial synthesizer + decision-letter template at Stage 3):

- **Roadmap machine form:** validate the immutable reviewer-owned core against `shared/contracts/revision/revision_roadmap.schema.json`. It binds exact draft/manifest bytes, uses deterministic `source_refs` order, separates severity/obligation/cost/consequence, and proposes exact targets. It carries no author decision or display view.
- **Author sidecar:** the exact `author-adjudication/1.0` sidecar carries complete explicit author choices and authority (checker-only, never a criterion input); validate the exact raw-hash-bound sidecar and copy `author_triage`, conditional reason, targets, and claim authorizations into Schema 11 without inference. A user display permutation is presentation-only.
- **Letter grammar:** Required Item Details carry contiguous `R<n>` transport references derived from immutable source order filtered to `must_fix`, never author view or triage.
