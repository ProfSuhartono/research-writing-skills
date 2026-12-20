# Contracts detail: advisories and review-target binding

Detail for `ars/shared/contracts/README.md`. Open when running tortured-phrase screening, cross-document consistency, review-target resolution, or criteria consumer binding.

## Tortured-phrase screening (#660)

The #660 family is local, hash-bound, and advisory-only:

- `audit/tortured_phrase_snapshot.schema.json` defines the closed canonical `literal` / `all` / `any` / `near` AST and rule-level `exclude_if` grammar;
- `audit/tortured_phrase_snapshot_manifest.schema.json` binds the exact raw snapshot bytes, source/version/as-of metadata, preprocessing disclosure, zero unsupported rules, and rights; and
- `audit/tortured_phrase_advisory.schema.json` defines the replay-bound own-draft `HEURISTIC-ADVISORY` / `UNMEASURED` transcript.

`scripts/tortured_phrase_screening.py` accepts only explicitly named local snapshot/manifest and input paths. A snapshot is either user supplied or a repository-authored synthetic fixture. ARS includes no native PPS importer, fetch option, or redistributed PPS list content, and this path invokes no model, external API, human/model judge, ambient clock, file time, or network time. Snapshot SHA-256 covers the exact UTF-8 file bytes; required timestamps are explicit arguments.

The same runtime can return a new passport copy carrying `bibliographic-integrity-signal/1.2` rows for each cited title and abstract surface. A missing abstract is an explicit `not_checked` / `unresolved` `ABSTRACT_MISSING` row; a present whitespace-only abstract uses `ABSTRACT_EMPTY`. Consumers remain read-only and the enricher refuses in-place output. A detected row is only a phrase-list match requiring review; a zero match is not a clean certificate. No result establishes origin, paper-mill production, contextual validity, or accuracy, and no result creates a marker, terminal gate, replacement text, or automatic rewrite. All corpus rows render in the one canonical `Bibliographic Integrity Advisories` section.

Spec: `docs/design/2026-08-10-660-tortured-phrase-screening-spec.md`.

## Cross-document consistency advisory (#672)

The #672 family is a standalone replay-bound advisory:

- `passport/preregistration_artifact.schema.json` defines the persistent `preregistration-artifact/1.0` handoff sidecar;
- `audit/cross_document_source_manifest.schema.json` binds exactly the accepted manuscript plus the exact sidecar projection;
- `audit/cross_document_consistency_advisory_draft.schema.json` accepts the closed caller-supplied semantic observations;
- `evidence/evidence_row_v1_2.schema.json` binds their exact bilateral or trilateral evidence; and
- `audit/cross_document_consistency_advisory.schema.json` defines the canonical final `LLM-ADVISORY` / `UNMEASURED` carrier.

Only `scripts/build_cross_document_consistency_advisory.py` may build or update the preregistration sidecar. The non-shell research architect supplies only the explicit caller status and companion handle. Academic-paper intake and every pipeline handoff validate and carry the same sidecar and, when provided, the same companion bytes unchanged. The repository template is guidance, not evidence.

Finalization replays the sidecar, exact two-artifact manifest, accepted draft, optional preregistration companion, and every quote or checked scope before consuming observations. Methods absence requires an exact named counterpart scope. An undisclosed preregistration deviation requires a third exact manuscript disclosure-scope witness. Missing or unavailable inputs cannot become a no-listed result.

At the one mandatory Stage-5 entry checkpoint, #660 runs first and #672 second against the same accepted-draft artifact ID/SHA-256. Their carriers and failure semantics stay separate. #672 failure writes no output and produces only bounded `ADVISORY_UNAVAILABLE:<CODE>`; neither advisory changes Stage 4.5 or Stage-5 routing. Any manuscript revision stales both and requires both to rerun.

The final carrier has no score, pass/fail, gate, readiness, authorization, rewrite, ClaimIntent, consent/protocol duplicate, or clean-document meaning. Protocol: `shared/references/cross_document_consistency_advisory_protocol.md`. Spec: `docs/design/2026-08-10-672-cross-document-consistency-advisory-spec.md`.

## Review target contracts (#683)

The `review_target/` family keeps target selection author-owned and separates it from deterministic criterion resolution:

- `review_target_declaration.schema.json` — the closed author-confirmed discipline, exact venue/track/contribution-type (or explicit no-venue fallback), overlay, selection, precedence, and as-of input;
- `criteria_registry.schema.json` — the versioned four-part authority registry with criterion provenance, applicability/exclusions, freshness, and blocking policy;
- `review_criteria_source_receipt.schema.json` — the closed discriminated receipts for mutable-web semantic snapshots and immutable Git repository-head verification;
- `review_target_context.schema.json` — the pointer-only resolved profile, three independent outcome dimensions, parallel conflicts, fallback state, and stable digests.

`shared/review_criteria_registry.json` ships a bounded source-backed proving set for MSR 2027 Technical Papers Full Papers and ACM SIGSOFT's General and Repository Mining standards, alongside the field-general fallbacks. This is not a coverage claim: targets without an exact official profile remain unresolved, and the SIGSOFT rows remain advisory unless venue adoption is separately sourced. The executable exact-target declaration and hermetic source/digest checks live under `scripts/fixtures/review_target_context/` and `scripts/test_resolve_review_target_context.py`; the dated source audit is `audits/575-source-backed-proving-set-2026-08-24.md`. Mutable-page and immutable-repository verification receipts live under `shared/review_criteria_sources/`. The fixture models a hypothetical author-confirmed declaration; it is not a real-manuscript attestation. The registry release preserves its id, increments its version, and visibly rotates V1 resolved digests so consumers must explicitly rebind.

Resolve a declaration and optionally emit the Phase 0/1 Target Criteria Brief:

```bash
python scripts/resolve_review_target_context.py \
  --context declaration.json \
  --output review-target-context.json \
  --brief target-criteria-brief.md
```

The resolver is standard-library-only and opens only the named context and registry inputs. It never reads manuscript content, infers a venue, averages interdisciplinary criteria, or applies adaptive numeric weights. Spec: `docs/design/2026-08-08-683-review-target-context-spec.md`.

## Review criteria consumer binding (#684)

The #684 layer binds the #683 context across the three actual consumer classes without copying criterion prose or inventing a second resolver:

- `review_target/review_criteria_binding_manifest.schema.json` — the closed, pointer-only manifest with exact formative, internal-evaluator, and five-seat external-panel receipt roles;
- `review_target/constructive_review_findings.schema.json` — the closed Critical/Major finding sidecar with exact criterion pointers, typed manuscript anchors, separate scholarly/target relevance, honest remedies, costs/trade-offs, and author-choice boundaries.

Build, record, render markers, and validate with `scripts/review_criteria_binding.py`. The tool reads only explicit paths, hashes artifacts itself, and has no model/API/network/clock/ambient-scan path. The manifest is workflow-conformance authority only: it never supplies a severity, verdict, checkpoint, or author triage. Operational protocol: `shared/references/review_criteria_consumer_protocol.md`. Frozen spec: `docs/design/2026-08-11-684-review-criteria-consumer-binding-spec.md`.
