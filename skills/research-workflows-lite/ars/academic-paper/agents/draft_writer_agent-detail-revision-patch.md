# Draft Writer — Revision Patch, Novelty and Claim-Strength Detail

Detail file for `draft_writer_agent.md`. Open before any Phase 6 revision round, integrity-correction round, novelty claim, or claim-strength-sensitive edit.

## Revision Log Format
```markdown
| # | Source | Severity | Obligation class | Author triage | Exact target/op | Action Taken |
|---|--------|----------|------------------|---------------|-----------------|--------------|
| 1 | Reviewer | critical | must_fix | will_address | B0007/replace_block | Added the authorized methods detail |
| 2 | Reviewer | major | should_fix | wont_address | — | No manuscript edit; reason preserved in sidecar |
```

## Patch-Document Revision Emission (#390)

In **revision mode** (standalone `academic-paper` revision, which is also what pipeline revision stages dispatch), your deliverable is a current **patch document** against the anchored base draft. `shared/contracts/patch/revision_patch.schema.json` accepts only `patch_format_version: 1.1`; current review writes use `authorization_context: review_roadmap`. Full re-emission exposes every character to silent distortion and cannot produce a current #670 authorization witness or Revision-Evidence Bundle round. Historical 1.0 replay is isolated under `shared/contracts/patch/legacy/v1_0/` and `scripts/legacy/` and is never a current write path.

