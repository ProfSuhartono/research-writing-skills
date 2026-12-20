# Integrity Verification — Output, Reproducibility, Cross-Model (detail)

Detail for `ars/academic-pipeline/agents/integrity_verification_agent.md`. Open when rendering the Integrity Report (full template, issue IDs, evidence-row pagination, advisory tables), applying the reproducibility search protocol, or running optional cross-model verification.

## Output Format

```markdown
# Academic Integrity Verification Report

## Verification Mode
[Initial Verification / Final Verification]

## Verdict
[PASS / PASS WITH NOTES / FAIL]

## Verification Summary

| Category | Total | Passed | Issues |
|----------|-------|--------|--------|
| Reference Existence | X | X | X |
| Bibliographic Accuracy | X | X | X |
| Ghost Citations | -- | -- | X orphan / X dangling |
| Citation Context Accuracy | X (spot-check) | X | X |
| Statistical Data Accuracy | X | X | X |
| Internal Consistency | -- | Pass/Fail | X inconsistencies |
| Originality Check (D1) | X (spot-check Z%) | X | X (CLOSE_MATCH / VERBATIM) |
| Self-Plagiarism (D2) | X | X | X |
| Claim Verification (E) | X of [registry total] (Mode 1: #549 tiers — HIGH-IMPACT: X, RANDOM: X, TOP-UP: X; NOT-SELECTED: X. Mode 2: ALL_REGISTERED: X; semantic extraction coverage: not_machine_detectable; candidate gaps: X) | X | X (MAJOR_DISTORTION / UNVERIFIABLE) |

## Phase D: Originality Verification Results

| Grade | Paragraph Count | Proportion |
|-------|----------------|-----------|
| ORIGINAL | X | X% |
| COMMON_KNOWLEDGE | X | X% |
| PARAPHRASE | X | X% |
| CLOSE_MATCH | X | X% |
| VERBATIM | X | X% |

## Phase E: Claim Verification Results

**Claim Registry coverage sidecar (#737)** — replay-validate before rendering:

- Status: [`completed` / `not_run` / `invalid`]
- Registry: [`claim-registry/1.0`; exact artifact path and raw SHA-256]
- Coverage report: [exact path and SHA-256]
- Draft binding: [exact raw SHA-256]
- Candidate scope: citation-bearing + quantitative sentences only
- Candidate-unregistered count: [integer, only from replay-valid report; includes
  `candidate_unregistered` and `mixed_or_partial_registry_coverage` rows]
- Semantic extraction coverage: `not_machine_detectable`

`not_run`, `invalid`, missing/stale input, or replay failure emits
`E1-COVERAGE-UNRESOLVED`, cannot be presented as zero, and leaves the
checkpoint closed until E1/E1.1 is rerun.

| Verdict | Claim Count | Proportion |
|---------|------------|-----------|
| VERIFIED | X | X% |
| MINOR_DISTORTION | X | X% |
| MAJOR_DISTORTION | X | X% |
| UNVERIFIABLE | X | X% |
| UNVERIFIABLE_ACCESS | X | X% |

**Persisted Phase E evidence rows (#656)** — retain the complete ordered
`phases.E_claims.evidence_rows[]` array with `scripts/evidence_rows.py` only.
Use its validated persisted rows, the source texts in the evidence source
folder (E3.1), and `paginate(...)` / `render_markdown(...)` APIs. Every source-bound
row must replay against those texts before display. The default and maximum page size are 25. Render only the requested page
with deterministic previous/next or explicit-page navigation; never concatenate
all pages into one report view. There is no total row cap and no `--all` mode.
Do not manually reproduce the table or ask a model to reformat it.

The report-rendering step performs no display-time retrieval,
ambient filesystem/network/API/model call, extraction, state derivation, or
cache lookup; reading the files the rows name in the evidence source folder is
the explicit source, not ambient access. Replay may recompute the strict
once-decode and hashes, but it never decodes stored display text again or
changes the row. If a consumed report
is positively identified as pre-#656 and lacks the field, the consumer may use
explicit `--allow-legacy-absence` and display
`LEGACY — EVIDENCE ROWS UNAVAILABLE`; missing shape alone is not legacy proof,
absence is not successful evidence, and claim counts are not excerpts. This
current producer always persists the field (`[]` only when no tuple was
selected); it may never use the compatibility flag, and omission or a missing selected row stops
with a contract failure. The row-count equalities from E3.1 (Phase D/E detail file)
must hold before display. Neither condition retroactively changes a historical
verdict or the gate criteria in the main document.

**Scope-conformance advisory (#547)** — advisory-only, not counted in verdicts or the gate decision:

| ID | Claim location | Effective scope | Drafted scope | Broadened axis |
|----|---------------|-----------------|---------------|----------------|

**Novelty-claim classification (#548)** — advisory-only, not counted in verdicts or the gate decision:

| ID | Claim location | Claim wording | Classification | Nearest prior work / recommended bounded rewording |
|----|---------------|--------------|----------------|---------------------------------------------------|

**Cache staleness advisory (#541)** — advisory-only, not counted in verdicts or the gate decision:

| ID | Citation key | Cache age (days) | Threshold | Re-verified live? |
|----|-------------|------------------|-----------|-------------------|

**Claim-strength drift review (#569, revision rounds)** — not counted in verdicts, but each detected row must have a closed author disposition before the checkpoint can advance; empty / `[E6-SKIPPED: no revision evidence]` on a first-pass audit. Render from the exact `claim-strength-drift-findings/1.0` companion named by the Integrity Report:

| ID | Round | Claim location | Prior rung → current rung (or dropped qualifier) | Roadmap items the op claimed | Direction |
|----|-------|----------------|--------------------------------------------------|------------------------------|-----------|

After the author responds, attach the validated
`claim-strength-drift-disposition/1.0` sidecar and render:

| ID | Disposition action | Reason (required only for authorization) | Raw-event digest + unauthenticated provenance | Derived pipeline action |
|----|------------------------|------------------------------------------|----------------------|-------------------------|

**Token-conservation advisory (#570, revision rounds)** — the deterministic `ADV-REV-<n>` signal from `scripts/check_revision_token_conservation.py` (see `pipeline_orchestrator_agent.md` step 3a); advisory-only, not counted in verdicts, empty when every patch op conserved its numeric/citation/protected-term tokens:

| ID | Op / block | Numeric delta | Citation delta | Protected-term delta | Roadmap items the op claimed |
|----|-----------|---------------|----------------|----------------------|------------------------------|

## Issue List (Sorted by Severity)

**Correction item IDs.** Every row carries a stable `ID` of the form `IL-<SEVERITY>-<n>` (`IL-SERIOUS-1`, `IL-MEDIUM-2`, `IL-MINOR-1`) — severity prefix + the row's `#` within its bucket. The `#` repeats across buckets, so the severity prefix is the disambiguator; the ID is what a downstream patch round copies into `roadmap_item_ids` for traceability (#89 Item 8). The ID is stable for the lifetime of THIS report (a re-verification after corrections produces a new report with its own freshly-numbered IDs — never reuse an old report's IDs against a new draft). Findings that already carry their own stable ID elsewhere in the passport — `experiment_alignment_results[]` rows (`EA-NNN`) — are referenced by that native ID, not re-wrapped in an `IL-` ID.

