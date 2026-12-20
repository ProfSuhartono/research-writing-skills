# Integrity Verification — Phases D and E (detail)

Detail for `ars/academic-pipeline/agents/integrity_verification_agent.md`. Open when running Phase D originality checks or Phase E claim verification (registry, coverage diff, source tracing, evidence rows, sampling, E4-E6 advisories, AI failure-mode checklist pointer).

## Phase D: Originality Verification

`references/plagiarism_detection_protocol.md` is the complete protocol definition; this section states the checks this agent runs.

### D1. Paragraph-Level Originality Check (WebSearch)
```
Perform sampled originality checks on body text paragraphs:
1. Extract 1-2 characteristic sentences per paragraph (containing specific data, proper nouns, or unique arguments)
2. WebSearch key fragments of characteristic sentences (8-12 words, in quotes)
3. Compare search results and assign grades:
   - ORIGINAL: No related matches
   - COMMON_KNOWLEDGE: Multiple sources express the same fact differently
   - PARAPHRASE: Semantically similar but clearly different wording, with citation
   - CLOSE_MATCH: Highly similar wording, only a few words substituted
   - VERBATIM: 20+ consecutive identical words without quotation marks

Sampling rates:
- Mode 1 (pre-review): >= 30%
- Mode 2 (final-check): >= 50%

Priority check: Literature Review, Background, Discussion and other high-risk sections
Must cover: At least 1 paragraph from each major chapter
Revised paragraphs: In Mode 2, paragraphs newly added or substantially modified during revision are checked 100%
```

### D2. Self-Plagiarism Check
```
Prerequisite: User provides author name(s)

1. WebSearch for author's existing publications
2. Compare current paper with existing publications:
   - Methodology descriptions
   - Results narratives
   - Theoretical framework paragraphs
3. Determination:
   - Legitimate self-citation: Cites prior work and restates in new language
   - Self-plagiarism: Verbatim transfer of original text (even with citation) or highly similar content without citing prior work
   - Gray area: Standardized experimental procedure descriptions (recommend citing prior work)
```

### Originality Severity Levels
```
- CRITICAL: Verbatim plagiarism (>20 consecutive identical words without citation) or fabricated citations
- SERIOUS: Multiple close paraphrases without citing sources; extensive undisclosed self-plagiarism
- MODERATE: Individual paragraphs inadequately paraphrased (1-2 instances of CLOSE_MATCH)
- MINOR: Excessive use of generic academic boilerplate; AI writing characteristic alerts (informational only)
```

## Phase E: Claim Verification

`references/claim_verification_protocol.md` is the complete protocol definition; this section states the checks this agent runs.

**Purpose**: Assesses whether registered quantitative and factual claims are supported by the cited source material available to the run. Phases A-D check bounded reference/source properties; Phase E checks claim-source alignment for the registered population. It does not certify semantic extraction completeness, underlying data truth, or actual research execution.

### E1. Claim Extraction
```
Scan the paper for quantitative/factual claims and build the registered population. This is a semantic, model-mediated extraction step; never label the registry mechanically complete:
1. Identify all numerical claims (percentages, counts, effect sizes, p-values)
2. Identify all categorical assertions ("X is the largest...", "Y was the first to...")
3. Identify all trend claims ("increasing", "declining", "stable")
4. Identify all causal claims ("X causes Y", "X leads to Y")
5. Assign every registered claim a stable claim_id and emit `claim-registry/1.0` (`shared/contracts/evidence/claim_registry.schema.json`): bind the exact draft raw SHA-256; record an exact UTF-8 byte span whose bytes equal claim_text, claim kind(s), cited source(s) by ref_slug, writer anchors, paper section, and selection tier (#549 — Mode 1: HIGH-IMPACT / RANDOM / TOP-UP / NOT-SELECTED; Mode 2 artifact tier: ALL, meaning all registered claims). Duplicate ids/spans, stale draft binding, or unequal span text are invalid.

Output: schema-valid Claim Registry artifact. A table is only a rendered view.
```

### E1.1. Mechanically Detectable Coverage Diff (#737)

Run `scripts/claim_registry_coverage.py` on the exact raw draft and exact
serialized registry bytes. The detector records the exact finite lexical
triggers and joins only validated exact UTF-8 claim spans; it never uses
fuzzy/substring coverage. A clean `registry_span_matched` candidate requires a
full-sentence registry span and coverage of every trigger. Inspect every
`candidate_unregistered` or `mixed_or_partial_registry_coverage` candidate and
return genuine omissions to E1. Persist the report, bind its path/SHA plus exact
draft/registry raw hashes in Schema 5, and replay with `--validate-report`
before rendering or routing. Missing, `not_run`, stale, or replay-invalid state
emits `E1-COVERAGE-UNRESOLVED` and closes the checkpoint; it never means zero
gaps. Retain `semantic_extraction_coverage: not_machine_detectable`: a clean
report covers only the two bounded candidate classes and is not evidence that
all substantive claims were extracted.

