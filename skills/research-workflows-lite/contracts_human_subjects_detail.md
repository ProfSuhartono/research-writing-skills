# Contracts detail: human-subjects family

Detail for `ars/shared/contracts/README.md`. Open when working with committee correspondence, authority resolution, submission packets, pathway traces, or content-coverage advisories. The #665 administrative boundary applies throughout: these contracts never grant authorization, readiness, acceptance, or a determination.

## Committee correspondence (#668)

`human_subjects/committee_correspondence.schema.json` defines the standalone `academic-paper revision-coach` committee-correspondence variant. It binds every confirmed source comment to one concern record while preserving the entire UTF-8 letter byte-for-byte, including non-comment material. The contract carries multi-label actions, explicit authority/provenance, optional profile enrichment, fixed unresolved placeholders, the #665 administrative boundary, and no model priority or severity.

Validate a bundle with:

```bash
python scripts/check_committee_correspondence.py \
  committee_correspondence/<source-sha12>/concern_tracker.json
```

The checker recomputes file/segment hashes, contiguous byte coverage, exact comment-to-concern accounting, source order, full-permutation working views, and response-skeleton coverage. Spec: `docs/design/2026-08-08-668-committee-correspondence-spec.md`.

## Authority context (#666)

The `human_subjects/` authority family keeps selection explicit and separates three closed artifacts:

- `irb_context_record.schema.json` — the author-confirmed facts plus exact, axis-qualified profile and overlay pins;
- `authority_profile_registry.schema.json` — curator-owned, versioned, bounded profiles and row-local source anchors;
- `resolved_authority_context.schema.json` — a pointer-only, deterministic three-valued applicability trace and downstream gate.

V1 has exactly two axes: `review_ethics` and `data_protection`. Institutional and funder rules are additive overlays, never a third axis; display precedence cannot remove, merge, or satisfy a requirement. The shipped registry demonstrates the same contract with bounded US 45 CFR 46, Taiwan Human Subjects Research Act, and GDPR research subsets. It is not a completeness, compliance, pathway, exemption, or authorization claim.

Resolve an explicit context offline, lint the registry alone, or replay-check a serialized result before consuming it:

```bash
python scripts/resolve_human_subjects_authority.py \
  --context context.json \
  --registry shared/human_subjects_authority_registry.json \
  --output resolved-authority-context.json

python scripts/resolve_human_subjects_authority.py \
  --registry shared/human_subjects_authority_registry.json \
  --check-registry

python scripts/resolve_human_subjects_authority.py \
  --context context.json \
  --registry shared/human_subjects_authority_registry.json \
  --check-resolved resolved-authority-context.json
```

The resolver is standard-library-only, opens only named files, evaluates a closed Strong-Kleene predicate AST, never infers a jurisdiction, and rejects duplicate JSON keys and non-finite numbers. Protocol: `shared/references/human_subjects_authority_protocol.md`. Spec: `docs/design/2026-08-09-666-human-subjects-authority-contract-spec.md`.

## Submission-packet manifest (#667)

Two closed contracts define the deterministic packet layer:

- `human_subjects/submission_packet_inventory.schema.json` — an author-declared list of exact packet-relative files, byte digests, evidence bindings, responsible holder roles, declared structure metadata, waiver/exception claims, and caller-supplied authorization status; and
- `human_subjects/submission_packet_manifest.schema.json` — the pointer-only, replay-bound result with five structural status tokens, exact requirement and evidence pointers, independent #665 readiness/authorization fields, and the fixed non-authorization boundary.

The checker consumes a #666 authority result only after exact replay against its named context and registry. It filters to `submission_packet` consumer rows and uses only `evidence_expected` ids, artifact types, and holders. It never evaluates or copies `structured_expectations`, descriptions, or attachment prose; exact whole-row bytes are canonical-hashed only for replay integrity. It never infers a jurisdiction, grants a waiver, verifies institutional acceptance, or updates the caller-supplied authorization value. An evidence row is packet-owned only when both its exact obligated actor and exact expected holder occur in the declared packet-responsibility roles. Declared version, date, signature, and certificate metadata is syntax/internal-consistency only unless a separately versioned, source-backed mechanical expectation exists.

Once the authority and capability gates permit packet observation, every inventoried path retains a `DOCUMENTED` or `CONFLICTING` row for declared-vs-attached visibility, including extra files not consumed by the selected profiles. A closed gate leaves observations empty and does not open the packet root. Observation status alone does not change readiness; only an applicable packet-owned evidence entry can create a listed packet gap. The runtime rejects more than 512 copied consumer scopes, more than 4,096 entry or exclusion rows, and any final canonical manifest larger than 8 MiB, ensuring that every successful build can be replayed by the same CLI.

Build, replay-validate, or render a manifest offline with:

