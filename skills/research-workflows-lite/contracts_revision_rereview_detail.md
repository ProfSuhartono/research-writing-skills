# Contracts detail: non-ranking revision authority and re-review

Detail for `ars/shared/contracts/README.md`. Open when building or replaying a revision roadmap, patch, evidence bundle, drift disposition, or re-review chain.

## Non-ranking revision authority (#670)

The current reviewer-to-author revision family lives under `revision/`:

- `revision_roadmap.schema.json` — immutable reviewer-owned `revision-roadmap/1.1` (1.0 still readable), exact draft/manifest bindings, source-trace order, independent severity/obligation/cost/consequence, and proposed target scopes;
- `claim_surface_manifest.schema.json` — exact registered Claim Intent surfaces, raw UTF-8 spans, hashes, blocks, current rungs, and byte-identical equality between every protected surface and its referenced ClaimIntent `claim_text`;
- `author_adjudication_input.schema.json` and `author_adjudication.schema.json` — explicit session-author choices and the deterministic raw-hash-bound sidecar; and
- `integrity_correction_list.schema.json` plus the integrity authorization input/output schemas — proposal-only issues and explicit author approval of the complete exact patch SHA-256; and
- `revision_evidence_bundle.schema.json` plus the integrity receipt schema — a continuous local chain from exact integrity PASS through current review-write/no-op/integrity rounds to the final draft; and
- `claim_strength_drift_findings.schema.json`, `claim_strength_drift_disposition_input.schema.json`, and `claim_strength_drift_disposition.schema.json` — the E6 semantic finding set, transient exact raw-event artifact paths plus choices, and deterministic hash-bound disposition sidecar. Build and replay validation safely reopen every explicitly named regular non-symlink event file and recompute its raw SHA-256; a digest assertion alone is insufficient. The sidecar retains no event path or raw message. This byte binding does not authenticate source, content meaning, or actor identity.

`scripts/revision_roadmap.py` builds, validates, renders, and bundle-replays this family without a model, network, API, directory scan, or ambient clock. It opens only explicitly named local artifacts through containment, symlink, and read-once guards. Bundle validation reruns the pure current patch engine for every write round and requires byte-exact replay output to equal the named post draft; rewritten artifact/report hashes cannot substitute for authorized bytes.

The current patch schema accepts only format 1.1 and separates `review_roadmap` from `integrity_correction` authority. Registered claim replacements and declined-overlap collateral authority are exact and single-use. An integrity issue list grants no write by itself: apply requires a separate author sidecar whose explicit input already carries the exact proposed patch digest. Apply report 1.3 records the replayed witness and explicitly leaves unregistered semantic drift to E6 review. Once E6 reports a drift row, it has no ordinary advisory default: `scripts/claim_strength_drift_disposition.py` requires one explicit `restore`, `authorize_with_reason`, or `pause` choice per finding; only an all-authorized sidecar derives `authorized_to_continue`. The sidecar proves finding coverage and artifact binding, not semantic-detection completeness or scientific warrant. Patch 1.0 lives only under `patch/legacy/v1_0/` with its archived loader.

The current #576 `re_review/` family is version 1.1, uses `obligation_class`, hard-requires original/revised drafts, roadmap, author sidecar, and bundle, and copies author fields exactly into Schema 11. Version 1.0 is archived under `re_review/legacy/v1_0/`; mixed chains are invalid.

Spec: `docs/design/2026-08-10-670-non-ranking-revision-roadmap-spec.md`.
