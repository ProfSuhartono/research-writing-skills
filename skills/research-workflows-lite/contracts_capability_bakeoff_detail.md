# Contracts detail: stage capability matrix and sealed promotion bakeoff

Detail for `ars/shared/contracts/README.md`. Open when changing capability claims or matrix rows, or the Promotion Bakeoff preregistration.

## Stage capability / evidence matrix (#745)

- `capability/stage_capability_matrix.json` (`stage-capability-matrix/1.0`) is the single machine-readable source for per-stage mechanism status, deterministic conformance, behavioral-evidence provenance, transport limits, and the maximum claim that evidence licenses.
- Behavioral statuses (`DESIGNED` / `NOT_RUN` / `MEASURED` / `MIXED` / `OUT_OF_SCOPE`) cannot collapse: an unrun eval can never carry a result, a measured row must carry full provenance (in-repo `eval_ref`, model, population, ISO date, result summary), and stale measurements require a visible staleness note.
- A measured row whose suite publishes `measurement-*.json` reports must bind the current one (date-equal, sibling supersession detected).
- `CI_GATED`/`TESTED` conformance must name existing lints/tests (`conformance_pinned_by`, D4-style).
- `claim_anchors` bind top-level capability sentences verbatim so rewording a claim without touching the matrix fails CI.
- `docs/STAGE_CAPABILITY_MATRIX.md` is GENERATED from the matrix (`scripts/check_stage_capability_matrix.py --render`) and byte-pinned by the same lint. The matrix indexes evidence, it does not create it: a row licenses at most its recorded `max_licensed_claim`, never more.

## Sealed Promotion Bakeoff preregistration (#789)

- `cross_model/promotion_bakeoff_sealed_commitment.schema.json` is the closed public pre-fleet carrier: campaign id, LF-normalized probe-set SHA-256, and the fixed 30-row aggregate composition only. It has no row, label, path, or free-text field in which the answer key can be exposed.
- `cross_model/promotion_bakeoff_sealed_reveal.schema.json` binds that immutable commitment to the post-fleet `probe_set.json` reveal.
- The standard-library checker `scripts/check_promotion_bakeoff_preregistration.py` validates the closed probe shape, strict Git introduction order, immutable history, canonical paths, worktree/index state, and detectable reuse across all local refs and every historical probe version. It rejects shallow history and unreadable historical objects; the sole 2026-08-19 unsealed grandfather is pinned to its canonical path, normalized digest, blob history, and file mode.
- Verification receipts enumerate every bound squash/cherry-pick reveal copy whose remote publication time must be witnessed after the fleet.

The checker proves repository evidence only. Remote publication time and fleet start/end time cannot be derived from local Git, so its receipt explicitly requires the public permalink, passing CI witness, and fleet-time bounds in the run report before a result is gate-eligible. The full operator lifecycle and claims boundary live in `ars/shared/cross_model_verification.md` § Promotion Bakeoff.
