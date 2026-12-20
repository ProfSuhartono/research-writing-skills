# Re-Review — Routing Grammar and Commitment Ledger Detail

Detail for `ars/academic-paper-reviewer/references/re_review_mode_protocol.md`. Open this file when normalizing `source_reviewer_labels`, or when running the Commitment Ledger Verification pass at Phase 2B.

## Verifier-routing label normalization (§10 grammar)

Each pre-commitment record carries `source_reviewer` (verbatim Schema 7 `reviewer` string) + `source_reviewer_labels` (normalized by the §10 grammar: strip parentheticals, then em-dash tails, then split on `{",", "/", ";", " and ", "&"}`, whole-token exact match into `{EIC, R1, R2, R3, DA}`; unrecognized tokens dropped, never guessed — an all-dropped non-empty string is a PARSE FAILURE, distinct from a legitimately empty list).

Within Phase 1 and Phase 2A, each must_fix/should_fix item's pre-commitment and verdict are produced UNDER its routed seat persona; the dispatch context includes the frozen Round-1 cards for exactly this reason, and `verified_by` records which seat verified each item. The dedicated integration call builds the matrix, runs Phase 2B, and derives the candidate decision under the closed rules; the checker recomputes it before surfacing.

Routing visibility is a DEDICATED run-level Judge Record `Routing` line (orthogonal to `Reviewer configuration`): `card_mapped` only when every routed must_fix/should_fix item's first non-DA label found its card seat; otherwise `[ROUTING-DEGRADED: unmapped labels — <payload>]` (payload names labels + item ids, plus `unparsed <item_id> "<raw>"` groups), `[ROUTING-DEGRADED: cards unparsable]`, or `[ROUTING-DEGRADED: no round-1 cards]`.

## Commitment Ledger Verification (Kong A1 / v3.11)

This step runs **for every Schema 11 row** (any obligation_class) that carries a non-empty `commitment_extracted` list from `revision_coach_agent` Step 3.5. It is independent of the must_fix/should_fix/consider verification — every parsed reviewer comment may produce commitments, and every commitment must be verified, regardless of the parent concern's obligation_class. Under the three-gate contract this pass runs at Phase 2B (its evidence source for `acknowledgment_only` IS the letter).

For each commitment, verify per-commitment `fulfillment_status`:

- `fulfilled` — the `required_evidence_type` is present and substantively addresses the `commitment_text`. Verification site depends on `required_evidence_type`:
  - For `new_section` / `new_figure` / `new_table` / `new_citation` / `methods_paragraph` / `discussion_paragraph` / `prose_edit` — verify against the **revised manuscript** at `revision_location`. `prose_edit` items (typo fixes, terminology clarifications, equation formatting, citation-style corrections) are sentence- or paragraph-level changes; verify the specific text at `revision_location` rather than expecting a new structural block.
  - For `acknowledgment_only` — verify against the **Response to Reviewers (Schema 8)** instead of the manuscript diff. `acknowledgment_only` items by definition do not require manuscript changes; expecting a manuscript diff would produce false `not-fulfilled` classifications. The response letter must explicitly acknowledge or address the commitment in writing.
  - For `other` — the evidence type is intentionally underspecified (escape hatch for genuinely uncategorizable commitments). Surface a soft **`EVIDENCE_TYPE_UNSPECIFIED`** advisory (advisory only, **not** a hard block): if `revision_location` is empty, prompt the author to specify it so the re-reviewer can verify; if `revision_location` is already populated, the advisory simply flags that the evidence type was left uncategorized — verify at the stated location. This is distinct from `COMMITMENT_GAP` (which fires on missing rationale for a non-`fulfilled` status); `EVIDENCE_TYPE_UNSPECIFIED` fires whenever `required_evidence_type == other`, regardless of `fulfillment_status`.
- `partial` — required evidence exists but does not fully address the commitment (e.g., experiment run on dataset Y when reviewer asked for dataset X; 3-seed std error when 5-seed was requested with rationale provided).
- `not-fulfilled` — required evidence is absent (rationale presence is a separate axis — see `COMMITMENT_GAP` rule below).
- `explicitly-rejected-with-rationale` — author has explicitly declined to address the commitment; status name implies rationale, but `unfulfilled_rationale` is still the field that carries the actual rationale text (per Schema 11 Validation rule).

For any commitment object with `fulfillment_status` ∈ `{partial, not-fulfilled, explicitly-rejected-with-rationale}` where the object's `unfulfilled_rationale` is empty or missing, surface a **`COMMITMENT_GAP`** entry in re-review output (advisory only, **not** a hard block — author retains final responsibility per `POSITIONING.md`). This mirrors the Schema 11 Validation rule: any non-`fulfilled` status requires a rationale on the same commitment object. Because `fulfillment_status` and `unfulfilled_rationale` are nested fields of the commitment object (not separate parallel lists), there is no index-walking step and no way to pair a status with the wrong commitment — the #268 desync failure mode is structurally absent.

**A populated `residual_action` alongside one or more commitment objects with `fulfillment_status: fulfilled` is not a contradiction.** `residual_action` operates at the concern level (forward-looking: what still remains for the whole concern), while `fulfillment_status` is per-commitment (carried on each commitment object). A concern can have some commitments fully fulfilled and still carry a concern-level residual action (e.g., the core ablation was added but the concern's broader generalization claim still needs a follow-up experiment flagged in `residual_action`). Do **not** raise a gap or inconsistency flag merely because `residual_action` is non-empty while one or more commitments are `fulfilled` — see `shared/handoff_schemas.md` Schema 11 `residual_action` convention (a).

This section is the verification analog of `revision_coach_agent` Step 3.5 (Kong A1). Per-commitment lifecycle gating is what closes the Kong §7.4.3 commitment-fulfillment gap.
