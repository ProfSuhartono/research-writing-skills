# Re-Review — Phase Record and Adjustment Detail

Detail for `ars/academic-paper-reviewer/references/re_review_mode_protocol.md`. Open this file when emitting Phase 1 pre-commitment records, Phase 2A verdict records, or Phase 2B adjustment records.

## Phase 1 pre-commitment record (`precommitment.schema.json`)

For each must_fix roadmap item — and each should_fix item in lighter form — the verifier emits a record that OPERATIONALIZES the inherited criterion:

- `inherited_criterion` — the Schema 7 `verification_criteria` text (verbatim) + the decision letter's Acceptance-criteria text when present (`letter_text`/`letter_item_ref`, must_fix items only — the letter template's Acceptance-criteria blocks cover Required Revisions alone; the `R<n>` ref is DERIVED from must_fix roadmap order, never chosen).
- `operationalization.fully_addressed` — the concrete manuscript evidence pattern that satisfies the inherited criterion (not "the author says so").
- `operationalization.partially_addressed` — what a genuine-but-incomplete fix looks like (must_fix items).
- `operationalization.made_worse_discriminator` — what distinguishes a regression on this item (must_fix items).
- `expected_change_surface` — where the fix is EXPECTED to manifest. Navigation hypothesis only (SD-10): a fix elsewhere that satisfies `operationalization.fully_addressed` counts; the surface exists so a cosmetic edit at the expected location cannot satisfy the item by position alone.
- `equivalence_policy: allowed` — equivalent fixes and evidence-backed disagreement are admissible.
- `source_reviewer` (verbatim Schema 7 `reviewer` string) + `source_reviewer_labels` (normalized per the §10 grammar in the routing-and-commitments detail file).

The operationalization must be derivable from Round-1 artifacts alone; a record whose operationalization references revision content fails lint.

**should_fix lighter form:** `operationalization.fully_addressed` only. The other should_fix verdict classes derive ON-criterion without per-item text: `PARTIALLY_ADDRESSED` = the manuscript change satisfies part but not all of the committed `fully_addressed` pattern (`residual_gap` still required); `MADE_WORSE` = the generic should_fix discriminator, defined once for the whole protocol: the revision degrades the item's subject relative to the ORIGINAL manuscript (not per item). Neither requires a dissent — they are derived from the committed pattern, not off-criterion. consider items get NO pre-commitment record.

## Phase 2A verdict record (`verdict_record.schema.json`)

- `verdict` ∈ `{FULLY_ADDRESSED, PARTIALLY_ADDRESSED, NOT_ADDRESSED, MADE_WORSE, CANNOT_VERIFY}` — for must_fix/should_fix items, assigned strictly against the Phase-1 operationalization, or through an explicit dissent record, never silently off-criterion; for consider items (no Phase-1 record exists), assigned directly against the un-operationalized level-1/2 criteria, recorded with `applied_criterion: not_precommitted` — consider stays decision-inert either way.
- `evidence_anchor` — typed anchor(s) into the REVISED manuscript (Schema 6 anchor grammar) for every verdict except `CANNOT_VERIFY`; `CANNOT_VERIFY` instead carries `cannot_verify_reason`.
- `change_summary` — what actually changed relative to the original manuscript (from diff/apply report + comparison), one sentence.
- `residual_gap` — REQUIRED for `PARTIALLY_ADDRESSED`: the concrete missing part, with a `residual_obligation_class` ∈ `{must_fix, should_fix, consider}` re-grading of what remains (feeds the decision derivation).
- `verified_by` — the routed seat.

New issues are recorded before the letter is read, because attribution must not be colored by the author's framing. The new-issue SET freezes at `[EVIDENCE-COMMITTED]` with checker-witnessed byte equality: Phase 2B may not add, remove, or edit new issues in any field.

## Phase 2B adjustment records (the relaxation boundary)

Every difference between a 2A committed verdict and the final matrix verdict MUST be carried by a typed adjustment record. Admissible bases (closed set):

| `basis` | Direction | Evidence requirement |
|---------|-----------|----------------------|
| `author_pointer_located_evidence` | upgrade | Manuscript-side typed anchor satisfying the Phase-1 operationalization; the letter told the verifier WHERE to look, the manuscript is what satisfies |
| `valid_rebuttal` | upgrade to `FULLY_ADDRESSED` (marker `addressed_by_rebuttal: true`) | The rebuttal's evidence rebuts the original finding on the merits; record the counter-evidence anchor (manuscript- or letter-side) |
| `scope_correction` | either direction | The letter reveals the 2A reading misidentified the item's target; re-verification against the correct target, manuscript-side anchor |
| `user_accepted_fail_closed` | to `CANNOT_VERIFY` only | The G2(d) acceptance: user accepts the fail-closed outcome of a `CANNOT_VERIFY` reapplication (typed `G2dAcceptance` record) — the ONLY basis that may land on `CANNOT_VERIFY`; `source_ref` = `"acceptance:<acceptance_id>"` (REQUIRED), `cannot_verify_reason` copied from the reapplication |
| `cross_model_adjudication` | either direction | A cross-model resolution concluded `primary_revised`, or a dissent adjudication concluded `original_upheld` and re-applying the ORIGINAL criterion changed the verdict; `source_ref` = `"reapplication:<reapplication_id>"` (REQUIRED) |

`source_ref` is a basis-DISCRIMINATED requirement (schema-enforced): REQUIRED with form `"reapplication:<id>"` iff basis is `cross_model_adjudication`, REQUIRED with form `"acceptance:<id>"` iff basis is `user_accepted_fail_closed`, and FORBIDDEN on every other basis (`author_pointer_located_evidence`, `valid_rebuttal`, `scope_correction` carry their evidence in `evidence_anchor`, not a record ref).

An assertion in the letter with no locatable manuscript evidence changes nothing. Commitment-axis outcomes (Kong A1, including `acknowledgment_only`) are recorded ONLY in the commitment fields and NEVER produce an adjustment record — the verdict axis and the commitment axis stay orthogonal.
