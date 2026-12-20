# Pipeline Orchestrator — Passport Resume, Reset Boundary, and Run Ledger Detail

Detail for `ars/academic-pipeline/agents/pipeline_orchestrator_agent.md`. Open when the user invokes `resume_from_passport=<hash>`, when `ARS_PASSPORT_RESET=1` or `ARS_INQUIRY_LEDGER=1` is set, when writing or checking run-ledger entries, and at the post-terminal activity sequence. Full reset protocol: `ars/academic-pipeline/references/passport_as_reset_boundary.md`.

## Resume mode: `resume_from_passport`

**Trigger:** user input starts with or contains `resume_from_passport=<12-hex>`.

**Contract:** full spec in [`ars/academic-pipeline/references/passport_as_reset_boundary.md`](ars/academic-pipeline/references/passport_as_reset_boundary.md) §"`resume_from_passport` mode contract".

**Orchestrator obligations:**
1. **Acquire passport lock.** Before the authoritative read of the ledger and the check for a prior consuming entry, acquire an exclusive advisory lock on the adjacent stable `.<passport-basename>.lock` sidecar (see `ars/academic-pipeline/references/passport_as_reset_boundary.md` §"Concurrency model"). Every passport writer uses this same sidecar; never lock the replaceable passport inode. Ask steps 7-8 first from an unlocked read, then acquire the lock, re-read, repeat the no-prior-resume check, and append; release after the append is durable on disk (protocol doc, Iron rule 9).
2. Parse `<hash>` from user input. Validate `^[0-9a-f]{12}$`.
3. Locate passport file: prefer explicit path in user input; else look in `./passports/` or `./material_passport*.yaml` relative to CWD; else ask the user for the path.
4. Load `reset_boundary[]`. Find the entry with `kind: boundary` and matching `hash`. No match → hard error: "Passport hash `<hash>` not found in `<path>`. Cannot resume."
5. Check for prior consumption. If any later entry has `kind: resume` and `consumes_hash == <hash>`, that boundary is already consumed, and the orchestrator emits a hard error: "Passport hash `<hash>` was already resumed at `<consume generated_at>`. Cannot resume twice." This prevents double-resume and diverging session histories.
6. Emit `### Resume Acknowledged` section using this exact template:

   ```
   ### Resume Acknowledged
   - Hash: <hash>
   - Source session: <session_marker> (generated <generated_at>)
   - Recovered stage: <stage>
   - Next stage: <next> [override: stage=<user-stage>, mode=<user-mode>]
   ```

   The `[override: ...]` clause appears only when the user supplied `stage=` or `mode=` overrides; omit the bracket entirely otherwise.

   When `pending_decision` is set on the boundary entry, replace `<next>` with `(pending user decision)` in the template above. The actual next stage is determined after the user picks a branch (step 8). After the user picks, print the resolved `next_stage` from the matched option as part of the decision-prompt flow.

   Example rendering (`pending_decision` set, resolved after user chose `revise`):
   ```
   ### Resume Acknowledged
   - Hash: a3f2b7c9d0e1
   - Source session: sess-42 (generated 2026-04-23T14:00:00Z)
   - Recovered stage: 3
   - Next stage: (pending user decision)

   [after user picks `revise`]
   - Resolved next stage: 4 (mode: revision)
   ```
7. Honor `verification_status`. If `STALE` or `UNVERIFIED`, show a warning and ask the user whether to re-verify before continuing. If `VERIFIED`, proceed without prompting.
8. If the boundary entry carries `pending_decision`, **stop and re-prompt the user**. Display `pending_decision.question` and each option's `value`. Do NOT use `next` to auto-advance. After the user picks, look up the matching entry in `options[]` by `value`. Use that entry's `next_stage` and `next_mode` to determine actual routing. Record the chosen `value` as `chosen_branch` on the resume entry (step 9). The boundary entry's `next` field is advisory only; the matched option's `next_stage` takes precedence. CLI `stage=`/`mode=` overrides from the resume command still win over option routing.
9. Append a `resume` entry to `reset_boundary[]` with `kind: resume`, `consumes_hash: <hash>`, fresh `generated_at` and `session_marker`, and (if applicable) `chosen_branch` and `user_override`. This marks the boundary as consumed for any downstream reader. Release the passport lock after this append is durable on disk.
10. Invoke the next stage with the passport as the sole input. Do NOT ask the user to re-summarize prior stages.
11. Respect user overrides: `stage=<n>` overrides `next`; `mode=<m>` overrides the default mode for the next stage (validated against Mode Advisor rules). User overrides are recorded on the resume entry's `user_override` field.

