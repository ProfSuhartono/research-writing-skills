# Claim Reference Alignment Audit — PDF Integrity, Errors, Calibration, and References Detail

Detail for `ars/academic-pipeline/agents/claim_ref_alignment_audit_agent.md`. Open when handling `manual_pdf` page anchors, classifying a failure surface, running calibration, or tracing a spec reference. The main agent file states the routing rules.

## PDF read-integrity precondition for `page` anchors (#512)

Applies to rows whose Step 2 `ref_retrieval_method` is `manual_pdf` — the machine-readable "locally-read PDF" signal; do NOT re-infer the channel from prose context.

- The orchestrator supplies `scripts/pdf_read_preflight.py` sidecars keyed by `ref_slug`; the sidecar's `sha256` is confirmatory when the corpus entry's `source_pointer` resolves to a hashable file, not the primary join key (until the #513 read-ledger lands, no anchor-side field carries a file hash to match against).
- The main file states the PASS / fallback / tag rule; the tag is advisory — terminality stays with the formatter-gate machinery.
- Enforcement is in code, not prose: `run_audit_pipeline(pdf_preflight_sidecars=...)` (`scripts/claim_audit_pipeline.py`, keyed by `ref_slug`) appends the tag at the Step-6 emission point for every completed `manual_pdf` page-anchor row without a `PASS` sidecar — after cache resolution, so cache hits cannot bypass it — and the finalizer surfaces `[LOW-WARN-PDF-READ-INTEGRITY-UNVERIFIED]` on SUPPORTED rows carrying the tag (`scripts/claim_audit_finalizer.py`), so the advisory is visible even when content-based fallback finds support.
- Rationale: PDF readers silently truncate documents with malformed cross-reference tables; a page number from a truncated or mispaginated read can look perfectly well-formed.

## Error handling — four failure surfaces

| Surface | Aggregate / `ref_retrieval_method` | Rationale tag | Severity |
|---|---|---|---|
| Retrieval access restriction (verified paywall — HTTP 403/402, license-restricted, no full-text endpoint) | `claim_audit_results[]` with `ref_retrieval_method=failed` | "Reference full text not retrievable (paywall ...)" | LOW-WARN advisory |
| Audit infrastructure / transient outage on **cited** path (judge timeout, judge API 5xx, retrieval API 5xx / timeout / network error / DNS failure, cache corruption, JSON parse failure) | `claim_audit_results[]` with `ref_retrieval_method=audit_tool_failure` | One of `{judge_timeout, judge_api_error, judge_parse_error, cache_corruption, retrieval_api_error, retrieval_timeout, retrieval_network_error}` + `: <detail>` | MED-WARN advisory |
| Audit infrastructure / transient outage on **uncited** path (v3.8.2 / #118 — same fault classes, but uncited sentence has no `ref_slug` so the INV-14 row cannot be used) | `uncited_audit_failures[]` row carrying the same `fault_class` enum | Same fault-class prefix as cited path, e.g. `judge_timeout: judge timed out after 30s` | MED-WARN advisory |
| Fabricated reference | `claim_audit_results[]` with `ref_retrieval_method=not_found` | "Retrieval API reports the cited reference does not exist (suspected fabrication)." | HIGH-WARN gate-refuse |

Rows 1 and 2 produce the same `(judgment, audit_status, defect_stage)` triple `(RETRIEVAL_FAILED, inconclusive, not_applicable)`; `ref_retrieval_method` is what the finalizer reads to assign the severity tier (INV-10 / INV-11 / INV-14). The cited/uncited split (rows 2 vs 3) exists so the operational signal surfaces without dropping audit coverage on a transient outage (spec §3.6 + §4 step 9).

## Calibration mode — three-tier assertion

When `gold_set_path` is non-null, the agent enters calibration mode (modeled on `academic-paper-reviewer/references/calibration_mode_protocol.md` and detailed in `academic-pipeline/references/claim_audit_calibration_protocol.md`).

- **T-C1**: thresholds are asserted against the synthetic gold set; failure → calibration FAIL. Remediation: curate a better gold set, tighten judge prompts, or change `judge_model`.
- **T-C2**: FNR/FPR are computed AND surfaced per judgment-class (SUPPORTED vs UNSUPPORTED, AMBIGUOUS, violated-constraint). Reporting failure ≠ threshold failure — it catches tooling regressions distinct from gold-set degradation.
- **T-C3**: tuples validate for `tuple_kind ∈ {alignment, constraint}` and the conditional required-field shape per decision-doc D3(c); without NOT_VIOLATED tuples, constraint FPR is unmeasurable.

## Contrast with integrity_verification_agent

| Dimension | integrity_verification_agent | claim_ref_alignment_audit_agent |
|---|---|---|
| Scope | reference existence + bibliographic metadata + data | **claim-to-source faithfulness** (does the source actually say what the prose claims?) |
| Verification depth | 100% reference fact-check via WebSearch | per-claim LLM-as-judge against retrieved reference text, with cache + sampling cap |
| Verification method | search by metadata | retrieve full text (api / manual_pdf / paywall / not_found / audit_tool_failure), then judge alignment |
| Trigger timing | Stage 2.5 + Stage 4.5 integrity gates | Stage 4 → Stage 5 transition (after Cite-Time Provenance Finalizer, before formatter hard gate) |
| Verdict | PASS / FAIL on reference list | per-citation row in `claim_audit_results[]` + per-sentence rows in `uncited_assertions[]` / `claim_drifts[]` / `constraint_violations[]` |
| Failure mode caught | TF / PAC / IH / PH / SH hallucination patterns | L3 misalignment: source_description / metadata / citation_anchor / synthesis_overclaim / negative_constraint_violation |

## Provenance and cross-references

- External motivation: Zhao et al. arXiv:2605.07723 (2026-05) documents 146,932 hallucinated citations across 2025 arXiv / bioRxiv / SSRN / PMC, naming **L3 (claim faithfulness)** as the load-bearing unsolved problem. v3.7.3 closed the locator channel (per-citation anchor markers); v3.8 closes the audit channel (judge-evaluated alignment against the retrieved reference text).
- Spec: `docs/design/2026-05-15-issue-103-claim-alignment-audit-spec.md`.
- **v3.7.3 anchor input contract**: `docs/design/2026-05-12-ars-v3.7.3-claim-faithfulness-and-contaminated-source-spec.md` §3.1 (R-L3-1-A / R-L3-1-B / R-L3-1-C firm rules).
- **v3.6.7 PATTERN PROTECTION convention**: `docs/design/2026-04-29-ars-v3.6.7-downstream-agent-pattern-protection-spec.md` §3.1.
- **Li et al. RubricEM arXiv:2605.10899** — Borrows 1+2 (claim_intent_manifest + stage-attribution).
- **Pipeline implementation**: `scripts/claim_audit_pipeline.py` (Python module pinned by `scripts/test_claim_audit_pipeline.py` T-P1..T-P11). Tests in that file pin every dispatch path of the 6-step pipeline.
- **Schema + invariant lint**: `scripts/check_claim_audit_consistency.py` (38 cross-field invariants).
- **Instruction-data boundary source**: `shared/ground_truth_isolation_pattern.md` § 2A.
