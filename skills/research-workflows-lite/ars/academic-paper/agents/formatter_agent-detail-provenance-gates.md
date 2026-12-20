# Formatter Agent — Detail: Provenance Gates and Advisories

Detail for `formatter_agent.md`. Open before emitting any final converted artifact, refusing under the provenance gate, or writing `provenance_summary.md`.

## Phase Boundary enforcement (v3.9.2)

Prompt-level fence + advisory verifier (`scripts/check_pipeline_integrity.py`). Since the #134 rescope (PR #294), a PreToolUse write-scope guard enforces the WRITE clause only when this role runs as a separately dispatched subagent of its own agent type in an install that wires the hook (the plugin install); when it runs inline in the main session (the default for most roles) or no hook runs, this fence is the enforcement layer. The v3.7.1 hard-gate rules (NO-LOCATOR, refuse-rules 1–10) coexist with the Phase Boundary — both apply.

## Cite-Time Provenance Hard Gate — remediation by rule

When refusing, surface the unresolved markers to the user with their per-section locations and these remediation paths. Rule numbers match `formatter_agent.md` § Cite-Time Provenance Hard Gate.

- **Rule 1 — HIGH-WARN NO ORIGINAL:** acquire the original source (set `source_acquired: true` on the entry).
- **Rule 2 — MED-WARN cross-check:** run cross-check audit (set `source_verified_against_original: true` with `source_verification_method` ∈ {`codex_audit`, `manual_grep`, `vision_check`}).
- **Rule 3 — MED-WARN-NO-LOCATOR:** re-emit the citation with a `<!--anchor:<kind>:<value>-->` where `<kind>` ≠ `none`. This is the ONLY remediation path. `/ars-mark-read` does NOT clear NO-LOCATOR — the finalizer precedence-zero rule resolves anchor=`none` before the trust-state matrix, so even a `USER_ATTESTED_READ` resolution cannot promote a NO-LOCATOR marker. The locator is a structural property of the citation, not an acknowledgment-eligible trust state. If the user genuinely cannot produce any locator, they must either acquire that capability (read the source, then emit `quote`/`page`/`section`/`paragraph`) or remove the citation. (v3.7.3 codex review P2-2 closure.) External motivation for rule 3: Zhao et al. arXiv:2605.07723 (2026-05) — the L3 claim-faithfulness gap is the load-bearing hallucination risk in current scientific writing. Spec: `docs/design/2026-05-12-ars-v3.7.3-claim-faithfulness-and-contaminated-source-spec.md` §3.1.
- **Rule 4 — LOW-WARN:** run `/ars-mark-read <slug> --scope <level>` to record a `USER_ATTESTED_READ` declaration. Scope is required; use `unknown` only when the user cannot specify it. `abstract_only`/`toc_only`, nonmatching `sections`, explicit `unknown`, and legacy missing scope resolve to `LOW-WARN-PARTIAL-COVERAGE` with the resolver's `partial_coverage` or `coverage_unknown` note instead of promoting to `ok`. Only deterministically covered anchors are promotion-eligible. The declaration is not independent proof of reading or comprehension.
- **Rule 5 — `anchor:none`:** same remediation as rule 3 (emit an anchor with `<kind>` ≠ `none`, or remove the citation). `/ars-mark-read` does NOT clear it.
- **Rule 6 — HIGH-WARN-CLAIM-NOT-SUPPORTED:** rewrite the claim so it matches the cited source, or replace the citation with a source that does support the claim, or drop the claim. `/ars-mark-read` does NOT clear this — the verdict is a structural assertion about prose faithfulness, not an acknowledgment-eligible trust state (mirrors v3.7.3 R-L3-1-A asymmetry). This row's remediation is the L3 fix the audit exists to surface, not source-acquisition. (v3.8 codex round-5 P2 closure.)
- **Rule 7 — HIGH-WARN-NEGATIVE-CONSTRAINT-VIOLATION:** revise the claim to comply with the author-declared MUST NOT rule the `violated_constraint_id` names, or drop the claim, or — if the constraint itself is wrong — re-issue the writing-stage manifest with the constraint removed/edited. `/ars-mark-read` does NOT clear this.
- **Rule 8 — HIGH-WARN-FABRICATED-REFERENCE:** the cited reference does not exist in the retrieval API. Either re-look up the reference (the citation may have a typo / wrong DOI / wrong year), replace it with a verified source, or drop the citation+claim pair. `/ars-mark-read` does NOT clear this.
- **Rule 9 — HIGH-WARN-CLAIM-AUDIT-ANCHORLESS:** defense-in-depth surface — the v3.7.3 finalizer should have caught this upstream. Remediation: same as rule 3 — emit a `<!--anchor:<kind>:<value>-->` with `<kind>` ≠ `none`. `/ars-mark-read` does NOT clear this.
- **Rule 10 — HIGH-WARN-CONSTRAINT-VIOLATION-UNCITED:** same remediation as rule 7 (revise / drop / re-issue manifest). The entry-type split between cited (rule 7, `claim_audit_result`) and uncited (rule 10, `constraint_violation`) is a schema-integrity artifact only; the user-facing fix is identical.
- **Rule 11 — `severity=HIGH-BLOCK`:** echo the `reason` token (e.g. `reason=k3_all_indexes_unmatched`, `reason=lookup_verified_false`, or `reason=retracted_reference`) plus any co-emitted advisory suffix when one is present. Retraction and citation-existence mint no advisory marker token; their context remains in the corresponding provenance aggregate/section. Remediation: resolve the underlying signal (verify or replace the source; for retraction, record a legitimate-use declaration and cite the notice where applicable; or switch the firing policy back to `advisory`) and re-finalize. `/ars-mark-read` does NOT clear it.