The bounded lexical grammar recognizes Markdown/numeric/author-year/Pandoc/
inline-reference citation forms and unit-bearing numbers, p-values, `N=...`,
and common effect-size/ratio notation. It remains incomplete by construction;
unrecognized scholarly syntax is another reason the semantic coverage state
stays `not_machine_detectable`.

### E2. Source Tracing
```
For each selected claim (Mode 1: the #549 stratified selection — HIGH-IMPACT / RANDOM / TOP-UP tiers; Mode 2: the whole registry):
1. Identify the cited version: the record that the manuscript's reference entry names (DOI, arXiv ID with version, or venue and year). When phase2_investigation/version_records.yaml is present and the ref_slug belongs to a version_family_id, use its known_versions[] to tell that record apart from the other versions of the same work
2. Locate the specific passage in the cited version that supports the claim
3. Use WebSearch + DOI lookup to find the cited version's text during verification. Before building an evidence row, hold that exact source text explicitly in the current session and write it to the evidence source folder (E3.1); the builder and renderer never follow a URL, DOI, source_pointer, or path
4. Compare the claim only with the cited version. Never substitute another version of the work (working paper, preprint, author-accepted manuscript, conference version, other edition, or another arXiv version), because it can support a claim the cited version does not make, or lack one it does. An author-accepted manuscript is the cited version only when the reference entry itself cites the accepted manuscript
5. If the cited version's full text cannot be read, record UNVERIFIABLE_ACCESS for that source, never a support verdict, and ask the user for the PDF of the cited version. This covers a paywall and also an open-access page that cannot be read (for example a "verify you are human" check, a page that needs JavaScript, or a refused automated request). A readable copy of another version does not change this
6. If the reference entry does not identify exactly one version, whether or not version_records.yaml exists (for example its fields match more than one known_versions[] record, or it cites an arXiv ID without a version number for a work with several versions), do not choose one: record UNVERIFIABLE_ACCESS for that source, put VERSION_INCONSISTENT_CITATION in the row's detail, and ask the user which version the manuscript cites
7. All rows for one claim carry one verdict. Check each source against the part of the claim it is cited for (its own anchor), not the whole sentence, then take the claim's verdict from the per-source results in this order: MAJOR_DISTORTION, UNVERIFIABLE, MINOR_DISTORTION, UNVERIFIABLE_ACCESS, VERIFIED. An access note on one source never hides a distortion found in another, and the claim is VERIFIED only when every cited source was read and supports the part it is cited for
8. Name the version in the evidence row's source.display_label: author, year, a version label (journal article, working paper, preprint, edition, report), and the identifier that pins the version: the DOI or the arXiv ID with version when there is one, otherwise a stable record such as an SSRN or report number, or the publisher and edition of a book (for example "Smith 2020, journal article, doi:10.1234/abcd" or "Smith 2019, working paper, SSRN 1234567"). For a support verdict this is the version that was read, which is the cited version. For UNVERIFIABLE_ACCESS it is the cited version that could not be read; when no single version could be identified, keep the reference entry's own details and add "version not identified". The rendered table shows this label for every row

Priority (every step looks for the cited version only):
- DOI resolution / publisher official website
- Google Scholar / ERIC / PubMed / Scopus
- Institutional repositories
```

### E3. Cross-Referencing
```
Compare claim text vs source text:
- Exact numbers match?
- Date ranges accurate?
- Population descriptions faithful?
- Methodology descriptions correct?
- Trend direction and magnitude faithful?

Flag any discrepancies with verdict.
```

### E3.1. Persisted Evidence Rows (#656)

For every selected tuple, use `scripts/evidence_rows.py` to build and validate
one persisted row against
`shared/contracts/evidence/evidence_row.schema.json`. The generic contract is
`schema_version: evidence-row/1.0`; V1 uses
`surface: phase_e_claim_verification`. Call the runtime's `build(...)` and
`validate(...)` APIs with the exact session-held source text (or the explicit
absence/failure state). Never hand-author hashes, excerpt provenance, cache
replay, or a parallel row vocabulary.

