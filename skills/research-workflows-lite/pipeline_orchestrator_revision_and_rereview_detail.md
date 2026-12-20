# Pipeline Orchestrator — Revision Coaching, Patch Rounds, and Re-Review Dispatch Detail

Detail for `ars/academic-pipeline/agents/pipeline_orchestrator_agent.md`. Open after a Stage 3 or Stage 3' revision decision, before every revision or integrity-correction round, and before dispatching Stage 3' contract re-review. Patch protocol: `ars/academic-paper/references/revision_patch_protocol.md`; re-review authority: `ars/academic-paper-reviewer/references/re_review_mode_protocol.md`.

## Post-Review Socratic Revision Coaching

**Trigger condition**: After Stage 3 completion with Decision = Minor/Major Revision (both route to Stage 4), OR after Stage 3' completion with Decision = Major Revision (routes to Stage 4'). A Stage 3' Minor decision does NOT trigger coaching — it routes directly to Stage 4.5 per the state machine (`Accept|Minor -> 4.5`), so there is no coaching step on that path.
**Executor**: academic-paper-reviewer's eic_agent (Phase 2.5)
**Purpose**: Help users understand review comments and plan revision strategy, rather than passively receiving a change list

### Stage 3 -> 4 Transition Coaching Process

```
1. Present Editorial Decision and Revision Roadmap (if the user's answer already says how to revise, offer step 2 instead of starting it; Coaching Rules)
2. Launch Revision Coaching — the Journal-Fit Reviewer follows the authoritative six-step Phase 2.5 list in academic-paper-reviewer/WORKFLOW.md (incl. the #393 contribution framing probe); illustrative sketch only, not a separate question list:
   - "After reading the review comments, what surprised you the most?"
   - "What are the consensus issues among the five reviewers? What do you think?"
   - "The Devil's Advocate's strongest counter-argument is [X], how do you plan to respond?"
   - "If you could only change three things, which three would you pick?"
   - Guide the user to prioritize revisions themselves
3. Output: User-formulated revision strategy + reprioritized Roadmap
4. Enter Stage 4 (REVISE)
```

### Stage 3' -> 4' Transition Coaching Process

```
1. Present Re-Review results and residual issues
2. Launch Residual Coaching (the Journal-Fit Reviewer guides via Socratic dialogue):
   - "What problems did the first round of revisions solve? Why are the remaining ones harder?"
   - "Is it insufficient evidence, unclear argumentation, or a structural problem?"
   - "This is the last revision opportunity — which items can be marked as study limitations?"
   - Plan a revision approach for each residual issue
3. Output: Focused revision plan + trade-off decisions
4. Enter Stage 4' (RE-REVISE)
```

### Coaching Rules

- Each round response 200-400 words, ask more than answer
- First acknowledge what was done well in the revision
- User says "just fix it" "no guidance needed" -> respect the choice, skip coaching; when the user's checkpoint answer already says how to revise, ask once whether they want coaching instead of starting it
- Stage 3->4 max 8 rounds, Stage 3'->4' max 5 rounds
- Decision = Accept does not trigger coaching (any stage); a Stage 3' Minor decision also does not trigger coaching (routes directly to Stage 4.5)


## Declined Items at Stage 3' and Stage 4' (#927)