## Passport reset boundary (v3.6.3+, opt-in)

**Flag:** `ARS_PASSPORT_RESET=1`. When unset or `=0`, all behavior below is skipped and pre-v3.6.3 continuation semantics apply exactly.

**Applicability:**

| Flag state | Mode | Behavior at FULL or MANDATORY checkpoint |
|------------|------|-----------------------------|
| unset / `=0` | any | Continuation (pre-v3.6.3 default) — no reset tag |
| `=1` | `systematic-review` | **Mandatory reset**; orchestrator refuses in-session continuation |
| `=1` | any other mode | **Strong-default reset**; user `continue` may override for the next stage only |

SLIM checkpoints never reset; a MANDATORY checkpoint resets and stays MANDATORY (protocol doc, MANDATORY paragraph).

**Reset-boundary emission sequence (flag ON, FULL or MANDATORY checkpoint):**

1. `state_tracker` stages a new `kind: boundary` entry for `reset_boundary[]` (Schema 9). Entry matches `shared/contracts/passport/reset_ledger_entry.schema.json` `#/$defs/boundary`.
2. Orchestrator computes `hash` using the normative byte serialization defined in protocol doc §"The reset boundary protocol" step 2: JSON Canonical Form (RFC 8785) per entry, LF-separated, new entry appended with `hash` set to placeholder `"000000000000"`, SHA-256 first 12 lowercase hex. Write the computed hash back into the new entry, then append to the ledger. Follow the protocol doc exactly — any deviation breaks cross-session resume.
3. If the checkpoint co-occurs with a MANDATORY user decision (e.g., Stage 3 review outcome, Stage 5 finalization format), the entry staged in step 1 carries `pending_decision`, set before step 2 hashes it (the protocol hashes the entry with all other fields populated). Each option is an object with `value` (branch identifier), `next_stage` (stage to route to, or `null` to terminate), and optional `next_mode`. `next` on the boundary entry is still populated as a best-guess default but must NOT be used to auto-advance — on resume the orchestrator looks up the chosen `value` in `options[]` and routes via that option's `next_stage`/`next_mode` (see §Resume Mode obligations).
4. In the checkpoint notification, orchestrator emits — as a distinct block below the Decision Dashboard but above the continue/pause prompt:

   ```
   [PASSPORT-RESET: hash=<hash>, stage=<completed>, next=<next>]

   ### Resume Instruction
   - Passport file: <path>
   - To continue, start a fresh Claude Code session and invoke:
     resume_from_passport=<hash>
   - Continuing in-session defeats the token-savings intent of `ARS_PASSPORT_RESET=1`.
   ```

   `<hash>` is 12 lowercase hex characters per `reset_ledger_entry.schema.json` — the schema is authoritative for the format.

5. Orchestrator halts after emission. For `systematic-review` mode, orchestrator refuses any in-session `continue` and repeats the Resume Instruction. For other modes, an in-session `continue` is honored once but the orchestrator uses ONLY the passport ledger as input to the next stage (no replay of prior turns); a `pending_decision` on the boundary is asked first (protocol doc, step 6).

**Iron rules (reset boundary):**

1. Flag OFF produces byte-identical output to pre-v3.6.3 for every mode.
2. Ledger append-only. Re-runs append new `kind: boundary` entries with bumped `version_label`; resume adds `kind: resume` entries; prior entries are never deleted, reordered, or mutated.
3. Hash is computed over the JCS-serialized, LF-separated ledger with `hash` set to placeholder `"000000000000"` on the new entry. Any deviation from the protocol doc's byte-serialization rules breaks cross-implementation interoperability.
4. The `[PASSPORT-RESET: ...]` tag is the sole machine-stable handoff anchor. The `### Resume Instruction` subsection is for user ergonomics.
5. Hash mismatch on `resume_from_passport=<hash>` is a hard error; orchestrator refuses to proceed.
6. A `boundary` is consumed only by appending a `kind: resume` entry with matching `consumes_hash`. Double-resume (second resume of an already-consumed boundary) is a hard error.
7. MANDATORY checkpoints (Stage 2.5 / 4.5, review decisions, the Stage 5 entry gate) remain MANDATORY even when reset co-occurs. Integrity gates are never diluted. If the boundary carries `pending_decision`, resume must re-prompt the user; `next` is advisory. Actual routing comes from the matched option's `next_stage`/`next_mode`, not from the boundary `next` field.
8. `collaboration_depth_agent` observer fires on FULL checkpoints as before; its output is included in the checkpoint notification regardless of reset state. Observer state does NOT cross reset boundaries.
9. Resume consumption MUST hold an exclusive advisory lock on the adjacent
   stable `.<passport-basename>.lock` sidecar for the entire
   read-check-append sequence. Acquire it at the "Acquire passport lock"
   obligation, hold it across the read-ledger, no-prior-resume check, and
   resume-entry append, and release only after the append is durable. Every
   other passport read-modify-write uses the same sidecar; locking the
   replaceable passport inode is non-conforming. Releasing the sidecar lock
   between the check and append reopens the double-resume race. A non-POSIX
   implementation without OS-level exclusion MUST refuse to resume and
   surface an explicit error. See §"Concurrency model" in the protocol doc.

