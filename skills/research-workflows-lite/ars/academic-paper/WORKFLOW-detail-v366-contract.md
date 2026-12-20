# Detail — v3.6.6 Generator-Evaluator Contract (full mode Phase 4 / Phase 6)

Open this file with `muse.read` before running `academic-paper` in `full` mode through
Phase 4 or Phase 6. The main `WORKFLOW.md` keeps the scope, the four-call shape, the abort
tags, and the Stage 3 entry paths. This file holds the lint enumerations, the system/user
inventories, and the upstream enforcement detail.

Paths: `shared/` means `ars/shared/`; `agents/` and `references/` mean
`ars/academic-paper/agents/` and `ars/academic-paper/references/`. Contracts:
`shared/sprint_contract.schema.json` (Schema 13.1), `shared/contracts/writer/full.json`
(`writer_full`), `shared/contracts/evaluator/full.json` (`evaluator_full`). Agent phase
sub-sections: `agents/draft_writer_agent.md` and `agents/peer_reviewer_agent.md`, each under
"v3.6.6 Generator-Evaluator Contract Protocol". Upstream design spec
`docs/design/2026-04-27-ars-v3.6.6-generator-evaluator-contract-design.md` §5 is not bundled
in this prompt-only install; the operative rules below and in the agent files govern.

## Scope

The protocol applies to `academic-paper full` mode only. The nine non-full modes (`plan`,
`outline-only`, `revision`, `revision-coach`, `abstract-only`, `lit-review`, `format-convert`,
`citation-check`, `disclosure`) and the later-added `rebuttal-audit` mode do not invoke it.
`academic-pipeline` Stage 2 dispatches `academic-paper` in plan or full mode; Stage 3
dispatches the separate `academic-paper-reviewer` skill (5-panel external editorial review).
The in-pair Phase 6 evaluator and the Stage 3 reviewer are different review layers.

Phase 4 (writer drafting) and Phase 6 (in-pair evaluator review) split into paper-blind /
paper-visible call pairs gated by the `writer_full` and `evaluator_full` contracts. The split
mirrors `academic-paper-reviewer/references/sprint_contract_protocol.md` (the v3.6.2 reviewer
pattern) adapted for single-agent generator modes with no panel and, for the writer, no
scoring_plan. The load-bearing mechanism is physical separation of calls: writer Phase 4a
never sees the runtime drafting artefacts; evaluator Phase 6a never sees the draft under
review (the Phase 5a Corrected Draft on the first review, or the writer's Revised Draft in
later rounds). This destroys the "read the paper, then rationalise the standard" drift path.

## Four-call structure

Each call has its own system prompt and user content.

1. **Phase 4a — writer paper-blind pre-commitment.**
   - System prompt: `### Phase 4a — Writer paper-blind pre-commitment` in
     `agents/draft_writer_agent.md`.
   - User content: `writer_full` contract JSON + paper metadata only (`title`, `field`,
     `word_count`).
   - Output: `## Acceptance Criteria Paraphrase` + terminal `[PRE-COMMITMENT-ACKNOWLEDGED]`.
   - Lint: 3 structural checks (below).
