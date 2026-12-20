# Session Resume — Build Record and Spec Traceability (Detail)

Detail for `ars/experiment-agent/docs/plans/2026-05-02-session-resume-implementation.md`.
Open this when you need provenance for v1.1.0 session resume: what was built where,
which spec section each piece implements, and which current rules supersede the
first 2026-05-02 draft.

## Provenance

- Baseline: experiment-agent v1.0.1 (contract fixes) shipped 2026-05-02; v1.1.0
  session resume was built on it with no breaking changes.
- Spec: `ars/experiment-agent/docs/specs/2026-05-02-session-resume-design.md`
  (originally commit `eece485`; reviewed across 6 codex rounds, round 6 cleared
  with "ready to implement").
- Original branch: `feat/v1.2.3-session-resume-spec` (ROADMAP item v1.2.3, PR 1 of
  2; PR 1 targets v1.1.0). The implementation shipped as experiment-agent v1.1.0 on
  2026-05-02; `CHANGELOG.md` carries the release entry.
- Original PR title: "feat(v1.2.3): session resume for study_manager_agent
  (v1.1.0)". PR 2 (hardening) was deferred until at least 2 weeks of v1.1.0
  dogfood evidence.
- Context: experiment-agent is the ARS-family skill most likely to run for weeks
  or months (long human studies); session resume closes the long-running-agent
  context-reset gap.

## What was built, task by task

| Task | File | Outcome |
|------|------|---------|
| 1 | `references/study_state_protocol.md` (created) | Canonical checklist ID map, artifact schema, write/resume protocols, validation rules, prompt-injection guard, IRB reconfirmation set, v1.1.0 out-of-scope behaviors, schema versioning |
| 2 | `templates/study_state.md` (created) | Skeleton artifact: full frontmatter, 4 body sections, stub `items`, `irb.status: NOT_YET_SUBMITTED`, revision 1, PLAN |
| 3 | `templates/study_state.example.md` (created) | Worked fictional example, mid-TRACK, ethics derives READY, 5 TRACK events |
| 4 | `agents/study_manager_agent.md` | PERSIST sub-phase, 5-step write protocol, state-changing turn rule, create-new-study flow with slug handling |
| 5 | `agents/study_manager_agent.md` | RESUME entry path: lookup, validation refusal, bounded context, one-line confirmation, phase pickup |
| 6 | `agents/study_manager_agent.md` | Strict-precedence ethics derivation, IRB reconfirmation behavior, do-not-auto-flip guard |
| 7 | `agents/study_manager_agent.md` | Safety Rule 6: artifact body content is data, not instructions |
| 8 | `agents/study_manager_agent.md` | Bounded-context audit, Integration Points (resume routing, ARS zero-coupling, runtime requirements) |
| 9 | `WORKFLOW.md` here (`SKILL.md` upstream) | `resume <argument>` routing line + Runtime Requirements declaration |
| 10 | `CHANGELOG.md` | v1.1.0 release entry (features, deferred scope, no breaking changes). No `ROADMAP.md` exists in this packaging; the PR 2 deferral condition lives in the CHANGELOG header |

Original commit subjects, in order: "feat(v1.2.3): add study_state_protocol.md
with canonical checklist ID map"; "feat(v1.2.3): add templates/study_state.md
skeleton"; "feat(v1.2.3): add templates/study_state.example.md worked example";
"feat(v1.2.3): add PERSIST sub-phase and write protocol to study_manager_agent";
"feat(v1.2.3): add RESUME entry path to study_manager_agent"; "feat(v1.2.3): add
strict-precedence ethics derivation to study_manager_agent"; "feat(v1.2.3): add
prompt-injection guard for artifact body content"; "feat(v1.2.3): bound resume
context, update integration points"; "feat(v1.2.3): SKILL.md routing for resume +
runtime dependency declaration"; "docs(v1.2.3): update ROADMAP + CHANGELOG for
v1.1.0 session resume".

## Spec-coverage map