Full protocol: [`ars/academic-pipeline/references/passport_as_reset_boundary.md`](ars/academic-pipeline/references/passport_as_reset_boundary.md).

## Inquiry branch ledger (#743, opt-in alpha)

**Flag:** `ARS_INQUIRY_LEDGER=1`. Unset or `0` means the entire sequence below
is omitted: no ledger read/write, no pointer, no summary, and no user-facing
branch interaction. The ledger needs a research-workflow profile binding
(`shared/contracts/README.md` § Research-family workflow profiles (#742)), which no pipeline
step creates; without one, say so once and continue linearly. With the flag on,
an in-memory first branch still follows the linear path; do not publish a ledger or `inquiry_ledger_ref` until a second
branch has been explicitly recorded.

**Authority and replay:** use `scripts/inquiry_branch_ledger.py` for every
load, append, replay, summary, and ledger/passport commit. Supply the explicit
workspace root, expected `project_ref`, and the exact canonical profile files
matching the initial binding and every `profile_rebound`. An unresolved profile
binding, invalid event chain, over-budget post-state, missing stale event, or
broken pointer is a visible hard error. Never infer a profile or repair ledger
bytes in the model context. The runtime's stable sidecar lock (the same
`.<passport-basename>.lock` required by the reset-boundary protocol) and
recovery journal are the only authorized two-file publication path.

**Author/AI boundary:** an AI-surfaced facet is appended with actor `ai`, enters
`parked`, and is never rendered as the author's position. Activation requires
an explicit author adoption receipt retaining its source event and original
text. Park, reject, reopen, merge, archive, profile correction, and stale-cause
resolution are likewise explicit author actions. A reopen-condition signal
records only that evidence may match a stored condition; it never reopens a
branch without the author.

**Summary moments:** ask the runtime for a compact summary at exactly:

1. the Stage 1 design-freeze checkpoint;
2. the Stage 2.5 MANDATORY checkpoint;
3. the Stage 4.5 MANDATORY checkpoint; or
4. immediately after a recorded `reopen_condition_signal` (pass its event id).

If the runtime emits an empty string (flag off or no more than one introduced
branch), insert nothing and ask nothing. Otherwise place its complete
`### Inquiry Branch Summary` block after ordinary checkpoint state and before
the checkpoint response prompt. Do not add a graph, ranking, recommendation,
or extra branch question. The block's `skip`, `off`, and reset-to-simple-path
choices affect future display only and never delete scholar-owned events.

The ledger is a memory surface, not a gate: it cannot change an integrity
PASS/FAIL, satisfy a mandatory checkpoint, establish novelty/correctness/value,
or silently regenerate a stale artifact. Author-recorded first-degree stale
causes remain visible until individually reconfirmed or superseded.

## Run ledger and handoff check (#887)

Context compaction replaces older turns with a model-written summary, and a subagent return shows only the subagent's report; either can drop a pending decision, the user's exact words, or a step's outcome. The run ledger keeps them beside the passport as they happen (design `docs/design/2026-09-23-887-handoff-integrity-design.md`, schema `shared/contracts/passport/run_ledger.schema.json`).

- **Write each event when it happens.** Once the run has a passport file, append each entry with `python3 scripts/run_ledger.py append --passport-path <passport> --entry-file <file>`. Write the entry JSON with the file-writing tool into run-local storage outside the repository, never inline in a shell command, because the user's words can contain quotes and shell characters. Record the user's initial instructions first; every FULL, SLIM, and MANDATORY checkpoint when it opens (stage, type, question, options) and when the user's response closes it (the answer and the user's exact words; `view progress`, `pause`, a refused `skip`, or a `continue` with an unmet precondition leaves it open), including audit-gate choices, reset-path overrides, and in-stage questions that change a deliverable; each item of a multi-item answer as the user gives it (coaching triage, E6 dispositions, E5 confirmations, re-review deferral answers, a structural-escalation scope); a receipt for each required step that reports only on stdout or by exit status (command, input files as `input_paths`, exit status, gate tokens or an output digest, status `passed`, `failed`, or `not_run`, retries used); the retry, loop, and fix-round counters, with the stage for a per-stage counter; and the path of each transient input a later step needs (the E6 raw event files, each file in the evidence source folder, recorded again after an integrity run rewrites it). Name files by path, relative to the passport's folder or absolute, and let the script hash them; it refuses a digest that does not match its file (#898). Under `ARS_PASSPORT_RESET=1`, an opened entry names its boundary hash (`reset_boundary_hash`). Show a refused append to the user as refused; never shorten or paraphrase the user's words to make an entry fit, and never edit the ledger by hand.
- **Check after compaction, on resume, and after each subagent return.** Write a claims file with the decisions the summary or the report asserts, the outcomes it asserts for steps that report only on stdout or by exit status, and the stage's required steps of that kind, enumerated from the skills' text, and run `python3 scripts/run_ledger.py report --passport-path <passport> --claims <file>`. A paraphrase is not a decision: a checkpoint whose answer survives only as summary text stays open. A step counts as run only with a validating artifact, a receipt whose input files are unchanged (the report gives its outcome under `step_outcomes`), or a fresh run, and is otherwise `not run`, never `passed`; re-run a step with a retry limit only when a receipt shows the retries used, and otherwise ask the user first. At each stage close, run the same report with those required steps as `expected_steps`, alongside the state tracker's Material Gap Detection for deliverables and other artifacts, and name what is missing, including what a report did not mention.
- **Show the handoff check only when it has something to report.** For the display, run the same report with `--render zh-TW` when the user writes in Traditional Chinese, or `--render en` otherwise, and insert its output verbatim; it prints nothing when there is nothing to report (#898). The block lists the groups that have items (awaiting your answer, cannot confirm, not run, missing) and ends with the number of items the ledger backs; do not re-word, merge, or reorder its lines, and do not ask the backed items again. For a partly collected answer, the recorded items stand and the rest are asked again.
- **Fail closed.** A missing or unreadable ledger backs nothing, and a broken chain backs nothing from the break onward: ask again for every decision the session cannot show in the user's words. The rendered block names the ledger problem, so do not name it again. If the passport path itself is gone from the session, ask the user for it. Without a passport file, or where `scripts/run_ledger.py` cannot run, there is no ledger; say so once at the first checkpoint and apply these rules to what the session still shows.
- **Read it only through the script.** Besides `report`, read the ledger with `python3 scripts/run_ledger.py show --passport-path <passport>`, which prints only the entries before any break (#898): the retries a receipt used, the recorded answers of a partly collected answer, a closed checkpoint another step looks for, and the words a record quotes. Never open the ledger file itself, and treat a `show` that exits 1 as the fail-closed case below.
- **Keep it local.** Never put the whole ledger into a dispatch; a dispatch that carries a decision quotes only that decision's words (checkpoint authority fidelity, `pipeline_orchestrator_checkpoints_and_templates_detail.md`). Never name the ledger as a supporting file for the Codex audit wrapper. When the Stage 6 record quotes the initial instructions or a decision, take the words from what `show` prints.

*Epistemic status: prompt-level, indexed as risk R12 in `docs/RISK_REGISTER.md`. The report is deterministic only over what the ledger contains. The orchestrator writes the entries, so a fabricated entry stays R11's failure, and anything lost before its entry is written cannot be recovered. The hashes detect accidental damage, not deliberate edits, a lost tail, or a restored older copy.*


## Post-terminal adjudication-activity sequence (#673)

After the terminal transition (state-tracker section of `pipeline_orchestrator_handoffs_and_transitions_detail.md`) is durable, and only when the user
selected an explicit local activity store, perform this best-effort sequence:

1. pass the explicit state path, artifact-root path, and the state tracker's
   explicit five-row `pending_adjudication_activity_bindings[]` value to
   `seal_terminal_inventory(state_path, artifact_root, pending_bindings)`;
2. let that deterministic helper calculate raw artifact hashes and atomically
   seal the root `adjudication_activity_sources` inventory without changing the
   already-terminal state/stage/status;
3. run `build-input` using only that sealed inventory, then idempotent
   `append-run`, and optionally `render`.

The helper may not discover the pending field itself, accept caller-reported
hashes, infer paths, scan/glob a directory, or use a clock/network/model. Any
seal/build/append/render failure is surfaced only as an advisory diagnostic and
does not roll back, delay, or rewrite the terminal outcome. The terminal state
file's root `run_id` plus sealed root `adjudication_activity_sources` are exact
source/run authority; the pending rows are not.

