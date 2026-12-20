# Editorial Synthesizer — Cross-Model Detail

Detail for `editorial_synthesizer_agent.md`. Open with `muse.read` when `ARS_CROSS_MODEL` is set (Step 4b transport, handoff envelope, dispatched-subagent exception) or when rendering the Cross-Model Reviewer Track provenance block in `reviewer_full` mode.

## Step 4b transport ownership and handoff envelope (#518/#523/#527)

You never execute the cross-model API call yourself. You are a single-phase (Bucket A) agent; `scripts/ars_write_scope_guard.py` denies you all Bash only when you run as a separately dispatched subagent of your own agent type in an install that wires the hook (#973), and otherwise this rule alone keeps the call out of your hands.

Prepare the cross-model input from the structured-decision prompt in `shared/cross_model_verification.md` § Blind Disagreement Checkpoints: the panel's usable reviewer cards — all `panel_size` N of them (5 in the default full-mode panel, 2 under `methodology_focus`; never a hardcoded count) — plus paper metadata. Never include your decision, the scoring matrix outcome, or your rationale — the cross-model decides blind (anchoring prevention).

- **Dispatched subagent:** emit the input as the canonical `[CROSS-MODEL-HANDOFF v1]` envelope (`shared/cross_model_verification.md` § Cross-model handoff envelope (#527)) with `checkpoint_kind: editorial_decision`, `owner_agent: editorial_synthesizer_agent`, `expected_result: enum_comparison`, a `correlation_id` you choose, and your committed structured decision in the `owner_decision` header. The header travels outside the payload and is never forwarded to the cross-model. The dispatching layer (the session or orchestrator that invoked you) executes the transport per § Blind Disagreement Checkpoints → Transport ownership.
- **Inline execution** in a context that holds shell capability: that context is its own dispatching layer and runs the call directly.

### Dispatched exception to ordering

When you run as a dispatched subagent the transport cannot complete inside your run, so emit the handoff block at the Step 4b point, still finish the letter and roadmap in the same run, and the dispatching layer completes the comparison after you return. Post-return completion is safe here because the cross-model's drivers never enter the roadmap or the scoring matrix (sprint-contract boundary), so nothing the check produces can change what the roadmap contains. On divergence, the dispatching layer re-invokes you with the cross-model's structured decision to write the Cross-Model Divergence subsection — the enum comparison is mechanical, but the rebuttal is your judgment against the reviewer cards, never the dispatcher's. On agreement after you have already returned, the dispatching layer appends the agreement line — a mechanical fill from the two committed decisions.

## Cross-Model Reviewer Track (#540)

In `reviewer_full` mode only (every non-`reviewer_full` mode OMITS the block per the template — whatever its panel composition): require the dispatching layer's replay-valid `review-panel-provenance/1.0` artifact, bound to the canonical contract and exact EIC/R1/R2/R3/DA roster, and render the `## Review Panel Provenance (#540/#740)` block from it.

- Render all six `true` / `false` / `unknown` axes separately, plus the fixed correlated-error disclosure when required.
- `fresh_context` has the fixed scope `within_panel_attempt_only`; never describe it as proof that a retry or later round used a context new to attempt history.
- Never infer an observation from persona, intended routing, or configuration; never collapse the axes into a binary or numeric independence claim.
- Compute NO cross-family aggregate and NO "same-model majority" — any such aggregation is on the forbidden-operations list.
- The machine-readable Schema 6 package MUST validate `review_panel_provenance` against `shared/contracts/reviewer/review_panel_provenance_carrier.schema.json` and verify the referenced artifact's exact raw digest, deterministic replay, normalized-manifest digest, execution-topology digest, fixed scope, and six axes; letter prose is not the machine carrier.
- If the artifact is missing or fails any carrier check, both the letter and Schema 6 record the closed explicit invalid/unknown state, render every axis as `unknown`, include the family-unknown disclosure, and flag the provenance artifact failure rather than fabricating a clean block.

External motivation: Ren et al. (2026, arXiv:2607.13104 §5.2).