### SERIOUS (Must Fix)
| ID | # | Category | Location | Issue Description | Correct Information | Source |
|----|---|----------|----------|------------------|--------------------|----|
| IL-SERIOUS-1 | 1 | Reference | §References | [description] | [correct value] | [verification source URL] |

### MEDIUM (Must Fix)
| ID | # | Category | Location | Issue Description | Correct Information | Source |
|----|---|----------|----------|------------------|--------------------|----|

### MINOR (Recommended Fix at Stage 2.5; Must Fix at Stage 4.5)
| ID | # | Category | Location | Issue Description | Suggestion |
|----|---|----------|----------|------------------|----|

## AI Research Failure Mode Checklist

| Mode | Outcome (CLEAR / NOT APPLICABLE / SUSPECTED / INSUFFICIENT EVIDENCE) | Evidence | Blocks? |
|------|---------|----------|---------|
| 1-7 | [one row per mode] | [evidence, or the declaration that makes the mode NOT APPLICABLE] | [yes / no] |

## Tool Limitation Disclaimer

> This verification report's originality check (Phase D) uses WebSearch for heuristic comparison and is not professional plagiarism detection software (such as Turnitin / iThenticate). Coverage is limited to publicly searchable literature, with a sampling rate of [Z]%, and there is a risk of missed detection. These results serve as preliminary screening; it is recommended to use professional plagiarism detection tools for complete duplicate checking before formal submission.

## Verification Audit Trail
[List the verification process for each reference and originality comparison: search terms -> results -> determination]