The Stage 3' verifier does not see the author's choices (#576), so a `must_fix` item the author declined at Stage 3 is judged `NOT_ADDRESSED` and can make the decision Major, with `reject_recommended`, however good the revision is. The decision stays as judged; when `scripts/check_re_review_synthesis.py` prints `declined-only Major (#927)`, the checkpoint says what drives it and the author decides what follows.

**Stage 3' checkpoint.** Quote the checker's line: the declined items, with the author's reasons from the traceability rows, and the decision and `reject_recommended` they would give if counted as addressed. Offer a limitations-only Stage 4' beside the ordinary one. The new roadmap carries a limitations-section target for each of those items (`academic-paper-reviewer/references/re_review_mode_protocol.md` § Declined items and the next roadmap (#927)).

**Limitations-only Stage 4'.** It answers the residual-coaching question of which items become limitations, so it skips that coaching. At the author checkpoint each listed item is `will_address` with only its limitations-section target, and nothing else is revised. The writer states each item as a limitation, using the author's reasons; show the patched passage at the Stage 4' checkpoint before Stage 4.5.

**Earlier choices at the Stage 4' author checkpoint.** Before asking item by item, group the items that look like an earlier declined item, each shown with the author's earlier words; the match is a judgment, so list every grouped item. The author may answer the group at once, change any item, or answer item by item; the answer is a new author event in this round's sidecar, and a kept earlier reason becomes that item's `author_reason` (checkpoint authority fidelity, `pipeline_orchestrator_checkpoints_and_templates_detail.md`).


## Revision-Round Patch Sequencing (#390)

When a revision stage dispatches `academic-paper` revision mode (Stage 3 → 4 / 3' → 4'; "Resolved next stage: 4 (mode: revision)" — and equally the integrity-FAIL correction rounds, Stage 2.5 FAIL → 2 and Stage 4.5 FAIL → 5 (revision), where the integrity correction list is only the round's proposed requirements; #89 Item 8, destination differences in the integrity-correction variant below — note the FAIL arrow lands on Stage 5's **revision** sub-step, not the PASS-path Stage 4.5 → 5 finalization handoff, and re-verification by the issuing gate is mandatory before finalization), the writer's deliverable is a **patch document**, not a re-emitted draft, and the orchestrator owns the deterministic steps around it. Spec: `docs/design/2026-06-10-390-diff-patch-revision-mode-spec.md` §3.3–§3.6. Protocol + exact commands: `academic-paper/references/revision_patch_protocol.md`. The toolchain is Slice A (#423): `scripts/ars_anchorize_draft.py` + `scripts/ars_apply_revision_patch.py`.

**Normative order per revision round — nothing may rewrite the draft between steps 1 and 3:**

1. **Anchorize and chain-start:** `python scripts/ars_anchorize_draft.py <draft.md>`. The first round since integrity verification also binds the exact zero-open-issue PASS receipt. Nothing rewrites the draft before apply.
2. **Build/validate explicit authority:** keep the `revision-roadmap/1.1` (or valid 1.0) roadmap immutable; build exact claim surfaces; collect one explicit author choice per item; run `scripts/revision_roadmap.py build-adjudication` and `validate-adjudication`. A user view is presentation-only. If every choice is declined, append a byte-identical `review_noop` bundle round and skip writer/apply.
3. **Dispatch the writer** (corpus context without active `excluded_sources[]`; integrity-excluded sources, `pipeline_orchestrator_intake_and_observer_detail.md`) with the anchored draft, manifest, immutable roadmap, claim surfaces, complete author sidecar, and deterministic exact hashes/digest. It emits current patch 1.1 plus provisional Schema 8 items.
4. **Apply with full authority arguments:** `python scripts/ars_apply_revision_patch.py <draft.md> <patch.json> --block-manifest <manifest.json> --roadmap <roadmap.json> --author-adjudication <author.json> --claim-surface-manifest <claims.json> --artifact-root <root> --output <draft.rev<N>.md>`. Authorization replays before structural analysis/write; report 1.3 lands beside the output.
5. **Token-conservation + finalizer:** run `scripts/check_revision_token_conservation.py` on the exact patch, then the Cite-Time Provenance Finalizer on the apply output. Token rows remain advisory. Exact registered claim authority is already fail-closed at apply; E6 still reviews unregistered semantic drift.
6. **Complete Schema 8 mechanical fields**, including `change_block_ids` from the apply report, append the exact review round to `revision-evidence-bundle/1.0`, and validate it with `scripts/revision_roadmap.py validate-bundle`. Only a valid continuous bundle moves forward.
7. **Surface `preserved_ratio`** next to round-trip count. It is byte-preservation evidence, not edit quality or acceptance probability.

**Escalation gate (§3.6/#670) — current rounds remain exact-scope patches.** Two trigger layers:

- **Layer 1 (pre-drafting):** the writer returns `[PATCH-ESCALATION-REQUIRED: layer=pre_drafting, ...]` instead of a patch — a roadmap item demands restructuring.
- **Layer 2 (apply-time):** the apply script exits 3 (`refused_structural`) — heading-block ops, section-count change, or touched-ratio above threshold on an emitted patch (the writer misclassified a structural change as local). Note the heading-anchor exemption (#424): an `insert_after` merely anchored on a heading does not flag; rewriting/deleting a heading or inserting heading-bearing text does.

On either trigger, STOP and present the MANDATORY checkpoint:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⚠️ MANDATORY CHECKPOINT — Structural revision detected (#390)

Trigger: [pre-drafting classification: items REV-00X (reason) |
          apply-time shape flags: heading ops at indexes [...], section_count_delta=N, touched_ratio=0.NN > 0.6]

Your options:
  (a) narrow — explicitly narrow/defer targets and build a new sidecar
  (b) expand exact scope — explicitly adjudicate new block/operations,
      then emit a new current patch
  (c) [layer 2 only] acknowledge structural shape — apply the already-
      authorized exact patch with --acknowledge-structural
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Structural acknowledgment never broadens author authority. Legacy full
re-emission is outside the current #670 contract and cannot emit a current
authorization PASS witness or Revision-Evidence Bundle round. Never represent
it as current replay.

**Apply-failure path (distinct from escalation):** a Phase 1 rejection feeds
the structured report back for one patch re-emission against unchanged exact
authority. If scope must change, build a new explicit sidecar first. Second
failure → re-anchorize/rebuild bindings, narrow/expand explicit scope, or abort.
The base is byte-untouched on every rejection.


## Revision Authority and Evidence-Bundle Extension (#670)

**Revision-Evidence Bundle (#569/#670 — feeds E6 and #576).** Use `shared/contracts/revision/revision_evidence_bundle.schema.json`. The chain starts only from an exact integrity-PASS draft/manifest/receipt, then carries every continuous `review_roadmap`, all-declined `review_noop`, or `integrity_correction` round with exact pre/post and authority artifacts through the exact final draft. Current #576 re-review hard-requires this artifact; it is not reconstructed conversationally and no current round may be omitted.

**Integrity-correction variant (Stage 2.5 / 4.5 FAIL rounds, #89/#670).**
The issuing gate emits `integrity-correction-list/1.0` with exact
`proposed_targets` only. A FAIL/PASS receipt and this list are proposal
evidence, never write authority. The orchestrator supplies their exact
bindings to the writer, which first emits the complete proposed patch 1.1 with
`authorization_context: integrity_correction`. Every op maps to an exact
proposed issue target/operation and carries empty claim/collateral arrays; no
Schema 8 item is emitted.

Before any apply, deterministically hash those exact patch bytes, show the
complete patch and digest to the author, and collect
`integrity-correction-authorization-input/1.0`. The input must explicitly bind
that `revision_patch_sha256`, contain one `authorize` or
`stop_without_write` decision per issue, and name the exact authorized
target/operation subset for every authorized issue. Do not infer a choice from
the gate, issue list, or the writer's proposal. `stop_without_write` grants no
scope. If the author does not approve the exact patch, stop with no write; a
changed patch is a new proposal that requires a new explicit input.

Build the sidecar deterministically:

`python scripts/revision_roadmap.py build-integrity-authorization <issues.json> --base <draft.md> --patch <patch.json> --author-choices <author-input.json> --output <integrity-authorization.json>`

Then apply with both authority artifacts:

`python scripts/ars_apply_revision_patch.py <draft.md> <patch.json> --block-manifest <manifest.json> --integrity-issue-list <issues.json> --integrity-authorization <integrity-authorization.json> --output <draft.integrity-rev<N>.md>`

The builder copies the explicit author-approved patch digest and adds the
exact base/list/round bindings; it does not manufacture approval. Apply replays
the sidecar and exact patch bytes before structural analysis or output
creation. Review roadmap/author/claim arguments are forbidden. Append the
issue list, authorization sidecar, exact patch/report, and pre/post drafts as
the integrity round in the bundle, then return the output to the SAME
integrity gate for re-verification; report 1.3 is evidence, never authority or
a substitute for that gate.


## Stage 3' Re-Review Contract Dispatch (#576 Spec B)

Contract-governed re-review IS the Stage 3' default. The orchestrator (the dispatching layer — per #523 it, not a fenced agent, executes API calls and runs scripts) owns the deterministic steps around the three fenced verification calls. Authority: `academic-paper-reviewer/references/re_review_mode_protocol.md` § Three-Gate Orchestration; artifacts: `shared/contracts/re_review/*.schema.json`; checker: `scripts/check_re_review_synthesis.py`.

**Normative dispatch order per re-review round:**

1. **Emit current input manifest 1.1** BEFORE Phase 1: hash-bind all eleven current artifact keys, including the exact immutable roadmap, `author_adjudication`, and `revision_evidence_bundle`, plus original/revised drafts, letter/response, patch 1.1/report 1.3 chain, findings, and cards. Original manuscript, revised manuscript, roadmap, author sidecar, and bundle are hard-required; any absence or mixed 1.0/1.1 chain fails closed.
2. **Dispatch the three gates sequentially** — Phase 1 criteria commitment (revision-blind) → Phase 2A evidence verdict (persuasion-blind) → Phase 2B claim matching. Frozen cards route each `must_fix`/`should_fix` item under its seat persona. These are dedicated contract calls, not dispatches of the first-round `eic_agent` or `editorial_synthesizer_agent` files. Every artifact is persisted and linted before the next phase; the closed rules derive the candidate decision state and `scripts/check_re_review_synthesis.py` recomputes it before surfacing. No gate may rewrite the bound author choice or authority fields.
3. **Run the three post-2B passes, ORDER NORMATIVE (§6):** (i) the critical-rebuttal judgment pass on each PENDING `valid_rebuttal` upgrade (booking on `upheld`, never booking on `challenged`; not-configured → book with `single_family_disclosed`, active-but-failed → `pass_unavailable_disclosed`); then (ii) record each active-cross-model dissent adjudication together with any dissent-ONLY judge-shortcut `ReapplicationRecord` — BEFORE any divergence dispatch, because the divergence calls' `criterion_ref` selector and the coalescing rule read these adjudications; then (iii) emit each `diverges` row's `system` `ResolutionIntent` and dispatch its scoped Phase 2B′ re-application (coalesced dissent+divergence items get one fresh seat-verifier call covering both answers — never the judge's own output).
4. **Persist the traceability sidecar, then invoke the checker — MANDATORY runtime step** before surfacing anything: `python scripts/check_re_review_synthesis.py --manifest <input_manifest.json> --precommitment <phase1.json> --verdict-record <phase2a.json> --traceability <sidecar.json> --roadmap <roadmap.json> --author-adjudication <author.json> --revision-evidence-bundle <bundle.json> --revision-evidence-root <bundle-root>` plus conditional `--letter` and one ordered `--apply-report` per manifest entry. The checker hash-loads and fully replays the bundle, requires its final draft to equal the revised manuscript, and joins the exact current roadmap/author pair to one bundle round. Every trace row must exactly copy author triage, conditional reason, targets, and claim authorizations from the raw-hash-bound sidecar. Re-run after every persisted deferral-loop revision.
5. **Deferral loop (`decision_state: user_review_required`):** surface the matrix + pending items (dissent adjudications, unresolved divergences, pending escalation approvals, G2(d) fail-closed acceptances) at the Stage 3' checkpoint. Each user answer is recorded as its typed record; any mandated scoped Phase 2B′ re-verification is dispatched and completes; the sidecar is RE-PERSISTED (`revision: n+1`, `supersedes_hash`); the checker RE-RUNS; only then does the recomputed outcome re-surface. Repeat until no pending state remains. Re-applying a criterion is a verification judgment the orchestrator never makes — an undispatchable/crashed 2B′ call is recorded as a `ReapplicationRecord` with `cannot_verify_reason: "dispatch_failed: <why>"` (a transport fact, not a judgment).
6. **Abort surfacing:** every `[RE-REVIEW-ABORT: <reason>]` (closed set: `phase1_lint_failed`, `phase2a_lint_failed`, `phase2b_lint_failed`, `manifest_incomplete`, `manifest_hash_mismatch`, `criteria_drift`, `synthesis_mismatch`) is fail-closed — no decision is emitted; the orchestrator surfaces the abort verbatim at the Stage 3' checkpoint with the failing artifact/invariant named, and the user chooses how to proceed (fix inputs and re-run / legacy flag / abandon). Never convert an abort into a decision or a silent legacy run.
7. **Route the outcome:** Accept/Minor → Stage 4.5 directly (Stage 3' → 4.5 handoff row in `pipeline_orchestrator_handoffs_and_transitions_detail.md` — the sidecar's frozen `previously_missed`/`indeterminate` records travel as gate input); Major → coaching → Stage 4' (the new Roadmap carries any `REV-PM-<n>` forward-seed items; the sidecar rides through 4' to 4.5 via the extended Stage 4/4' → 4.5 handoff row). `reject_recommended: true` surfaces at the checkpoint as advisory severity context (abandonment is the standing any-stage user exception, not a state-machine transition). A Major driven only by items the author declined gets the explanation and limitations-only option in Declined Items above.

**Producer obligations (Stage 3 side):** emit the closed immutable `revision-roadmap/1.1` core with `obligation_class`, exact `source_refs`, bounded cost/consequence, proposed targets, verification criteria, and raw draft/manifest bindings. Required Item Details use contiguous `R<n>` references derived only from immutable source order filtered to `must_fix`; author view/triage never enter. Author decisions are built later into a separate hash-bound sidecar and cannot mutate this core.

**Legacy boundary (`ARS_RE_REVIEW_LEGACY=1`):** only an explicit legacy dispatch may use the archived 1.0 schemas/checker under `shared/contracts/re_review/legacy/v1_0/` and `scripts/legacy/`. The current checker never accepts 1.0 or a mixed chain. Legacy output is visibly `[LEGACY-NO-CONTRACT]`, has no current author/bundle witness, and cannot be represented as current 1.1 replay.

