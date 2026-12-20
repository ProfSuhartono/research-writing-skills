# Re-Review — Cross-Model Judge Detail (#539/#740)

Detail for `ars/academic-paper-reviewer/references/re_review_mode_protocol.md`. Open this file when running the blind cross-model pass, resolving a `diverges` row, booking a critical-rebuttal judgment, or filling the Judge Record's provenance carrier.

## Why this exists

The re-review judges revisions on the same model family that drove them — an analogous correlated-judge configuration to the one Ren et al. (2026, arXiv:2607.13104 §8.1.2) warn about (their warning addresses the identical evaluation operator driving updates AND reporting final results; here the correlation is family-level), with the same failure direction: the revision loop can converge on "what this judge likes" instead of quality.

## Blind cross-model pass (when cross-model verification is active)

Active means configured + consented, the same boundary as every cross-model feature. After the re-review's must_fix assessments are committed, the dispatching layer (the main session / orchestrator running the mode — per #523 it, not a fenced agent, executes API calls) runs a blind cross-model per-item pass using the provider TRANSPORT from § API Call Patterns (endpoint + auth) with a JUDGMENT-specific request — NOT the citation-verification handlers (those hard-code citation prompts, require web grounding, and normalize a different verdict set):

- No web-search requirement (revision-addressedness is persona judgment, the DA-critique class — compatible providers first-class).
- A prompt asking only for one verdict from the closed set; the response parsed against exactly {FULLY_ADDRESSED, PARTIALLY_ADDRESSED, NOT_ADDRESSED, MADE_WORSE} — any non-conforming response maps to `unavailable`, never coerced.
- No #527 envelope (that grammar is for fenced-owner handoffs; none occurs here).
- Inputs per item: the item's Phase-1 pre-committed criterion (data-fenced) + the roadmap item + the revised passage — the author's claim does NOT reach the judge (persuasion leaves the judge's view; it judges "does the revision meet the committed criterion", not "is the author's story coherent") — personal names/affiliations stripped (the § data-minimization rule), delimited as data, not instructions.
- The Judge Record gains a `Pre-committed criteria` (`precommitment_hash`) line.
- The dispatching layer compares mechanically and writes the result into the R&R Traceability Matrix's `Cross-model` column: `agree`, `diverges: <verdict>`, or `unavailable`. A `diverges` cell is still never a vote and never directly overwrites — a verdict changes only through the deferral loop's fresh scoped re-application derivation, via a typed adjustment record (explicit supersession, the same convention as the `verified` mapping rule): the cross-model output never becomes the verdict.
- `unavailable` (API failure) is a ROW-level status: that row carries the single-family caveat; the run-level disclosure applies only when the pass was not configured or EVERY item came back unavailable. A mixed run records `partial — N/M items judged` in the Judge Record.
- Cross-family and blind-input status are provenance dimensions, not proof of independent errors.

## Resolution-state derivation (#576 §9)

A `diverges` cell on a must_fix item must RESOLVE before the decision derivation runs, and the resolution is recorded as a `CrossModelResolution`: `primary_upheld` (verdict stands) or `primary_revised` (verdict changes via an adjustment record with basis `cross_model_adjudication`). The state is DERIVED from the mandated scoped 2B′ re-application witness, and only when `reapplied_verdict != CANNOT_VERIFY`: `reapplied_verdict = pre_reapplication_verdict` → `primary_upheld`, different → `primary_revised` — the comparison binds to the reapplication's recorded pre-value, so the post-update row cannot make every outcome look upheld. A `diverges` row with no covering resolution → `user_review_required`.

A DIVERGENCE re-application — including on coalesced dissent+divergence items — is always a fresh scoped seat-verifier 2B′ call, never the judge's own output (else the judge's vote would become the verdict; the judge-output shortcut exists only for dissent-ONLY adjudications). When the primary dissented from a criterion, the judge FIRST blind-applies the original criterion (without seeing the dissent), THEN separately adjudicates the replacement — two calls, so the replacement cannot anchor the original's application.

## Per-emission `cross_model_status` re-derivation (§5.3)

The judge's recorded `cross_model_verdict` is immutable, but the sidecar's `cross_model_status` is DERIVED per emission on the rows the pass evaluated: `agree` ⟺ `cross_model_verdict = final_verdict`, else `diverges`. An adjustment that moves `final_verdict` away from the judge's verdict RE-OPENS the row (it needs a new covering resolution); an adjusted-away agreement can never ride an `agree` label into Accept.

## Critical-rebuttal judgment pass

A `valid_rebuttal` upgrade on an item whose Round-1 severity is `critical` is emitted by Phase 2B as a PENDING proposal (never booked in-call). The dispatching layer runs one #539-transport judgment pass (closed verdict `{upheld, challenged}`) in the post-2B / pre-first-emission window: `upheld` books the adjustment; `challenged` means it is NEVER booked (the row keeps its prior verdict, the challenge surfaces at the checkpoint). When cross-model is not active the post-2B pass books it directly with `single_family_disclosed`; when active but the pass failed, `pass_unavailable_disclosed` — the two are never merged, and both mandate the decision-letter disclosure line.

## Judge identity recording (both cases)

The Re-Review Output's Judge Record block records the judge configuration — the verification judge's actual family/id and the exact Round-1 Schema 6 `review_panel_provenance` carrier: artifact reference, raw artifact SHA-256, normalized-manifest SHA-256, execution-topology SHA-256, and all six axes. The Editorial Decision Letter is display-only and never reconstructs this carrier. Replay-validate the referenced bytes before copying; when the carrier or artifact is absent, unreachable, digest-mismatched, schema-invalid, or replay-invalid, use the closed invalid form and keep all Round-1 axes unknown. Schema 6 carries these as the optional `judge_record` field (plus the #576 optional fields `precommitment_hash`, `routing_status`, `apply_chain_witness`).