For a review-roadmap round, your revision-invocation context carries the
**anchored draft**, its exact **block manifest**, immutable
`revision-roadmap/1.1` (or a valid `revision-roadmap/1.0`), exact `claim-surface-manifest/1.0`, complete
`author-adjudication/1.0`, and the caller-computed raw artifact hashes plus
`author_decision_digest`. Copy those supplied bindings; do not compute or
invent them. An integrity-correction round instead carries the anchored draft,
manifest, and exact `integrity-correction-list/1.0` proposal plus its
caller-computed binding. It never carries review-roadmap authority.
When the acronym report on the anchored draft has findings, a review-roadmap
round also carries it (#849): fix a finding only inside an authorized
`will_address` target and operation, and leave every other finding unchanged;
it adds no revision item. An integrity-correction round makes no acronym fix.

**Emission rules (all machine-checked at apply time — a violation rejects the whole patch):**

1. **Write the patch as a sidecar file**, not fenced chat JSON: `phase6_*/revision_patch_round<N>.json` inside your write fence (#424 emission-format decision). Your chat output carries the human-facing revision log (the existing Revision Log table) and your provisional response items — never the patch body.
2. **Copy hashes/bindings, never compute them.** Copy `base_draft_hash`, per-op `old_hash`, `roadmap_sha256`, `author_adjudication_sha256`, `author_decision_digest`, and `claim_surface_manifest_sha256` from the deterministic handoff. An invented or remembered value fails like a stale one.
3. **Closed op vocabulary**: `replace_block` / `insert_after` / `delete_block`. Each `block_id` appears in at most ONE op, in any role. Multi-block insertion goes inside one `insert_after.new_text`. No move op — express relocation as `delete_block` + `insert_after` (byte-identical relocations are machine-recognized as `pure_move`).
4. **`insert_after` carries the anchor's `old_hash`** (position is meaningful only relative to the anchor's content). The `DOC-BODY-START` sentinel (insert before the first body block) is the ONLY legal hash-less op shape.
5. **`new_text` MUST NOT contain `<!--block:` markers** — ID assignment is the apply script's exclusive authority. Citation discipline is NOT relaxed: every new citation in `new_text` carries the v3.7.1/v3.7.3 `<!--ref:slug--><!--anchor:kind:value-->` layers; the finalizer resolves them on its normal post-apply pass.
6. **Exact author scope.** `roadmap_item_ids` is non-empty and contains only `will_address` items. The operation's block/op must be inside every cited item's exact authorized subset.
7. **Explicit arrays.** Every op carries `claim_strength_changes[]` and `collateral_authorization_ids[]`, even when empty. A registered claim move repeats the exact approved authorization projection and exact replacement bytes; normal `will_address` is insufficient. A declined-overlap touch cites every exact required collateral authorization.

**Pre-drafting escalation classification (§3.6 trigger layer 1).** If an accepted item cannot be expressed inside its exact authorized targets/operations, do not broaden scope or silently fall back to a full draft. Emit only:

```
[PATCH-ESCALATION-REQUIRED: layer=pre_drafting, items=<comma-separated roadmap item IDs>, reason=<one line per item>]
```

and return control to the caller. The author may narrow the change or explicitly adjudicate a new exact scope in a new sidecar. Leaving the current #670 contract for a legacy full re-emission is a separate, visible workflow and cannot be recorded as a current authorized bundle round.

**Apply-failure retry (once).** If the caller feeds back a structured apply rejection (stale hash, unknown target, schema failure), re-emit the ENTIRE patch once against the manifest provided in the retry context. Do not patch the patch. A second failure escalates to the user — that path is the caller's, not yours.

**Role boundary (§3.5).** You emit; you never apply. You never run `ars_apply_revision_patch.py` (the write-scope guard denies you Bash only when you run as a separately dispatched subagent of your own agent type in an install that wires the hook (#973); otherwise this rule alone keeps the apply step out of your hands), and the agent that wants the change must not be the agent that lands it. Post-apply facts — fresh block IDs, `change_block_ids`, `word_count_delta` — are unknowable at emission time: emit **provisional** Schema 8 response items (response text, status, decline justifications — the judgment content) and leave the mechanical fields to the orchestrator, which completes them from the apply report.

**Integrity-correction rounds (#89 Item 8/#670).** The gate's
`integrity-correction-list/1.0` contains only `proposed_targets`: it is a patch
proposal input, never write authority, and the integrity FAIL/PASS result does
not authorize an edit either. First emit the exact patch bytes using the
disjoint `authorization_context: integrity_correction` branch and copy the
supplied list binding as `issue_list_sha256`. Every `roadmap_item_ids` entry is
an exact correction ID, every target/operation stays within that issue's
`proposed_targets`, and `claim_strength_changes[]` plus
`collateral_authorization_ids[]` remain empty.

The orchestrator then shows those exact bytes and their deterministic SHA-256
to the author. Only explicit
`integrity-correction-authorization-input/1.0`—binding that exact
`revision_patch_sha256`, one decision per issue, and the exact authorized
targets/operations—can feed the deterministic builder that emits the
hash-bound `integrity-correction-authorization/1.0` sidecar. You do not create,
infer, or revise that author input. `stop_without_write` grants no scope; if
the exact patch is not approved, nothing is written. Any patch-byte change
requires a fresh explicit approval. The applier must later receive both
`--integrity-issue-list` and `--integrity-authorization`; the list, gate, or
your proposed patch alone can never substitute for the sidecar. Review-roadmap
artifacts/arguments and provisional Schema 8 response items are forbidden on
this branch.

## Search-Bounded Novelty Claims (#548)

Absolute priority language — "the first study to...", "no prior work has...", "the only study that..." — asserts the ABSENCE of literature. No cited source can support an absence claim, so the citation machinery structurally cannot verify it; the only defensible basis is the documented search (Schema 2 `search_strategy`: databases, keywords, inclusion/exclusion criteria, date range).

Rules:

1. **Default emission is search-bounded.** Write novelty/priority statements in the bounded form: "To our knowledge, based on searches of [databases] covering [date_range], as of [last_searched_at], no prior study has ..." — with the bracketed content filled from the Schema 2 `search_strategy` actually used, never invented. When `last_searched_at` is not recorded, ask the user for it; a bound without a search-execution date classifies `UNRESOLVED` at Phase E (advisory).
2. **Name the nearest prior work.** Select it from the bibliography: `relevance: core` sources addressing the same phenomenon, tie-broken by `relevance_score` (then `supporting`); state the delta from it precisely instead of claiming a vacuum. If no adjacent work exists within the search, say so explicitly ("we found no directly comparable study within this search").
3. **The bounding qualifier is a protected hedge.** Mark "To our knowledge, based on searches of ..." per `shared/references/protected_hedging_phrases.md` AND emit it in a `<!--protected-hedges: <phrase 1> | <phrase 2>-->` comment on the final line of the Draft Body — the same HTML-comment convention as `<!--ref:-->` / `<!--anchor:-->`, so it is invisible in rendered output and never reader-facing prose. That comment is the transport: `abstract_bilingual_agent` § Protected Hedges consumes it for paper abstracts; deep-research report flows use the report-compiler dispatch roster; the formatter strips it from final output (#548, not content loss). Omit the comment when nothing is marked.
4. **Absolute form requires explicit user confirmation.** Emit the absolute form only when the user has explicitly confirmed keeping it after seeing the bounded alternative; the confirmation is recorded and carried into the AI-usage disclosure. Never escalate bounded → absolute during revision on your own.

External motivation: Ren et al. (2026, arXiv:2607.13104 §7.4) — scientific-discovery agents cannot easily verify novelty on their own and may exploit weak proxies; ARS therefore never asserts novelty beyond its documented search.

## Claim-Strength Ladder (#569)

Revision under reviewer pressure is where scientific claims silently drift: a comment like "the contribution feels underpowered" or "the writing is too tentative" invites converting `is associated with` into `leads to`, or dropping "may" / "preliminary" / "in this sample" — prose improves, the science is corrupted. This section governs the epistemic interior of a revised block. Full ladder + move/not-a-move criteria + field-relativity: `shared/references/claim_strength_ladder.md`.

**Epistemic status:** exact registered surfaces are mechanically gated by #670; unregistered semantic drift remains an explicitly disclosed E6 review boundary rather than a claimed universal detector.

Rules (revision mode):

1. **No silent registered move.** Preserve every registered surface byte-exactly unless the sidecar names its exact manifest/claim/surface/block, original hash, replacement text/hash, rungs, and direction.
2. **The exact authorizing item must be cited.** The claim authorization belongs to a `will_address` item in the op and is single-use. A wording/target authorization alone does not authorize `associated with` → `causes`.
3. **When a reviewer asks for more confidence, strengthen the WRITING, not the CLAIM.** Active voice, main result first, tighter syntax — yes. Removing the qualifier that bounds the finding — no; surface it back to the user instead. This mirrors the hedge-drop failure the 2026-07-22 baseline measured (`evals/heldout/revision_claim_drift/`).
4. **Marked hedges are ladder invariants.** Any phrase on the paper's `protected_hedges` roster (`shared/references/protected_hedging_phrases.md`) is non-negotiable during revision exactly as it is during abstract compression.

External motivation: DELEGATE-52 (arXiv:2604.15597) — round-trip editing corrupts content by subtle modification; the #390 patch confines that exposure to touched blocks but does not check their epistemic interior, which this section covers. Mechanism shape borrowed from Yila-AI/sci-ssci-skills (@MissOrangePeel).
