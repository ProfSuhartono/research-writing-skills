# Contracts detail: evidence rows, claim registry, and review-panel provenance

Detail for `ars/shared/contracts/README.md`. Open when building, validating, caching, or rendering evidence rows; when checking claim-registry coverage; or when emitting review-panel provenance.

## Claim registry and coverage (#737, under #656)

`evidence/claim_registry.schema.json` (#737) is the closed E1 population contract: exact raw-draft hash plus exact UTF-8 byte span and equal text for every registered claim. `claim_registry_coverage_report.schema.json` is the deterministic, replay-bound gap report emitted by `scripts/claim_registry_coverage.py`; it binds exact raw draft and serialized registry hashes and joins only those exact spans. It covers citation-bearing and quantitative candidate sentences only. Its finite grammar includes common Markdown/numeric/author-year/Pandoc/inline-reference citations plus unit-bearing numbers, p-values, `N=...`, and common effect-size/ratio notation; unrecognized scholarly syntax remains possible. The report always records `semantic_extraction_coverage: not_machine_detectable`; it cannot certify that every substantive claim was extracted into E1. Consumers replay the report against both inputs; absence, stale bindings, or validation failure are unresolved execution states, never a zero-gap result.

## Review-panel provenance (#740)

`reviewer/review_panel_provenance_input.schema.json` records actual seat-level observations; `reviewer/review_panel_provenance.schema.json` is the closed, replay-derived artifact built by `scripts/review_panel_provenance.py`. Both are closed to `reviewer_full`, bind the exact raw-byte digest of `reviewer/full.json`, and require the ordered `EIC`, `R1`, `R2`, `R3`, `DA` roster. Actual execution observations remain nullable and are never filled from those seat labels. The artifact keeps role separation, within-panel invocation context separation, peer-output blinding, model-family diversity, provider diversity, and accountable-human diversity as six separate `true` / `false` / `unknown` axes. `fresh_context_scope: within_panel_attempt_only` makes explicit that no cross-attempt history is checked. Missing facts remain unknown, same-family or family-unknown execution carries a fixed correlated-error disclosure, and no persona-derived binary independence field is admitted.

`reviewer/review_panel_provenance_carrier.schema.json` is the exact closed Schema 6 valid/invalid union. The valid branch is accepted only after the runtime hashes the referenced artifact's exact raw bytes, validates and replays it, and compares the normalized-manifest digest, execution-topology digest, fresh-context scope, and six axes. The invalid branch admits only `absent|unreachable|digest_mismatch|schema_invalid|replay_invalid`, forces all axes to `unknown`, and carries no path or digest. `reviewer_full` must emit one branch; the other closed modes must omit the field. Use `scripts/review_panel_provenance.py validate-schema6` for mode-scoped presence and replay validation.

## Evidence row 1.0 (#656)

`evidence/evidence_row.schema.json` defines the closed `evidence-row/1.0` carrier for evidence shown at human-adjudication checkpoints. V1 has one consumer discriminator, `surface: phase_e_claim_verification`: the Stage 2.5/4.5 Phase E Claim Verification Report persists one row per `(claim_id, ref_slug, anchor)` at Integrity Report `phases.E_claims.evidence_rows[]`. The array is additive: a positively identified pre-#656 report may omit it and, only with `--allow-legacy-absence`, renders exactly `LEGACY — EVIDENCE ROWS UNAVAILABLE`; missing shape alone is not legacy proof and never means that evidence was checked. The opt-in Stage 4→5 `claim_audit_results[]` contract is a separate lifecycle and is unchanged.

The one evidence-state vocabulary is:

- `verified_exact_match` — a once-decoded writer `quote` anchor matched the exact session-held source string;
- `agent_extracted` — a `page`/`section` passage selected by the auditing agent, also exact-substring checked, but labeled non-authoritative because passage selection is agent judgment;
- `unconfirmed_anchor` — session source was present but the writer's decoded quote did not match it;
- `not_checked`, `source_missing`, `access_failed`, `retrieval_failed`, and `anchorless` — explicit empty states. V1 maps `paragraph` to `not_checked` and `none`/a missing marker to `anchorless`.

These states describe excerpt provenance/availability only. They never compute or change the independent Phase E `verdict`, issue severity/count, or PASS/FAIL decision. Viewing a row is not reading the source: the runtime never reads or writes `human_read_log`, never invokes `/ars-mark-read`, and never affects LOW-WARN/read-scope promotion.

`scripts/evidence_rows.py` is the standard-library-only normative runtime:

```python
strict_percent_decode(value)
build(row, session_source_or_none, *, extracted_text=None,
      failure_state=None, cached_row=None)
validate(row, session_source_or_none=None)
paginate(rows, page=1, page_size=25)
render_markdown(rows, page=1, page_size=25, *, session_sources=None)
render_html(rows, page=1, page_size=25, *, session_sources=None)
```

The decoder is strict UTF-8 and runs exactly once (`+` is not a space; `%2520` becomes the literal `%20`). Positive excerpts must be an exact contiguous substring of the explicitly supplied session source. Quote anchors and excerpts are each capped at 25 words by whitespace split and 1000 Unicode code points. `source_content_sha256` hashes the exact session source encoded as UTF-8 with no Unicode, whitespace, or newline normalization; `source_artifact_sha256` hashes optional raw artifact bytes and never substitutes for the content hash. UTF-8 byte offsets bind an excerpt to the content hash. `row_sha256` covers canonical JSON for the complete row except the digest field itself. It is an unkeyed integrity checksum, not a signature or independent proof of provenance. Source-bound trust is established by replaying the row against explicitly supplied session source text. Direct Python `validate(row)` without its optional source argument checks only closed shape, cross-fields, and self-contained integrity; it does not prove source provenance.

Cache keys bind schema/surface, claim and citation identity, source-content hash, decoded anchor, resulting state, and (for `page`/`section`) the candidate excerpt hash. A key match is replay-validated against the current session source before reuse. Hits preserve the original excerpt and `captured_at`, then set `cache.status: hit` and recompute `row_sha256`. Claim/source/content/candidate drift is a miss. A corrupt candidate is ignored and rebuilt from current explicit inputs; it is never returned as a hit. Current explicit failure states win without reading cached evidence; failure/empty states are never cached.

Renderers are pure functions over persisted rows plus the explicit in-memory `session_sources` mapping supplied by their caller. Every source-bound row must have a matching `ref_slug → exact source text` entry and is replay-validated before anything is displayed; missing or drifting text fails closed. Empty-state rows need no source map. For V1 rows, the CLI's `--source-dir` builds the mapping from the files named by `source_file_name(ref_slug)` that source-bound rows name in one folder, read as exact UTF-8 bytes, and opens no other file (#933). The renderer does not accept or follow a source pointer, URL, DOI, retrieval client, model, cache, or read ledger. Integrity validation checks the stored encoded/decoded-anchor relationship; display does not decode or alter the stored anchor again. Markdown and HTML external strings are rendered inert, including percent-decoded markup, table delimiters, bare URLs/email, newlines, all Unicode `Cc`/`Cf` controls, and U+2028/U+2029. A render page contains at most 25 rows, preserves document order, reports total/page bounds and deterministic previous/next/explicit-page navigation, and never silently truncates. There is intentionally no `--all`; any number of persisted rows remains accessible by page.

For any Integrity Report wrapper with `evidence_rows` present, the adapter requires integer `E_claims.checked` and `E_claims.verified`; it checks that unique evidence `claim_id` count equals `checked`, unique `VERIFIED` claim count equals `verified`, and every row sharing a claim ID carries the same claim object and claim-level verdict. Thus `checked > 0` with an empty present array fails. Raw single-row and row-array inputs remain valid standalone runtime inputs. Only an absent `evidence_rows` field is legacy-compatible. Exact omission of a selected `(claim_id, ref_slug, anchor)` tuple cannot be proved from this wrapper alone because the E1 selected-tuple registry is not machine-carried here; the current producer must enforce that completeness before handoff.

Rows containing an excerpt or decoded quote anchor default to `session_only`/`not_assessed`. Only an explicit user declaration may set the paired `user_confirmed_shareable`/`user_declared_authorized` values. The length limit is data minimization, not a licence, copyright exception, or publication right; exported reports must retain the row handling label/caveat or strip the external text.

Validate persisted rows or render exactly one page. On both CLI commands, any source-bound row requires replay from an explicit `ref_slug → source text` JSON map, or from a folder of per-source text files (#933; V1 rows only):

```bash
python scripts/evidence_rows.py validate evidence-rows.json \
  --source-map session-sources.json

python scripts/evidence_rows.py render evidence-rows.json \
  --format markdown --page 1 --page-size 25 \
  --source-dir paper_evidence_sources/stage-2.5
```

Exactly one of `--source-map` and `--source-dir` is required whenever either CLI command receives a document with a source-bound state. The command opens the JSON map, or only the folder's files that source-bound rows name, and no other file. Missing `evidence_rows` is a render failure by default. A positively identified pre-#656 Integrity Report renders the exact fixed legacy label with exit 0 only when the caller adds `--allow-legacy-absence`; `validate` always rejects the absence. Current producers may never use the compatibility flag.

## Evidence row extensions 1.1–1.3

`evidence/evidence_row_v1_1.schema.json` is the separately versioned extension for `surface: authority_profile_content_coverage` (#681). It replaces Phase E claim/verdict fields with exact authority-requirement, structured-expectation, packet-artifact, and document-locator bindings. Its states are `agent_extracted`, `checked_no_match`, `not_checked`, `source_missing`, `access_failed`, and `retrieval_failed`; they describe only the provenance or absence of one bounded advisory passage. The shared 25-word, 1,000-code-point, strict once-decode, exact UTF-8 replay, inert rendering, rights, and human-read-ledger boundaries still apply. V1.1 performs no cache lookup. `scripts/evidence_rows.py` exposes `build_advisory(...)` for this surface, while the existing `evidence-row/1.0` builder and rendered bytes remain unchanged. Its CLI refuses V1.1 rows with exit 2 and names `scripts/build_content_coverage_advisory.py` instead (#947). The versioned surfaces cannot be mixed in one page.

`evidence/evidence_row_v1_2.schema.json` is the separate closed version for `surface: cross_document_consistency` (#672). It binds one complete ordered bilateral or trilateral advisory observation to the exact accepted manuscript and optional completed-preregistration bytes. It is finalized only by `scripts/build_cross_document_consistency_advisory.py`; the existing 1.0/1.1 schemas and `scripts/evidence_rows.py` identities and behavior remain unchanged.

`evidence/evidence_row_v1_3.schema.json` is the separate closed `evidence-row/1.3` carrier for the `claim_standing_advisory` surface (#655 design §5.2): one row per (probe claim, selected work-family candidate) binding the bounded inspected-evidence excerpt to its exact source hash/span, reusing the family's excerpt/cache/content-handling blocks verbatim (test-pinned). The row is provenance-only — it never carries a stance or verdict, an exact excerpt match never determines stance, and abstract-level coverage is declared as such and never rendered as verified full text.