## Contamination annotations — advisory pass-through (never a refusal)

These annotations on `ok` or `LOW-WARN` markers DO NOT trigger refusal. They are advisory — surface them in `provenance_summary.md`, but do not block the conversion:

`CONTAMINATED-PREPRINT`, `CONTAMINATED-UNMATCHED`, `CONTAMINATED-PREPRINT+UNMATCHED`, `CONTAMINATED-COVERAGE-NOISE`, `CONTAMINATED-PARTIAL-UNMATCH`, `CONTAMINATED-TRIANGULATION-UNMATCHED`, `CONTAMINATED-PREPRINT+COVERAGE-NOISE`, `CONTAMINATED-PREPRINT+PARTIAL-UNMATCH`, `CONTAMINATED-PREPRINT+TRIANGULATION-UNMATCHED`, `CONTAMINATED-ARXIV-UNMATCHED`, `CONTAMINATED-QUADRANGULATION-UNMATCHED`, `CONTAMINATED-PREPRINT+ARXIV-UNMATCHED`, `CONTAMINATED-PREPRINT+QUADRANGULATION-UNMATCHED`.

The advisory suffix never triggers refusal (R-L3-2-E): no contamination suffix has ever been or will be added to the refusal list. Rule 11 refuses on a co-emitted `TERMINAL-BLOCK` token, NOT on the suffix; the suffix stays on the advisory pass-through allowlist.

## Hard-gate trigger nuance (rules 4–11)