```bash
python scripts/build_submission_packet_manifest.py build \
  --inventory inventory.json \
  --packet-root packet \
  --context context.json \
  --registry shared/human_subjects_authority_registry.json \
  --resolved resolved-authority-context.json \
  --output submission-packet-manifest.json

python scripts/build_submission_packet_manifest.py validate \
  --manifest submission-packet-manifest.json \
  --inventory inventory.json \
  --packet-root packet \
  --context context.json \
  --registry shared/human_subjects_authority_registry.json \
  --resolved resolved-authority-context.json

python scripts/build_submission_packet_manifest.py render \
  --manifest submission-packet-manifest.json \
  --inventory inventory.json \
  --packet-root packet \
  --context context.json \
  --registry shared/human_subjects_authority_registry.json \
  --resolved resolved-authority-context.json
```

The authority triplet is all-or-none. An intentionally absent triplet produces an unresolved manifest without a default profile; a partial or mismatched triplet is a contract error. `render` requires the same inputs and exact replay, so a self-consistent but forged manifest digest is insufficient.

Protocol: `shared/references/submission_packet_manifest_protocol.md`. Spec: `docs/design/2026-08-09-667-submission-packet-manifest-spec.md`.

## Review-pathway rule trace (#669)

Two closed Draft 2020-12 contracts define the determination-adjacent trace:

- `human_subjects/review_pathway_trace_request.schema.json` binds caller-owned candidate question labels to an exact, complete partition of every selected-profile `pathway_trace` requirement; and
- `human_subjects/review_pathway_rule_trace.schema.json` carries matched, unmatched, and unresolved predicate work, profile-local alternatives, exact fact occurrences, responsible authority roles, exact requirement/anchor pointers, the fixed institutional result, and the #665 footer.

The standard-library-only builder first replays the exact #666 context, registry, and resolved artifact. It never invents a candidate name, profile, predicate, authority anchor, determination, probability, rank, or timeline. All selected profiles on both axes are accounted for, but candidates and alternatives stay profile-local. An unknown requirement fact remains unresolved; a missing profile halts without candidate rows at `JURISDICTION_UNRESOLVED`.

Build, replay, render, and lint only explicitly named artifacts:

```bash
python scripts/build_review_pathway_rule_trace.py build \
  --request pathway-trace-request.json \
  --context context.json \
  --registry shared/human_subjects_authority_registry.json \
  --resolved resolved-authority-context.json \
  --output pathway-rule-trace.json

python scripts/build_review_pathway_rule_trace.py validate \
  --request pathway-trace-request.json \
  --context context.json \
  --registry shared/human_subjects_authority_registry.json \
  --resolved resolved-authority-context.json \
  --trace pathway-rule-trace.json

python scripts/build_review_pathway_rule_trace.py render \
  --request pathway-trace-request.json \
  --context context.json \
  --registry shared/human_subjects_authority_registry.json \
  --resolved resolved-authority-context.json \
  --trace pathway-rule-trace.json \
  --output pathway-rule-trace.md

python scripts/check_review_pathway_output.py \
  --trace-json pathway-rule-trace.json \
  --rendered pathway-rule-trace.md
```

The banned-output lint is surface-scoped to those named generated files and permits a pathway term only in the exact candidate grammar. Successful replay or lint never changes a readiness, authorization, acceptance, verdict, checkpoint, or workflow gate. Protocol: `shared/references/review_pathway_rule_trace_protocol.md`. Spec: `docs/design/2026-08-11-669-review-pathway-rule-trace-spec.md`.

## Authority-profile content-coverage advisory (#681)

`human_subjects/content_coverage_advisory.schema.json` defines the closed final `content-coverage-advisory/1.0` carrier. It consumes a #667 manifest only after exact replay against the named inventory, packet root, #666 context, authority registry, and resolved context. It then binds explicit evaluator judgments to exact `structured_expectations[]` pointers and exact session-held artifact strings through `evidence-row/1.1` rows. The standard library finalizer is `scripts/build_content_coverage_advisory.py`.

The output layer is always `LLM-ADVISORY`, and its independent field is `advisory_coverage_status`. The finalizer copies deterministic packet status, readiness, caller-supplied authorization, institutional-acceptance boundary, authority/evidence pointers, and digests without changing them. A structural gap, external dependency, or waiver/exception boundary cannot be converted into a semantic missing-element finding. Applicability-false requirements remain excluded, and every profiled structured expectation is either explicitly checked or explicitly `not_checked`; missing session content never becomes an implicit negative result. An open authority/capability gate with an explicitly unprovided overlay selection preserves each selected base requirement as `APPLICABILITY_UNRESOLVED` without inspecting content; a fully closed gate has no exact requirement to report and is rejected.

The final carrier is deliberately marked `evaluation_status: UNMEASURED`. UNMEASURED is not a scored measurement row, and this feature makes no accuracy, coverage-improvement, or efficacy claim. The finalizer and renderer open only named inputs, perform no directory scan or retrieval, and invoke no model/API; the draft judgments and positive-row capture timestamps are caller-supplied advisory observations. Rendering first replays the deterministic manifest and every source-bound evidence row, so a self-consistent digest alone is insufficient. The carrier retains all rows, while one render call exposes only one explicit page of at most 25 evidence rows with deterministic navigation; there is no render-all mode.

Protocol: `shared/references/authority_content_coverage_advisory_protocol.md`. Spec: `docs/design/2026-08-09-681-authority-content-coverage-advisory-spec.md`.