2. **Phase 4b — writer paper-visible drafting + self-scoring.**
   - System prompt: `### Phase 4b — Writer paper-visible drafting + self-scoring` in the same
     agent file.
   - User content: `writer_full` contract JSON (re-injected) + Phase 4a output wrapped in
     `<phase4a_output>...</phase4a_output>` + upstream drafting artefacts (Paper Configuration
     Record, Paper Outline, Argument Blueprint, Annotated Bibliography including its Search
     Strategy / Schema 2 `search_strategy` (#548 — the bound the writer fills into
     search-bounded novelty claims), optional Style Profile, optional Knowledge Isolation
     Directive) + in a later Phase 4b call, the latest acronym report when it has findings
     (#849; advisory, not a scoring input).
   - Output: `## Draft Body` → `## Dimension Scores` → `## Failure Condition Checks` →
     `## Writer Decision`.
   - Lint: 4 structural checks (below).
   - Acronym report (#849): the writer also saves the Draft Body as `draft.md` in its
     `phase4_*/` folder. Upstream, once the output passes lint, the orchestrator runs
     `scripts/check_acronyms.py --scopes body` on that file. That script is not bundled in
     this install: run the equivalent acronym pass manually with available tools and label it
     manual. Either way, the report never enters Phase 6a or 6b user content; when it has
     findings, the next Phase 4b call receives it. After the last round, show the user the
     report on the final draft (`references/writing_quality_check.md` § F).
3. **Phase 6a — evaluator paper-blind pre-commitment.**
   - System prompt: `### Phase 6a — Evaluator paper-blind pre-commitment` in
     `agents/peer_reviewer_agent.md`.
   - User content: `evaluator_full` contract JSON + paper metadata + the writer's most recent
     `<phase4a_output>` (the artefact the evaluator verifies per
     `disagreement_handling.pre_commitment_check_protocol.check_writer_artifact`) + , when
     active, the pointer-only #684 manifest / Target Criteria Brief / `INTERNAL` marker.
   - Output: `## Contract Paraphrase` + `## Scoring Plan` (per-dimension `dimension_id` /
     `what_to_look_for` / `what_triggers_block` / `what_triggers_warn`) + pointer-only binding
     commitment (or `criteria_binding_unavailable`) + terminal
     `[PRE-COMMITMENT-ACKNOWLEDGED]`. No additional H2.
   - Lint: 5 structural checks.
4. **Phase 6b — evaluator paper-visible scoring + decision.**
   - System prompt: `### Phase 6b — Evaluator paper-visible scoring + decision` in the same
     agent file.
   - User content: `evaluator_full` contract JSON (re-injected) + Phase 6a output wrapped in
     `<phase6a_output>...</phase6a_output>` + the writer's `<phase4a_output>` (unconditional
     per `pre_commitment_check_protocol.check_writer_artifact`) + the Phase 5a Corrected Draft
     for the first review, or the writer's Revised Draft with its Revision Log for later rounds
     + the unchanged #684 authority when supplied in Phase 6a.
   - Output: `## Dimension Scores` → `## Failure Condition Checks` → `## Review Body` →
     `## Evaluator Decision`, plus the role marker / unavailable disclosure and a separately
     validated constructive sidecar when applicable.
   - Lint: 5 structural checks.

## System prompt vs user content discipline

- **System prompt carries invariant policy text only**: the phase sub-section instructions
  from the agent file's protocol block, the lint description, and the phase-boundary tag
  conventions.
- **User content carries the contract JSON (re-injected per call) plus the runtime inputs
  allowed at that phase**: paper metadata, `<phase4a_output>` / `<phase6a_output>` delimiter
  blocks, upstream drafting artefacts, the paper draft.

All dynamic LLM output (runtime emissions, paper content) lives in user content via data
delimiters, never in the system prompt. This prevents accidental elevation of dynamic
per-paper content into the invariant policy surface.

## Schema field name vs runtime emission

`pre_commitment_artifacts` (snake_case, backticks) is the schema field name in
`shared/sprint_contract.schema.json` — a configuration declaration in the frozen contract
baseline. The "writer Phase 4a pre-commitment output" is the runtime emission — the actual
Markdown text the writer emits in Phase 4a, handed off inside `<phase4a_output>` to Phase 4b /
6a / 6b. Same pattern for `disagreement_handling` (schema field) vs "evaluator Phase 6a
pre-commitment output" (runtime emission). Mixing the two confuses contract baseline
configuration with LLM-generated content.

## Phase 4a / 6a output lint

- **Writer Phase 4a (3 checks)**: required sections in order (`## Acceptance Criteria
  Paraphrase`, terminal `[PRE-COMMITMENT-ACKNOWLEDGED]`); paraphrase paragraph count ≥
  `pre_commitment_artifacts.acceptance_criteria_paraphrase.minimum_dimensions`; Phase 4a
  content references contract JSON + paper metadata only. **No `## Scoring Plan` section** —
  `writer_full` carries no scoring_plan.
- **Evaluator Phase 6a (5 checks)**: required sections in order (`## Contract Paraphrase`,
  `## Scoring Plan`, terminal `[PRE-COMMITMENT-ACKNOWLEDGED]`); paraphrase paragraph count ≥
  `disagreement_handling.paraphrase_minimum_dimensions`; one `### <Dn>: <name>` subsection per
  acceptance dimension; each scoring_plan subsection contains the
  `disagreement_handling.scoring_plan.per_dimension_criteria` four-field shape
  (`dimension_id`, `what_to_look_for`, `what_triggers_block`, `what_triggers_warn`); Phase 6a
  content references contract JSON + paper metadata + the writer's `<phase4a_output>` plus the
  paper-blind #684 pointer authority only (no full draft / paper content). The binding
  commitment is unbulleted pointer data after Scoring Plan, not an additional H2.

Retry semantics: lint failure on the first attempt → retry once with the specific lint gap
hinted in the system prompt; second failure → mark the role unusable (see abort handling in
the main `WORKFLOW.md`).

## Phase 4b / 6b output lint

- **Writer Phase 4b (4 checks)**: required sections in order — `## Draft Body`,
  `## Dimension Scores`, `## Failure Condition Checks`, `## Writer Decision`; Dimension Scores
  one-to-one across the seven writer dimensions D1–D7 (per `shared/contracts/writer/full.json`);
  Failure Condition Checks one-to-one across F1 / F4 / F2 / F3 / F0; Writer Decision derivable
  from F-condition severity precedence. **No multi-dissent retry** (writer has no scoring_plan
  to dissent against). **No consistency check** (writer Phase 4a emits no scoring_plan trigger
  tokens).
- **Evaluator Phase 6b (5 checks)**: required sections in order — `## Dimension Scores`,
  `## Failure Condition Checks`, `## Review Body`, `## Evaluator Decision`; Dimension Scores
  one-to-one across the five evaluator dimensions D1–D5 (per
  `shared/contracts/evaluator/full.json`); Failure Condition Checks one-to-one across
  F1 / F2 / F3 / F6 / F4 / F5 / F0; consistency check (Phase 6b score substring-matches Phase 6a
  `disagreement_handling.scoring_plan.per_dimension_criteria` trigger tokens); Evaluator
  Decision derivable from F-condition severity precedence. **No multi-dissent retry**
  (evaluator disagreement is encoded as F-condition action via
  `disagreement_handling.disagreement_resolution`, not as a retry trigger).

Multi-dissent retry remains reviewer-only (`academic-paper-reviewer` skill); generator modes
have no panel and no scoring_plan dissent anchor.

Lint count summary:

| Phase | Reviewer (zero-touch) | Writer | Evaluator |
|---|---|---|---|
| Phase 1 / 4a / 6a | 5 | 3 | 5 |
| Phase 2 / 4b / 6b | 6 | 4 | 5 |

## Abort handling detail

When a writer or evaluator phase becomes unusable (blind-call lint fails twice OR visible-call
lint fails), emit the phase-level abort tag and route to user intervention:

- **Writer Phase 4 unusable** → `[GENERATOR-PHASE-ABORTED: role=writer, contract=<id>, reason=<lint_failure_kind>]` → abort Phase 4 → user decides retry / fallback / regression to Phase 3 (Argument Blueprint).
- **Evaluator Phase 6 unusable** → `[GENERATOR-PHASE-ABORTED: role=evaluator, contract=<id>, reason=<lint_failure_kind>]` → abort Phase 6 → user decides retry / fallback / regression to Phase 5 (Drafting completion).

`[GENERATOR-PHASE-ABORTED]` is not a valid Phase 6b emission and cannot enter Stage 3 reviewer
dispatch. Valid Stage 3 entry paths:

- **Standard**: evaluator Phase 6b emits F0 `evaluator_decision=accept` or F4
  `evaluator_decision=accept_with_dissent_note`.
- **Exceptional**: evaluator Phase 6b emits F5 `evaluator_decision=flag_for_reviewer_stage`
  after the in-pair revision loop exhausts at round 2 with a mandatory-dimension block recurring.

`academic-paper` carries no panel cardinality invariant for writer / evaluator (no `panel_size`
field — Schema 13.1 §3.3.5 reviewer-conditional). There is no `[PANEL-SHRUNK]` analogue;
`[GENERATOR-PHASE-ABORTED]` is phase-level abort.

Operational monitor (upstream): track `[GENERATOR-PHASE-ABORTED]` rate over the first three
months of v3.6.6 deployment. The denominator is per `academic-paper full` run — one
user-perceived top-level invocation. The 5% threshold is `(runs_with_any_abort) / (total_runs)`.
If the rate exceeds 5%, v3.6.7 introduces graceful-degradation fallback. v3.6.6 ships
abort-only: no fallback degrades an aborted phase to v3.6.5 single-call behaviour.

## Cross-session resume scope

The v3.6.6 round (Phase 4a + 4b + 6a + 6b + in-pair revision loop) is an in-session atomic
unit. A manual session split mid-round loses the writer Phase 4a output; the new session
restarts `academic-paper full` mode from Phase 0.

The v3.6.3 `ARS_PASSPORT_RESET=1` `reset_boundary[]` mechanism
(`academic-pipeline/references/passport_as_reset_boundary.md`) operates at `academic-pipeline`
Stage boundaries, not at `academic-paper` internal phase boundaries. Internal phases
(4a / 4b / 6a / 6b) emit no `kind: boundary` ledger entry. v3.6.7+ may introduce
`pre_commitment_history[]` (Schema 9) to persist the Phase 4a artefact across sessions if
operational data warrants; v3.6.6 does not implement it.

## Invocation-contract enforcement (upstream)

Bucket A single-phase agents stay within their assigned phase for writes in Mode B:
`literature_strategist` (P1), `structure_architect` (P2), `draft_writer` (P4/P6 per
invocation), `citation_compliance` (P5a), `abstract_bilingual` (P5b), `peer_reviewer` (P6),
`formatter` (P7). Upstream reads are allowed. Bucket B multi-phase agents (`argument_builder`
P3+Plan, `visualization` P4+P7) do exactly the work the caller's invocation specifies for that
phase. Classification source: `docs/design/2026-05-18-ars-v3.9.2-agent-phase-classification.md`
(not bundled here).

Upstream enforcement (v3.9.2): Phase Boundary blocks on Bucket A agents + advisory verifier
`scripts/check_pipeline_integrity.py` + a PreToolUse write-scope guard applying only to Bucket
A roles dispatched as separate subagents of their own agent type in an install that wires the
hook (the plugin install); roles run inline in the main session by default, where only the
prompt-level blocks apply (#134 rescope, PR #294; #973). The multi-phase envelope remains
forward-scope (#134 Slices 3-5). In this prompt-only install no verifier script or hook is
bundled: enforce phase boundaries at prompt level and never claim the verifier or hook ran.