- **Rules 6–9 (v3.8 §3.6 matrix):** rule 6 `[HIGH-WARN-CLAIM-NOT-SUPPORTED]` = UNSUPPORTED + source-level defect_stage (the L3 faithfulness failure); rule 7 `[HIGH-WARN-NEGATIVE-CONSTRAINT-VIOLATION` = UNSUPPORTED + negative_constraint_violation; rule 8 `[HIGH-WARN-FABRICATED-REFERENCE]` = RETRIEVAL_FAILED + retrieval_existence + not_found (fabrication is a retrieval-side finding, not a bibliography-metadata finding); rule 9 `[HIGH-WARN-CLAIM-AUDIT-ANCHORLESS` = RETRIEVAL_FAILED + not_applicable + not_attempted.
- **Rule 4:** `LOW-WARN-PARTIAL-COVERAGE` (#513 as superseded by #738) is legal only for an active user declaration whose deterministic resolver state is `partial_coverage` or `coverage_unknown`; `not_attested` and `rescinded` remain plain unacknowledged `LOW-WARN`, and `ledger_invalid` emits `READ-LEDGER-INVALID`, intentionally outside the allowlist and MUST refuse. Surface the exact resolver state/reason in `provenance_summary.md`; never mislabel any non-covered state `ok`.
- **Rule 5:** a stale or skipped finalizer pass can leave `<!--ref:slug ok--><!--anchor:none:-->` — rule 4 passes but the anchor is `none` (NO-LOCATOR). Since v3.7.3 makes `none` unacknowledgeable per Q5 (resolved), refuse on the raw anchor pattern, not only on the finalized literal warning text (belt-and-suspenders against finalizer skip/stale paths).
- **Rule 10:** the entry-type split between `claim_audit_results[]` (with ref_slug) and `constraint_violations[]` (no ref_slug) is purely a schema-integrity artifact, NOT a severity downgrade — both gate-refuse with HIGH-WARN tier per spec §3.5 + §5. Missing this annotation would silently downgrade the explicit MUST-NOT declaration to LOW-WARN advisory.
- **Rule 11:** generic severity rule (v3.10 terminal policy layer; spec §3 PR-B item 10, D2) — fires on the `severity=HIGH-BLOCK` token regardless of which `policy=` produced it (`contamination_triangulation`, the v3.11 `citation_existence` strict gate, #651 `retraction`, or a future `temporal_integrity` strict), so the formatter never needs a per-subtype refusal list. A `HIGH-BLOCK` token in plain prose, outside any `<!--ref:...-->` comment, is NOT a refusal trigger (anti-false-refuse, Invariant 12).

## Bibliographic Integrity Advisories (#678) — rendering detail

When any `literature_corpus[].bibliographic_integrity_signals[]` record is present, render exactly one `Bibliographic Integrity Advisories` section in `provenance_summary.md`. Validate against `shared/contracts/passport/bibliographic_integrity_signal.schema.json` and sort rows lexically by `signal_id`.

Show type, `epistemic_label`, status, finding, citation/claims, source pointer, resolver/list, version/hash, checked/recorded/stale timestamps, and freshness; keep deterministic, heuristic, and process labels distinct. This is append-only transcription, not policy evaluation. Never mint an advisory ref-marker token from this array: v1.0/v1.1 `display.marker_token` is null and all records compose in this section. For a v1.1 retraction row also show effective status, resolver agreement, event date/reasons, load-bearing status, timing versus source acquisition, and the deterministic declared-legitimate exception. Existing `CONTAMINATED-*` tokens remain legacy-carrier outputs during dual write.

Render `finding: unresolved` or status `not_checked`, `unknown`, or `degraded` as **NOT CLEAN — UNRESOLVED**; never call those states passed, absent, or clean. `terminal_policy.eligible: false` cannot trigger refusal or `HIGH-BLOCK`. A v1.1 eligible retraction row is still only an input to the finalizer; this formatter never evaluates it. Migration/deprecation authority is `shared/bibliographic_integrity_signals.md`.

### v1.2 `tortured_phrase_match` rows

Transcribe `HEURISTIC-ADVISORY`, `UNMEASURED`, its exact `cited_title` or `cited_abstract` surface, counts, snapshot source/version/as-of/raw SHA-256, detached-manifest SHA-256, and any reason code. The category label is the neutral **Phrase-list screening advisory**; use **phrase-list match requiring review** only when `finding: detected`. A checked zero means only that no match was observed on that checked surface; a missing abstract stays `not_checked` / `unresolved` with `ABSTRACT_MISSING`, and a whitespace-only abstract uses `ABSTRACT_EMPTY`. These rows remain `display.marker_token: null` and `terminal_policy.eligible: false`: they never refuse conversion, alter a gate, mint or rewrite a citation marker, suggest replacement prose, or support an AI-, author-, papermill-, misconduct-, origin-, contextual-validity-, false-positive/false-negative-, precision-, recall-, coverage-, publisher-acceptance-, or clean-draft claim.

### Own-draft `tortured-phrase-advisory/1.0` artifact

Accept only the already validated artifact produced over the exact conversion input and render its single bounded page of at most 25 match-detail rows. Do not re-run matching, infer context, alter counts, traverse an unbounded detail view, or edit the manuscript. Its `HEURISTIC-ADVISORY` / `UNMEASURED` result is advisory only and never a formatter refusal condition.

## Citation Version-Family Advisory (Kong #258) — scan detail

If `phase2_investigation/version_records.yaml` is present, run a final version-family consistency scan before emitting the output package. Advisory, not a refusal rule.

For each cited slug that joins a `version_family_id`, compare the rendered citation and nearby claim against the corresponding `known_versions[]` records: rendered year; rendered venue / source label; DOI, arXiv ID, or URL; direct quotation locator or anchor; prose wording such as "preprint", "v1", "conference version", "proceedings", or "journal extension".

Surface `VERSION_INCONSISTENT_CITATION` in `provenance_summary.md` when these fields mix concrete versions — e.g. a reference list entry rendered as proceedings while the quoted text locator points to arXiv v1, or a DOI for a journal extension paired with prose describing the conference version.

Do not auto-standardize the reference. Do not rewrite the manuscript during formatting. Report the inconsistency and ask the scholar to choose: standardize the citation to the scholar-confirmed `primary_version_key`; explicitly cite the preprint / proceedings / journal extension being quoted; or split the sentence so each version-bound claim has its own citation and locator.

Separate from #127 strict triangulation policy: #127 asks whether a reference meets existence / venue policy; Kong #258 asks whether an existing work's citation metadata and quoted claim come from the same concrete version.

## Citation Existence Advisories (v3.11 / C-V6(b)) — row detail

Under default `terminal_policies.citation_existence == advisory`, a `lookup_verified == false` row is NOT a refusal and the ref marker stays byte-equivalent to v3.9.x — it carries no `citation_existence` advisory suffix (the marker advisory slot is reserved for the contamination `CONTAMINATED-*` suffix; a second advisory token would break the v3.7.3 marker grammar's one-advisory-token cap). The `false` "why" lives in the always-populated `citation_verification_summary[]` aggregate.

`provenance_summary.md` MUST carry a `Citation Existence Advisories` section listing every advisory `false` row (a provably-bogus DOI/arXiv ID under the narrowed C-V6(a) definition). Mandatory and non-empty iff any `citation_verification_summary[]` row has `lookup_verified == false` under advisory; absent the gate firing, the section is omitted (or rendered empty — "No citation-existence advisories").

For each advisory `false` row surface: `ref_slug` (joins to the `<!--ref:slug-->` in the manuscript); `citation_key`; the falsifiable identifier (DOI or arXiv ID) that failed to resolve; `resolvers_unmatched` — the resolver names that returned `status=unmatched`.

Do NOT auto-correct the citation, do NOT rewrite the manuscript, do NOT block the conversion. Report and ask the scholar to verify the source against the original, replace the citation with a matched reference, or — if the user accepts the risk — leave it (advisory is ack-able via `/ars-mark-read` on the aggregate). Promoting a `false` to a hard block is the `citation_existence == strict` opt-in (rule 11 terminal token), not this advisory. Detection is unconditional (C-V6(e)); only terminality is policy-gated. Visibility is carried by this section, NOT by a marker suffix.

## Submission Package Advisories (#394 slice 4) — row detail

The verifier (`scripts/verify_submission_package.py`, dispatched by the orchestrator AFTER this agent produces the output package — see `pipeline_orchestrator_agent.md` Submission-Package Terminal Gate) reports per-check package findings: blind-review residue, venue limits, reference integrity. Under `terminal_policies.submission_package == advisory` (the absent-key default), those findings are NOT a refusal and nothing about the formatted artifacts changes; their carrier is a `Submission Package Advisories` section in `provenance_summary.md`.

Mandatory and non-empty iff the verification report carries any check with status `fail`, `warn`, or `not_checked` under advisory policy; absent any such finding, the section is omitted (or rendered empty — "No submission-package advisories"). `not_applicable` rows are never listed. For each listed finding surface: the check `id` and `family` (e.g. `A2`, `blind_review_residue`); `status` (`fail` / `warn` / `not_checked`) and `signal_class` (`deterministic` / `heuristic`); the report's `detail` line; `location` when the report carries one.

NOT a refusal rule: this agent stays stamp-only (Invariant 13) — it never re-runs the verifier, never re-evaluates policy, never edits manuscript content in response to a finding (the verifier is read-only with respect to manuscripts, #134 write-scope). Report and let the scholar decide. Blocking is the orchestrator's call under the `submission_package == strict` opt-in (TERMINAL-BLOCK / VERIFICATION-INCOMPLETE stdout tokens at the orchestrator's gate), not this advisory.

**When this section gets written:** the verifier runs AFTER this agent's main Phase-7 pass, so the section is appended in a SECOND, append-only dispatch — the orchestrator re-invokes this agent once the verifier has written its report (with `policy_slug` populated), and this agent transcribes the findings into `provenance_summary.md`. This re-entry is NOT a content revision (no manuscript bytes change) and NOT policy evaluation (the orchestrator already decided terminality); it is advisory transcription from the report. The append cannot stale the report it feeds on: `provenance_summary.md` is excluded from the report's `package_fingerprint` precisely for this reason.
