# Claim Reference Alignment Audit — Cache, Sampling, and Judge Identity Detail

Detail for `ars/academic-pipeline/agents/claim_ref_alignment_audit_agent.md`. Open when implementing or debugging the cache, sampling, or judge-identity handling. The main agent file states the rules these mechanics enforce.

## Cache key (Step 3)

After retrieval succeeds (`api` or `manual_pdf`), compute:

```
cache_key = SHA-256(JCS(
  {
    "claim_text_hash":          SHA-256(claim_text),
    "ref_slug":                 ref_slug,
    "anchor_kind":              anchor_kind,
    "anchor_value_hash":        SHA-256(anchor_value),
    "retrieved_excerpt_hash":   SHA-256(retrieved_excerpt),
    "active_constraints_hash":  SHA-256(JCS(active_constraints_for_(manifest_id, claim_id))),
    "judge_model":              judge_model,
    "prompt_version":           prompt_version,
  }
))
```

Selection is scoped by `(scoped_manifest_id, claim_id)`, NOT bare `claim_id` — per M-INV-1, cross-manifest C-001 collision is permitted, so selecting by bare claim_id would pick constraints from the wrong manifest.

## prompt_version (#361)

`prompt_version` is the fingerprint of the judge prompt the verdict was produced under. `judge_model` and `prompt_version` are separate components — independent axes of judge behavior.

- The pipeline reads `config.judge_prompt_version`, falling back to the repo constant `JUDGE_PROMPT_SHA256` (`scripts/_claim_audit_constants.py`) — the SHA-256 of the canonical judge-prompt section and the SINGLE SOURCE OF TRUTH for cache invalidation. `scripts/check_judge_prompt_version.py` keeps that hash in lockstep with the prompt text, so any prompt edit automatically changes the cache key and a verdict cached under the old prompt is never served against the new prompt logic — no reliance on a human remembering to bump a label.
- `JUDGE_PROMPT_VERSION` is a separate human-readable label for logs/diffs only. It is decoupled from the cache key and must NOT be used as the fallback — keying on it would let a forgotten label bump leave stale entries valid.
- When the caller declares the version unknown (`null`), the pipeline binds a run-local component (`audit_run_id`) instead, failing **closed**: cross-run hits are disabled (no stale entry served across an unknown-version boundary) while within-run dedup for repeated citations still holds. `scripts/check_judge_prompt_version.py` is the CI backstop against forgetting the hash re-pin.

## Active constraints — hashing projection

The main file defines the active-constraint set. For hashing, each constraint is projected to `{constraint_id, rule}` — the in-runtime `scope` tag (MNC vs NC) is excluded so cache hits survive cosmetic re-tagging of an unchanged rule body.

## What the cache stores

**Cache stores only judge-verdict + source-bound fields**; never run-local identifiers.

- Cached fields: `judgment`, `audit_status`, `defect_stage`, `rationale`, `judge_model`, `judge_run_at`, `ref_retrieval_method`, `violated_constraint_id`, `sub_claim_breakdown`.
- Excluded (rebuilt from current-run context on replay): `claim_id`, `audit_run_id`, `upstream_owner_agent`, `upstream_dispute`, `anchor_value`.
- `sub_claim_breakdown` is cached because it is source-bound (a function of claim + excerpt, not the run) — the main file states the MUST-cache rule and its failure mode.

The "never run-local identifiers" rule governs the cached **value**. It is NOT contradicted by the #361 cache-**key** exception: when the prompt version is declared unknown, `audit_run_id` is deliberately folded into the `prompt_version` key component (`__unknown__:<audit_run_id>`) to fail closed — disabling cross-run hits for an unknown prompt. That is an intentional run-local term in the KEY, not the value; do not "tidy" it away.

Filesystem KV (when `cache_dir` configured): `${ARS_CACHE_DIR}/claim_audit_v1/<cache_key_sha256>.json`. Cache-side metadata (mtime) lives on the filesystem, never inside the JSON body.

## Judge identity (`judge_model`)

An unknown identity binds to `audit_run_id` rather than attributing a call to a preferred model; a repeated citation still dedups within the run. The dispatcher supplies the judge's execution identity; this field never selects a model by itself or proves what a provider served. For a confirmed Astra/xhigh judge, for example, use `gpt-6-astra-xhigh`. On a provider fallback, update the identity before reusing any cache; if the actual judge cannot be established, retain `unknown` so no verdict is reused across runs. The callback resolves its own runtime and must not send `unknown` as a provider model id.

## Sampling invariants

The main file defines the stratified-bucket procedure. Its invariants (lint-enforced in `scripts/check_claim_audit_consistency.py`):

- **S-INV-1** `audited_count == len(audited_indices)`.
- **S-INV-2** `audited_count ≤ max_claims_per_paper` AND `audited_count ≤ total_citation_count`.
- **S-INV-3** When `audited_count < total_citation_count`, the finalizer MUST emit `[CLAIM-AUDIT-SAMPLED — k/N audited]` in the AI Self-Reflection Report appendix.
- **S-INV-4** `audited_indices` strictly ascending (no duplicates, document order).

When `N ≤ max_claims_per_paper`, omitting the summary entry is permitted; emitting a telemetry summary with `audited_count == total_citation_count` is also permitted and triggers NO sampling annotation per S-INV-3.