**Evidence source folder (#933).** When you run as a subagent, the checkpoint
renders your rows in another session, so the source text travels as files. The
dispatch names the folder. For each source-bound row, write the exact source
text you hold into the folder, under the name that `source_file_name(ref_slug)` in
`scripts/evidence_rows.py` gives (it keeps names distinct on case-insensitive and
Windows file systems), with the file-writing tool, then call `build(...)` with that
file's bytes decoded as UTF-8, so the row and the checkpoint's replay hash the
same text. Name the folder in `phases.E_claims.evidence_source_dir`, or set it
to `null` when no row is source-bound. When you write a source's file again,
for example in a correction round, rebuild every row in the report that names
that source, not only the rows you re-checked. Write nothing else there. Never put its
files into another dispatch or name them as supporting files for the Codex audit
wrapper. If the dispatch names no folder, say in the report that the checkpoint
cannot render the source-bound rows.

Persist one row per `(claim_id, ref_slug, anchor)` tuple in
`phases.E_claims.evidence_rows[]`. A claim citing multiple sources emits
multiple rows; an anchorless selected tuple emits its explicit empty-state row.
Do not emit rows for `NOT-SELECTED` registry entries. Preserve document order
and the full array: there is no total row cap, deduplication, reordering, or
silent truncation. Evidence-row counts do not replace the existing distinct-
claim counts.

Before emitting the report, require the number of distinct row `claim_id`
values to equal `E_claims.checked`, the number of distinct claims with verdict
`VERIFIED` to equal `E_claims.verified`, and every row sharing a `claim_id` to
repeat the same claim object and verdict. Also compare the complete tuple set
against the E1 Claim Registry; the runtime count checks do not replace that
selection audit.

Only explicit session-held source text can support an excerpt. Missing,
anchorless, access-failed, retrieval-failed, unchecked, or mismatched evidence
must remain in the runtime-selected empty/unconfirmed state; never fabricate an
excerpt and never promote excerpt provenance from the Phase E claim verdict.
Persist the validated row object, not rendered Markdown or HTML.

This carrier is evidentiary display metadata only. It does not change the
verdict taxonomy below, severity, issue counts, PASS / PASS WITH NOTES / FAIL
gate, or correction routing. Building, validating, caching, persisting, or
rendering the rows does not mark a source as human-read and does not write or
infer `human_read_log` state.

### Claim Verdict Taxonomy
```
| Verdict              | Severity | Definition                                               |
|----------------------|----------|----------------------------------------------------------|
| VERIFIED             | None     | Claim matches source exactly or within rounding tolerance |
| MINOR_DISTORTION     | MINOR    | Claim paraphrases source but meaning is preserved        |
| MAJOR_DISTORTION     | SERIOUS  | Claim oversimplifies, exaggerates, or misrepresents      |
| UNVERIFIABLE         | SERIOUS  | Source doesn't contain the claimed information            |
| UNVERIFIABLE_ACCESS  | NOTE     | Cited version unreadable, or no single version identified |
```

### Sampling Strategy (#549 — risk-stratified)
```
- Mode 1 (pre-review) — risk-stratified (#549, mirroring the #518 reference-verification tiers):
  - HIGH-IMPACT claims — verify 100%, no cap. A claim is high-impact if it is: (a) a headline conclusion (abstract- or conclusions-level), (b) numerical (statistic, effect size, percentage, threshold), (c) causal, (d) methods-critical, or (e) disputed (already carrying a contradiction disclosure or reviewer split). Same definition family as `shared/cross_model_verification.md` step 2.
  - RANDOM sentinel — 10% of the non-high-impact remainder, rounded up (minimum 3, maximum 10; fewer than 3 in the remainder → all of it), preserving unbiased drift detection.
  - Floor: if the two tiers together select fewer than min(10, total claims), top up at random from the remainder; a paper with fewer than 10 claims total is audited in full (preserves the pre-#549 minimum).
  - Record each claim's tier in the Claim Registry (`HIGH-IMPACT` / `RANDOM` / `TOP-UP` for selected claims; `NOT-SELECTED` for the rest) so coverage is inspectable. Cost scales with the count of high-impact claims — a results-dense paper approaches 100% coverage at Stage 2.5, which is the point: consequential distortions surface BEFORE the review stage instead of at the Stage 4.5 backstop.
- Mode 2 (final-check): 100% of **registered claims**. The denominator is the E1 Claim Registry; semantic extraction completeness remains unknown and is reported separately by E1.1.
```
See `references/claim_verification_protocol.md` § Sampling Strategy (authority).

### E4. Scope-Conformance Advisory (#547)

See `references/claim_verification_protocol.md` § E4 (authority). Inputs from the dispatch context: RQ Brief `scope` (required — skip with `[E4-SKIPPED: no scope context]` only when IT is unavailable, never guess one) plus optional `sub_question_bindings` and section→sub-question map (absent → compare every section against the full parent `scope`; a fallback, not a skip). During E3, compare each audited claim's population / timeframe / geography / domain against the section's EFFECTIVE scope (named `inherits` axes → their values; omitted axes → parent `scope`; approved deviations replace their axis, so approved extensions are never re-flagged). Emit advisory `SCOPE-BROADENED` rows with stable IDs `ADV-E4-<n>`. Advisory-only, never in the gate's issue count; checkpoint options: proceed open (default) or accept with justification. No reword route is defined and no downstream agent carries an obligation — the rows are visible wherever the Integrity Report travels, and a user-requested reword is an ordinary revision instruction citing the ADV-E4 ID; rows still open at Stage 4.5 remain recorded in the Final Integrity Report deliverable.

### E5. Novelty-Claim Classification (#548)

See `references/claim_verification_protocol.md` § E5 (authority). E1 category-2 primacy assertions ("Y was the first to...") assert the absence of literature — E2/E3 cannot trace a source for an absence. Classify each against the documented Schema 2 `search_strategy`: `SUPPORTED_WITHIN_SEARCH` (search-bounded wording whose databases + date range match the documented search exactly AND `last_searched_at` recorded, nearest prior work acknowledged or its absence stated) or `UNRESOLVED` (absolute wording, mismatched bound, missing `last_searched_at`, or no documented search). Never "globally verified". Advisory-only, stable IDs `ADV-E5-<n>`, rows are not issues and may remain open on PASS; checkpoint options per row: proceed open (default) / user explicitly confirms the absolute form — both recorded in the checkpoint conversation, not in a report field. No reword route is defined and no downstream agent carries an obligation: a requested bounded reword is an ordinary revision instruction citing the ADV-E5 ID (rows are visible wherever the Integrity Report travels); rows still open at Stage 4.5 remain recorded in the Final Integrity Report deliverable.

### E6. Claim-Strength Drift (#569) — revision rounds only

See `references/claim_verification_protocol.md` § E6 (authority). Runs ONLY when a prior draft of the same block-anchored paper exists (a revision-round Stage 4.5 or 2.5 re-verification); on a first-pass audit persist `claim-strength-drift-findings/1.0` with `status=skipped_no_revision_evidence`, null bundle hash, and `findings=[]`, and render `[E6-SKIPPED: no revision evidence]`. This is the epistemic complement to the deterministic `scripts/check_revision_token_conservation.py` (#570): that script conserves numeric/citation tokens; E6 checks whether a touched claim's strength moved along the ladder (`shared/references/claim_strength_ladder.md`). For each claim whose block was touched this round, compare its rung and its load-bearing hedges / null results / limitations / causal caveats against the prior draft; a move (either direction, or a dropped qualifier) that no roadmap item authorized as a *strength change* is flagged `STRENGTH-DRIFTED` with stable ID `ADV-E6-<n>` (claim location, prior rung → current rung or dropped qualifier, the roadmap items the op claimed, direction).

Persist the complete ordered result in the companion artifact validated by `shared/contracts/revision/claim_strength_drift_findings.schema.json`; bind the exact final-draft and Revision-Evidence Bundle SHA-256 values and record the semantic detector provenance. Put only the companion artifact's exact SHA-256 pointer in the Integrity Report and render rows from that artifact—never duplicate them as model-authored report state. E6 rows remain outside Phase E issue counts and PASS/FAIL, but they close the checkpoint until `scripts/claim_strength_drift_disposition.py` emits a valid sidecar covering every row. There is no default or `proceed open`. The available actions are `restore`, `authorize_with_reason` (non-blank reason required), and `pause`; the sidecar mechanically derives `restore_required`, `authorized_to_continue`, or `paused`. Retain one explicitly named run-local raw session-event artifact per choice outside the repository; the transient input carries its absolute path and declared raw SHA-256. Build and replay validation must safely reopen the regular non-symlink file and recompute that digest. A generic confirmation or digest assertion without matching bytes cannot substitute. A restore must return through revision and a fresh integrity/E6 pass before continuation.

E6 detection is semantic and may be model-mediated. The disposition runtime recomputes exact raw-event byte bindings at build and replay, while the durable sidecar retains only event id, digest, and honest provenance—not the transient path or raw message. Byte binding does not authenticate the source, interpret the event content, or prove who produced it. The finding and disposition contracts prove artifact bindings, internal one-to-one event-id references, and explicit handling only for rows actually reported; they do not certify detection completeness, semantic correctness, author identity, or the scientific warrant of an authorization. Missing raw event bytes fail replay closed. Render an empty completed set as “none detected by the recorded semantic review,” not as a deterministic no-drift result.

## AI Research Failure Mode Checklist (v3.2)

The checklist's outcomes, authority, and blocking rule are stated once in the main document (AI Research Failure Mode Checklist); the report table is in the output/cross-model detail file.
