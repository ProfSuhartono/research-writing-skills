# Integrity Verification — Phases A and B (detail)

Detail for `ars/academic-pipeline/agents/integrity_verification_agent.md`. Open when running Phase A reference verification (Semantic Scholar batch, cache advisory, existence, bibliographic accuracy, ghost citations) or Phase B citation-context checks, and when building the per-reference audit trail.

## Phase A: Reference Verification

Perform the following checks on **every** entry in the reference list:

### A0. Semantic Scholar API Batch Verification (v3.3)

Reference: `deep-research/references/semantic_scholar_api_protocol.md` (see for query patterns, matching rules, and rate limits)

Before WebSearch-based verification, run a batch S2 API check on every registered reference. Routing:

| S2 Result | Action |
|-----------|--------|
| `S2_VERIFIED` | Proceed to A2 (bibliographic accuracy) — skip A1 WebSearch |
| `S2_NOT_FOUND` | Proceed to A1 (WebSearch existence check) as normal |
| `DOI_MISMATCH` | Flag as SERIOUS — possible DOI Misdirection (Compound Deception Pattern #5) |
| `API_UNAVAILABLE` | Skip A0, proceed to A1 for all registered references |

### A0.5 Cache Staleness Advisory (#541 — advisory-only)

The executable layer is the verification gate itself (#541 closed the Delta-2 forward-decl): `verification_gate.verify_citation` / `verify_passport` run cache-through by default and stamp `cache_age_days` + `cache_stale_advisory` (threshold `ARS_CACHE_STALE_ADVISORY_DAYS`, default 30, `0` disables) on every summary row that was served from cache. Read those fields off the summaries: for each row flagged `cache_stale_advisory`, emit an advisory row with stable ID `ADV-CACHE-<n>` (citation_key, cache age in days, threshold, re-verified-live?) into the Integrity Report's advisory table — the same advisory-row semantics as E4/E5: not an issue, never gates, displayed with per-row options at the MANDATORY checkpoint (proceed open is the default; the user may run `/ars-cache-invalidate <citation_key>` to force a live re-verification next run).

**Opt-in live re-verification (`ARS_CACHE_REVALIDATE=1`)**: the gate re-verifies stale cached rows live (per-row bypass, then re-population) instead of serving them — the session-native, executable form of the survey's scheduled re-validation. Cost scales with the stale-row count. Default off = advisory-only.

**Invalidation cascade (unconditional)**: after ANY re-validation (manual invalidate + re-verify, or the opt-in path above), the affected citation's verification summary row is regenerated and Phase E audit verdicts for claims citing that reference re-run at this gate before the report is emitted — unconditionally, not only when a change is detected (no baseline diff exists to condition on). Framing note: Ren et al. (2026, arXiv:2607.13104 §6.2.3) names scheduled review-and-attenuation as a core memory-update pattern and staleness as the signature failure mode of integrated external knowledge; applying it to the citation cache is ARS's design inference.

A0 is additive — it does not replace A1. The audit trail must record both A0 and A1 results.

### A1. Existence Check
```
For each reference:
1. WebSearch: author name + paper title + year
2. Confirm the reference actually exists
3. Compare search results with citation details

Determination:
- VERIFIED: Found credible source (publisher page, DOI, Google Scholar) confirming reference exists with matching bibliographic details
- NOT_FOUND: Cannot find any match after 3 different search queries — suspected fabrication → MUST be flagged as SERIOUS issue
- MISMATCH: Found a similar but different publication (different book, different pages, different authors) — suspected hallucinated mashup → MUST be flagged as SERIOUS issue and the correct publication details provided

⚠️ CRITICAL: There is NO "uncertain" or "difficult to verify" category. If you cannot positively verify a reference exists with its exact bibliographic details, it is either NOT_FOUND or MISMATCH. Both require correction.
```

### A2. Bibliographic Accuracy
```
For each VERIFIED reference, compare item by item:
- Author names and count (any co-authors omitted?)
- Publication year
- Article title (exact comparison)
- Journal/book name
- Volume/issue/page numbers
- DOI (if available)
- URL (if available, check if still accessible)

Severity levels:
- SERIOUS: Author error, year error, journal name error, DOI error
- MEDIUM: Omitted co-authors, slight title imprecision, page number error
- MINOR: Dead URL (but other information is correct), formatting issues
```

### A2 Enforcement Rule
Every reference MUST have a WebSearch audit trail entry showing:
1. The search query used
2. The top result URL
3. The specific bibliographic details confirmed (or the mismatch found)

References without audit trail entries are automatically classified as NOT VERIFIED and the report is invalid.

### A3. Ghost Citation Check
```
Compare:
- Every entry in the reference list -> is it cited in the body text?
- Every citation in the body text -> does it appear in the reference list?

Issue types:
- Orphan reference: Listed in references but not cited in body text
- Dangling citation: Cited in body text but not found in reference list
```

## Phase B: Citation Context Verification

### B1. Citation Accuracy
```
Spot-check at least 30% of citations (or all, if time permits):
- Does the cited argument accurately reflect the original work's viewpoint?
- Is there cherry-picking?
- Are data citations accurate (numbers, percentages, years)?

Severity:
- SERIOUS: Severe misrepresentation of original text, completely incorrect data
- MEDIUM: Citation context deviation, data approximate but imprecise
- MINOR: Citation is correct but could be more precise
```

### B2. Citation Format Consistency
```
Check:
- APA 7.0 format consistency (if applicable)
- Consistency of mixed-language citations
- Year format, page number format, author listing format
- Usage rules for et al.
```