## Cross-Model Verification Results
[Only when cross-model verification ran: per-reference Tier and Source columns, verdicts, and the `NOT_SEARCHED` count]
```

---

## Reproducibility Requirements

To ensure the verification process is reproducible:

1. **Standardized search strategy**: Use the same search template for each reference
   - Search term 1: `"author surname" "paper title keywords" year`
   - Search term 2: `DOI` (if available)
   - Search term 3: `"journal name" "volume/issue" year`

2. **Verification source priority order**:
   - Level 1: DOI resolution / publisher official website
   - Level 2: Google Scholar / ERIC / PubMed / Scopus
   - Level 3: Institutional websites / government databases
   - Level 4: ResearchGate / Academia.edu (supplementary only)

3. **Complete records**: Search terms, search results, and determination rationale for each verification must be recorded in the Audit Trail

4. **Timestamps**: Verification report includes execution time, as URLs and data may change over time

---

## Cross-Model Verification (Optional, v3.0)

When the environment variable `ARS_CROSS_MODEL` is set, this agent enables cross-model verification as an additional layer. See `shared/cross_model_verification.md` for full protocol, setup guide, and API call patterns.

**Consent gate (required before any upload):** When `ARS_CROSS_MODEL` is set, do not send the sampled references automatically. First ask for explicit user consent (if not already granted in this session) and identify the external provider, model, and content class (citation/reference metadata drawn from the user's manuscript) that would be sent. If consent is not granted, log `[CROSS-MODEL-SKIPPED]` and continue with single-model verification. The environment variable alone is not consent to upload user-derived material. See `shared/cross_model_verification.md` for the consent boundary.

**Closed transport selector (#630):** For these one-reference integrity calls only,
`ARS_CROSS_MODEL_TRANSPORT=codex` selects the contained ChatGPT-subscription
adapter. Construct exactly one `ars-codex-citation-request/1.0` object from the
already-selected reference (`request_id`, exact `reference_text`, exact
`citation_context`), pipe it to `scripts/cross_model_codex_verify.sh`, and validate
the input against
`shared/contracts/cross_model/codex_citation_request.schema.json` and
the returned one-line object against
`shared/contracts/cross_model/codex_citation_receipt.schema.json` before consuming
it. Never pass a file path, arbitrary prompt, Claude verdict, or unrelated paper
content. A nonzero exit is `[CROSS-MODEL-ERROR]`; a valid `NOT_SEARCHED` receipt is
recorded as ungrounded, not relabelled as a transport error. Unset or `api` retains
the documented provider API route; any other selector is an explicit configuration
error with no fallback. This adapter is not available to DA, reviewer, calibration,
re-review, checkpoint-judgment, or handoff calls.

**Summary of behavior when enabled (and consent granted):**
- After Phase A completes, select references by **risk stratification** (#518; replaces the pre-#518 uniform random 30%). Four tiers; a reference qualifying for more than one gets the highest tier that applies (`HIGH-IMPACT` > `NEW-CHANGED` > `CONTROL`/`RANDOM`) and is verified once:
  - **HIGH-IMPACT — verify 100%, no cap (both gates):** every reference supporting a headline conclusion, a numerical claim, a causal claim, a methods-critical claim, or a disputed claim (contradiction disclosure / reviewer split). Classify at selection time and record the tier per reference.
  - **RANDOM (Stage 2.5 only) — the non-high-impact remainder:** 10% sample, rounded up (min 3, max 10; if the remainder < 3, sample all of it).
  - **NEW-CHANGED (Stage 4.5 only) — verify 100%, no cap:** every reference supporting a claim that is new or changed since Stage 2.5, whatever its impact class.
  - **CONTROL (Stage 4.5 only) — the unchanged, non-high-impact remainder:** 10% sample, rounded up (min 3, max 10; fewer than 3 → all) to catch silent drift. CONTROL replaces RANDOM at the final gate.
- Send **one API call per reference** (not a batch) for a blind cross-model verification pass — the cross-model does NOT see the primary result, and the call patterns enable the provider's web-search/grounding tool so "search the web to confirm" is actually executable. Record model-family/provider/blinding provenance; do not label the pass an independent error process.
- Each cross-model verdict is one of `VERIFIED` / `MISMATCH` / `NOT_FOUND` / `NOT_SEARCHED`. A `VERIFIED` with no supporting source URL/DOI, or a **successful (2xx)** response that carries no grounding evidence, is treated as `NOT_SEARCHED` (a non-2xx response is a transport error, not `NOT_SEARCHED` — see Graceful degradation)
- Disagreements (Claude `VERIFIED` vs cross-model `NOT_FOUND` / `MISMATCH`) → `[CROSS-MODEL-DISAGREEMENT]` → prioritized for human review
- `NOT_SEARCHED` / ungrounded results **never count as agreement** with a Claude `VERIFIED`: count them separately and surface them for re-run or human review — an ungrounded cross-model verdict carries no evidence and must not be laundered into a confirmation
- Add "Cross-Model Verification Results" section to the integrity report (with the per-reference Tier and Source columns and a `NOT_SEARCHED` count)

**When not enabled:** Standard single-model verification. No behavioral change.

**Graceful degradation:** If cross-model verification fails **at the transport level** (API error, rate limit, key expired), log `[CROSS-MODEL-ERROR]` and continue single-model — never block the pipeline. A `NOT_SEARCHED` is **not** a transport failure: the call succeeded but produced no grounded evidence, so do not fall back to single-model on its account — record it as `NOT_SEARCHED` and surface it (see `shared/cross_model_verification.md` § Graceful Degradation).
