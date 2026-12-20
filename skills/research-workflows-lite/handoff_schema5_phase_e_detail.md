# Handoff schemas detail: Schema 5 Phase E, evidence rows, E6 drift, deferred trajectory

Detail for `ars/shared/handoff_schemas.md` Schema 5. Open when producing or consuming an Integrity Report's Phase E claim-registry coverage, evidence rows, claim-strength drift findings/disposition, or when checking whether a criterion trajectory may be emitted.

## Phase E Claim Registry coverage (#737)

Current producers MUST populate `phases.E_claims.claim_registry_coverage`.
`status: completed` is lawful only when the pointed
`claim-registry-coverage/1.0` bytes have been replay-validated against the exact
raw draft and exact serialized `claim-registry/1.0` named by its two hashes;
the summary count must equal the replayed report. `not_run`, `invalid`, missing
pointer/hash, stale binding, or replay failure emits
`E1-COVERAGE-UNRESOLVED` and closes the integrity checkpoint. These states do
not mean zero candidates. Historical reports may lack the field, but absence is
legacy/unknown rather than current conformance. Even a completed zero-gap row
retains `semantic_extraction_coverage: not_machine_detectable`.

## Phase E Evidence Rows (#656)

`phases.E_claims.evidence_rows[]` is the persisted Phase E evidence view. Each
item MUST validate against
`ars/shared/contracts/evidence/evidence_row.schema.json` with
`schema_version: evidence-row/1.0` and
`surface: phase_e_claim_verification`. The current
`integrity_verification_agent` producer MUST use `scripts/evidence_rows.py` to
build and validate the rows; prompts and consumers MUST NOT hand-author a
parallel row shape or provenance vocabulary.

Emit one persisted row per `(claim_id, ref_slug, anchor)` tuple selected by
Phase E. A claim with multiple cited sources therefore emits multiple rows, and
an anchorless selected tuple emits its explicit empty-state row. Preserve the
producer's complete row order: there is no total row cap, silent truncation,
deduplication, or conversion of row counts into distinct-claim counts.
`E_claims.checked`, `E_claims.verified`, `distortions[]`, Phase E verdicts, and
the existing integrity gate remain claim-level and unchanged.

For reports produced after #656, the producer always emits `evidence_rows`;
when no tuple was selected, the explicit value is `[]`. Current-producer
omission is a contract failure. A positively identified pre-#656 Schema 5 report
may omit the field only for explicit legacy read compatibility; consumers use
`--allow-legacy-absence` and display
`LEGACY — EVIDENCE ROWS UNAVAILABLE`. Missing shape alone is not legacy proof,
and render fails without the flag. Legacy absence is not an empty successful
check, MUST NOT manufacture an excerpt, and does not retroactively alter the
historical verdict or gate result. Current producers may never use the flag.

The full array travels inside the existing Integrity Report handoff. Rendering
requires the explicit source texts to replay-validate every source-bound
persisted row. The producer writes them as files named by
`source_file_name(ref_slug)` into the folder the orchestrator names and records it in
`evidence_source_dir`, which is `null` when no row is source-bound; the
checkpoint reads them with `scripts/evidence_rows.py --source-dir`, so a
producer run as a subagent can still be rendered (#933); the default and maximum page size are 25,
there is no `--all` mode, and a checkpoint request renders only its requested
page with deterministic page navigation. Rendering
performs no display-time retrieval, ambient filesystem/network/API/model call,
extraction, state derivation, or cache lookup. Replay may recompute the strict
once-decode and hashes, but never decodes stored display text again or changes
the row. Building, validating, persisting, or
rendering these rows does not write or infer `human_read_log` state.

For current reports, distinct row `claim_id` count equals `E_claims.checked`,
distinct claims with verdict `VERIFIED` equal `E_claims.verified`, and every row
for one claim repeats the same claim object and verdict. The E1 Claim Registry
remains authoritative for exact selected-tuple completeness.

## Phase E6 Claim-Strength Drift Findings and Disposition

`phases.E_claims.claim_strength_drift_findings` is a pointer, not a second copy
of E6 rows. Its exact local artifact validates against
`ars/shared/contracts/revision/claim_strength_drift_findings.schema.json`; the
consumer reopens only the named file, verifies `artifact_sha256`, and then
validates its exact final-draft and Revision-Evidence Bundle bindings. A current
producer emits the companion even when E6 is legitimately skipped for lack of
revision evidence (`status=skipped_no_revision_evidence`, null bundle hash,
empty findings). Pre-contract reports may lack the pointer only as explicit
legacy history; absence must not be interpreted as a completed no-drift check.

When the finding set contains one or more `ADV-E6-*` rows, the Stage 2.5/4.5
checkpoint also produces a separate
`claim-strength-drift-disposition/1.0` sidecar using
`scripts/claim_strength_drift_disposition.py`. The sidecar binds the exact
finding-set bytes, draft, and revision bundle and records one action plus
one runtime-recomputed raw session-event digest per row. The transient input
names one absolute run-local event-artifact path per disposition; those files
stay outside the repository. Build and replay validation safely reopen the
exact regular non-symlink files. The sidecar carries event ids, digests, and
honest unauthenticated provenance, but no path or raw message. It travels with
the Integrity Report but does not mutate the report or producer-owned finding set.
`pipeline_action=authorized_to_continue` is legal only when every row is
`authorize_with_reason`; `restore_required` and `paused` do not authorize the
current draft to advance. No generic checkpoint confirmation or ordinary
advisory default substitutes for this sidecar.

The contracts make reported E6 rows, artifact bindings, one-to-one event
references, and disposition routing replayable. A 64-hex assertion alone is
insufficient: build and `validate` both recompute SHA-256 from explicitly named
raw event bytes, and missing, changed, symlinked, duplicate, or extra mappings
fail closed. This is byte identity, not event authenticity. The runtime cannot
authenticate the source, interpret what the bytes mean, or prove who produced
them. E6 detection remains semantic and may be model-mediated; neither schema
nor validator proves complete detection, semantic correctness, author identity,
or scientific warrant.

## Deferred Criterion Trajectory Structure (not a current Schema 5 field)

The integrity agent does not judge manuscript quality and MUST NOT mint a
criterion trajectory. The shape below is retained as a design target for a
future Stage 3' Schema 6 field or separately validated re-review sidecar. No
current producer emits it, and current consumers must not treat its absence as
an empty or successful comparison. Stage 3' continues to use its existing
item-level traceability contract and the orchestrator's explicit narrative
regression check.

```
criterion_trajectory: {
  round: integer,          // revision round number (1 or 2)
  dimensions: {
    <dimension>: {
      previous_judgement: enum,  // EXCEEDS/MEETS/PARTLY_MEETS/DOES_NOT_MEET/NOT_ASSESSED
      current_judgement: enum,
      change: enum,              // IMPROVED/UNCHANGED/REGRESSED/NOT_COMPARABLE
      previous_evidence: list[evidence_anchor],
      current_evidence: list[evidence_anchor],
      rationale: string,
      decision_bearing: boolean
    }
  },
  unresolved_decision_bearing_regressions: list[string],
  early_stop_eligible: boolean,
  early_stop_rationale: string
}
```

**Compatibility**: readers may preserve an older `score_trajectory` or
experimental `criterion_trajectory` object as opaque historical metadata, but
current producers must not emit or interpret it. The orchestrator performs a
criterion-local narrative regression check and uses `NOT_COMPARABLE` when the
criteria or evidence base changed; it does not fabricate this machine object.