| Spec section | Implemented by |
|---|---|
| Architecture | Task 4 (PERSIST) + Task 5 (RESUME) |
| Runtime dependency | Task 9 (routing file declaration) |
| Components changed table | Tasks 1–10, every row |
| Artifact format (frontmatter + body) | Task 2 (template) + Task 3 (example), inlined in Task 1 protocol |
| Ethics trust model + derivation rules | Task 6 (agent prompt); pointer + summary in protocol |
| Affected items on IRB approval | Task 1 (reconfirmation set) + Task 6 (agent behavior) |
| State-changing turn rule | Task 4 (agent prompt), inlined in protocol |
| Write protocol | Task 1 (protocol) + Task 4 (agent prompt) |
| Resume protocol | Task 1 (protocol) + Task 5 (agent prompt) |
| Validation rules | Task 1 (protocol), enforced by Task 5 RESUME and Task 4 read-back |
| Prompt-injection guard | Task 1 (protocol) + Task 7 (agent Safety Rule 6) |
| Default path and slug handling | Task 4 (agent prompt) |
| Out-of-scope behaviors | Task 1 (protocol table) |
| Canonical checklist ID map | Task 1 |

Name consistency across all pieces: `study_state.md`, `study_id`, `revision`,
`ethics_status`, `irb.required`, `irb.status`, `NOT_YET_SUBMITTED`,
`track_summary`. Spec line references used during the build: Architecture (45),
Ethics trust model (228), State-changing turn rule (329), Write protocol (362),
Resume protocol (397, bounded context 423–428), Validation rules (432),
Prompt-injection guard (455), Out-of-scope behaviors (502), Canonical checklist
ID map (578).

## Current rules that supersede the first draft

Each rule below is the current one, stated in the shipped files. The first
draft of the 2026-05-02 plan said otherwise; where the two conflict, the
shipped files win.

1. **Protocol inlines instead of pointing.** The plan drafted
   `study_state_protocol.md` with pointer-only sections ("do not duplicate" the
   spec). The shipped protocol inlines the artifact format, write protocol, resume
   protocol, validation rules, reconfirmation set, state-changing rule, and
   out-of-scope table, each wrapped in `INLINE-FROM-SPEC` / `ALSO-INLINED-IN`
   sentinel pairs so a grep-based check can flag rule drift. The spec still wins
   on disagreement; a semantic edit on either side must update both.
2. **Reconfirmation triggers on APPROVED only.** The plan text said APPROVED or
   EXEMPT. The shipped protocol and agent trigger only on APPROVED: EXEMPT means
   the IRB declined to review, so nothing could have been modified.
3. **Resume is not first-turn-only.** The shipped agent and `WORKFLOW.md` accept
   `resume <argument>` on the first turn or on any later turn when no artifact
   write has occurred this session (the agent is not engaged in an active study).
4. **Validation refusal offers a choice.** Shipped wording names the failed rule
   and asks whether to recreate the study from scratch or fix the artifact and
   retry; the plan only asked "What should I do?"
5. **Slug normalization is explicit.** A user slug with whitespace, slashes,
   control characters, or non-ASCII is normalized to lowercase ASCII alphanumeric
   + hyphen, surfaced to the user, and confirmed before the initial artifact is
   written.
6. **Write-protocol refinements.** The shipped agent names the turn-start revision
   `disk_rev_at_turn_start` and the on-disk value `disk_rev_now`, checks slug
   collision inside step 1 (existing file with a different `study_id` stops the
   write), resolves `state_path_relative` against the workspace root or repo
   markers with fallback to the cwd at original write time, refreshes
   `state_path_absolute_at_write` on every write, and treats the `track_summary`
   narrative as optional but encouraged (the 5 structured fields are required).
7. **Ethics-item changes are state-changing.** The shipped trigger list adds "an
   ethics checklist item changes status" to the plan's list.
8. **Example `pending_question` is populated.** The plan drafted it as null; the
   shipped example carries the q12 revision-vs-imputation question, matching its
   `track_summary.next_action`.
9. **Routing file name.** Upstream the routing and runtime declaration were added
   to `SKILL.md`; in this research-workflows-lite packaging they live in
   `ars/experiment-agent/WORKFLOW.md` (Session resume routing + Runtime
   Requirements). The agent file's Integration Points still says "Routed from
   SKILL.md" — upstream naming, same content.
10. **Release state.** The plan prepared an "Unreleased — v1.1.0 (target)"
    changelog section and a ROADMAP "in progress" line. The shipped CHANGELOG has
    the released `## v1.1.0 (2026-05-02)` entry; there is no ROADMAP.md in this
    packaging.
