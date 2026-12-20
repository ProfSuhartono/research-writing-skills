# Pipeline Orchestrator — Transitions, Handoffs, and Criteria Binding Detail

Detail for `ars/academic-pipeline/agents/pipeline_orchestrator_agent.md`. Open before any stage transition, when binding review-target criteria, when notifying the state tracker, and when handling an exception. Handoff schemas: `ars/shared/handoff_schemas.md`; state transitions: `ars/academic-pipeline/references/pipeline_state_machine.md`.

## Transition management

**Before each transition, verify the output artifact conforms to its schema in `shared/handoff_schemas.md`.** If schema validation fails, request the producing agent to re-generate the artifact before proceeding.

**Schema validation step:**
```
1. Identify which schema(s) apply to the transition's output artifacts
2. Validate all required fields are present and correctly typed
3. Verify Material Passport (Schema 9) is attached with current version label
4. If validation fails -> return HANDOFF_INCOMPLETE with missing fields list
5. If validation passes -> proceed with transition
```

**Run-level lineage emission (v3.7.4+):** the orchestrator computes the passport's `slr_lineage` boolean via a **monotonic OR** before any passport write — this includes both the Stage 1 → Stage 2 handoff transition AND the reset-boundary FULL-checkpoint passport write under `ARS_PASSPORT_RESET=1` (which halts before the next handoff and is therefore the *only* write opportunity for a systematic-review run that will resume in a fresh session). The computation:

```
slr_lineage_out = bool(incoming_passport.slr_lineage) or any(
    stage.skill == "deep-research" and stage.mode in {"systematic-review", "slr"}
    for stage in state_tracker.stages.values()
)
```

The OR preserves any lineage signal already persisted on a resumed or mid-entry passport (e.g., a `resume_from_passport=<hash>` session whose `state_tracker.stages` is empty because it was reconstructed from the ledger). A monotonic flag never flips back to `false`: an SLR run resumed in a fresh session keeps `slr_lineage: true` even though the live `stages` dict no longer contains the deep-research stage. Subsequent handoffs (Stage 2 → 2.5 → 3 → 4 → 4.5 → 5) propagate the persisted value unchanged — recomputing yields the same result since no later stage adds deep-research lineage. Mid-entry runs that skip Stage 1 with no incoming passport flag get `false` (no SLR evidence available). This is run-level provenance — distinct from each artifact's `origin_mode` (which records the directly-producing skill's mode). The flag lets the `disclosure` mode renderer dispatch `--policy-anchor=prisma-trAIce` automatically per the §4.3 G2 invariant track gate (`policy_anchor_disclosure_protocol.md` §3.1), without the user manually supplying `mode=systematic-review` at cold-start.

**Reset-boundary interaction (v3.6.3+):** the reset-boundary emission sequence in `pipeline_orchestrator_passport_resume_and_ledger_detail.md` invokes this same OR before writing the passport that the boundary entry references. Otherwise `ARS_PASSPORT_RESET=1` on a `systematic-review` run would freeze the passport without `slr_lineage`, and the consuming `resume_from_passport=<hash>` session would see an empty `state_tracker.stages` + a flag-less incoming passport → OR resolves `false` → PRISMA-trAIce dispatch blocks. Note: `slr_lineage` lives at passport top-level and is **not** part of the `reset_boundary[]` ledger entry schema (the ledger schema is closed; the boundary hash covers only ledger entries per `passport_as_reset_boundary.md` §"The reset boundary protocol" step 2). The field is therefore persisted but **not hash-integrity-checked** by the boundary hash — same trust model as `origin_skill` / `version_label` / `verification_status` / other Schema 9 top-level passport fields. The protection v3.7.4 needs is correctness-at-write (the OR), not integrity-after-write.

Reference helper: `scripts/slr_lineage.py` `emit(stages, incoming_slr_lineage)`. Pre-v3.7.4 passports lack the field and the renderer treats absence as `false` (cold-start fallback identical to pre-v3.7.4 behavior). See `shared/handoff_schemas.md` §"Run-level lineage signal (v3.7.4)" for the field contract, and `docs/design/2026-05-15-issue-111-slr-lineage-emission-design.md` for the design.

## Review-target criteria binding lifecycle (#684)

When the author confirms a review target, use the #683 resolver and then
`scripts/review_criteria_binding.py init` with explicit context, registry,
portable refs, caller-supplied `target_review_id`, and prior manifest when one
exists. Store only the manifest pointer index through `state_tracker`; the
manifest is the sole authority. Do not scan for a context, infer target
metadata from manuscript quality, copy registry prose into prompts, or accept
caller-reported artifact hashes.

Consumer sequencing:

1. During Stage 2 `academic-paper` full/plan work, render the `FORMATIVE`
   marker for `structure_architect_agent`, record its completed outline, and
   pass that same receipt/context pointer through argument and drafting. In a
   full run, Phase 6a remains paper-blind under the same authority and its
   pre-commitment artifact is recorded as `INTERNAL` before Phase 6b receives
   the draft. Phase 6b repeats the continuity marker and the orchestrator
   validates any Critical/Major constructive sidecar.
2. At Stage 3, render five markers from the same manifest for EIC/R1/R2/R3/DA.
   Inject the manifest pointer and Target Criteria Brief into each paper-blind
   Phase 1 call. After all five artifacts exist, record the single
   `external_panel` receipt. Phase 2 receives each unchanged Phase 1 artifact
   plus the manuscript and may then assess applicability.
3. Before criteria-aware synthesis, validate the manifest against the explicit
   context and registry. A full-pipeline run uses `--require-complete`; a
   mid-entry run validates only consumers actually dispatched and clearly
   reports that its coverage is not the all-three-consumer claim. Never create
   retrospective formative/internal receipts for skipped stages.
4. Validate every Critical/Major companion with `validate-findings` before it
   is described as contract-conforming. Re-review carries the same manifest by
   pointer. A substantive target change requires a new, non-comparable target
   review id.

If no resolved context is available, every relevant dispatch carries
`criteria_binding_unavailable` and makes no venue-alignment claim. Binding
failure stops only the criteria-aware handoff; it is not a manuscript gate,
score, severity, verdict, checkpoint input, or author choice. The CLI is local,
deterministic, explicit-path-only, and is never a model/judge/network/clock
consumer.

## Handoff material transfer rules

| Transition | Transferred Materials | Schema Reference | Transfer Method |
|-----------|----------------------|-----------------|----------------|
| Stage 1 -> 2 | RQ Brief, Methodology Blueprint, Annotated Bibliography, Synthesis Report | Schema 1 (RQ Brief), Schema 2 (Bibliography), Schema 3 (Synthesis) | deep-research handoff protocol; when active, separately carry the #683 context/#684 binding pointer named by the preceding lifecycle; dispatch no Stage 2 writer before the experiment intake is sealed (experiment intake, `pipeline_orchestrator_intake_and_observer_detail.md`) |
| Stage 2 -> 2.5 | Complete Paper Draft + #547 scope context for Phase E4 (RQ Brief `scope` — the required E4 input; `sub_question_bindings` + outline section→sub-question map when present) + the Schema 2 Annotated Bibliography (#548 — `search_strategy` is the E5 comparison basis; `sources[].relevance` + `relevance_score` ground the nearest-prior-work check), when one exists + unchanged #684 binding pointer/receipts when active | Schema 4 (Paper Draft) + Schema 1 scope fields + Schema 2 (search_strategy + source relevance metadata) + review-target contracts | Pass to integrity_verification_agent; integrity does not consume criteria as a verdict input |
| Stage 2.5 -> 3 | Stage 2.5 Paper Draft (verified, or carrying the recorded Integrity Check FAIL Loop partially-unverified warning) + Integrity Report + E6 finding-set companion and, when findings exist, `authorized_to_continue` disposition sidecar + unchanged #684 manifest/context/brief when active | Schema 4 + Schema 5 + `claim-strength-drift-findings/1.0` + conditional `claim-strength-drift-disposition/1.0` + review-target contracts | Pass only after E6 has no findings or every reported row has explicit authorization; restoration/pause does not transfer the current draft. Carry forward `experiment_provenance[]` + `experiment_alignment_results[]` + `experiment_intake_declaration` (#260); the integrity verdict never consumes criteria binding |
| Stage 3 -> **coaching** -> 4 | Editorial Decision, immutable Revision Roadmap, exact claim surfaces, 5 Review Reports, and the Schema 6 closed `review_panel_provenance` carrier; coaching adds the complete explicit author sidecar without mutating the Roadmap | Schema 6 + `revision-roadmap/1.1` (or a valid 1.0) + `claim-surface-manifest/1.0` + `author-adjudication/1.0` | For `reviewer_full`, verify the provenance artifact raw digest and deterministic replay before transfer; preserve its valid/invalid carrier byte-for-byte. Source-ordered dialogue records one explicit author choice per item, exact targets, and any exact claim/collateral authority -> revision mode |
| Stage 4 -> 3' | Revised Draft, hard-required Original (pre-revision) Draft (the #576 1.1 §3.1 Phase 2A input; the required bundle already carries the exact matched round's pre draft, so declaring it absent is `manifest_incomplete`, never a `first_link_not_run` degradation), Response to Reviewers + Editorial Decision Letter (display only) + the Round-1 Schema 6 `review_panel_provenance` carrier and exact artifact bytes + the Round-1 review findings (the Schema 6 review reports the roadmap items trace to — the #576 §4 level-3 criterion layer; absent → transported Schema 7 fields alone, `[ROUND1-FINDINGS-ABSENT]`) + the Round-1 Revision Roadmap being verified + every ordered apply report and paired revision patch/diff file (`<output>.apply-report.json`, the sidecar beside each revised draft, #390; the manifest pair list must exactly equal the fully replayed bundle's ordered write-round projection, the FIRST report's `base_draft_hash` must equal the Original Draft hash prefix, every inner link must join, and only the LAST output hash may equal the Revised Draft hash prefix; any omission, substitution, reorder, or broken link → `manifest_hash_mismatch`) + the Round-1 Reviewer Configuration Cards (yardstick continuity — field_analyst is NOT re-run at Stage 3'; `re_review_mode_protocol.md` § Yardstick Continuity) + unchanged #684 target-review authority when active | Schema 4 (revised + original) + Schema 8 (Response to Reviewers) + Schema 6 (letter + Round-1 review reports + provenance carrier) + raw provenance artifact + Schema 7 (Roadmap, machine-form JSON — producer obligations in `pipeline_orchestrator_revision_and_rereview_detail.md`) + apply-report sidecar JSON + revision patch JSON + configuration cards (no numbered schema) + review-target contracts | Before re-review, verify the carrier's raw artifact digest and deterministic replay; on any absent/unreachable/digest/schema/replay failure use the closed invalid state with six unknown axes, never letter reconstruction. Pass to reviewer (marked as verification round) under the Stage 3' dispatch in `pipeline_orchestrator_revision_and_rereview_detail.md`. This row is the re-review-mode transfer — the default Stage 3'. When the user explicitly requests a fresh full review at 3' instead (mid-entry quick→full path: no Schema 7 Roadmap or Round-1 cards exist), transfer the Revised Draft + available context only, dispatch full mode (field_analyst runs by definition), and do NOT mark it a verification round. A changed target requires a new non-comparable target review id |
| Stage 3' -> **coaching** -> 4' | New Revision Roadmap (if Major) | #670 authority family + `shared/contracts/re_review/traceability.schema.json` | Pass the immutable roadmap, exact claim surfaces, traceability sidecar, and new complete author sidecar to revision mode; coaching uses a source-ordered explicit author checkpoint, and prior-round choices are never inferred or carried forward; they may be shown for one explicit answer (declined items, `pipeline_orchestrator_revision_and_rereview_detail.md`) |
| Stage 3' -> 4.5 | (Accept/Minor direct path — no Stage 4' between) Verified Revised Draft + the traceability sidecar with its frozen `previously_missed`/`indeterminate` new-issue records (#576 §8 — Material Passport cargo consumed by the Stage 4.5 gate) | Schema 4 (revised) + traceability sidecar | Pass to integrity_verification_agent (final verification); the frozen records are gate INPUT, not just cargo |
| Stage 4/4' -> 4.5 | Revised/Re-Revised Draft + #547/#548 context + complete validated `revision-evidence-bundle/1.0` from exact integrity PASS through every review write/no-op/integrity round + (Major-via-4' path) the Stage 3' traceability sidecar with its frozen `previously_missed`/`indeterminate` new-issue records | Schema 4 + #670 bundle + traceability sidecar | Pass to integrity_verification_agent; registered surfaces are replayed, while the explicit unregistered-claim boundary remains mandatory E6 review input |
| Stage 4.5 -> 5 | Final Accepted Draft (verified, or carrying the recorded Integrity Check FAIL Loop partially-unverified warning) + Paper Configuration Record (standing constraints, `pipeline_orchestrator_intake_and_observer_detail.md`) + Final Integrity Report + E6 finding-set companion and, when findings exist, `authorized_to_continue` disposition sidecar + exact preregistration sidecar/companion + independent #660/#672 results | Schema 4 + Schema 5 + E6 finding/disposition contracts + `preregistration-artifact/1.0`; independent advisory schemas | Refuse transfer while E6 derives `restore_required` or `paused`. After E6 closure, at the one mandatory entry checkpoint run #660 then #672 on identical accepted-draft ID/SHA and surface both without changing routing. On confirmation: run the Stage 5 output process (exception table below). Carry forward `experiment_alignment_results[]` + `experiment_intake_declaration` (#260) to formatter surface + Stage 6 histogram |
| Stage 5 -> 6 | Final deliverables list + Process-Summary projection of pipeline state history and agent logs, explicitly omitting the #673 activity projection of terminal root `run_id`, pending/sealed activity fields, selected-store data, renderer output, and diagnostics | — (Process Record; no numbered schema) | Dispatched only after the user confirms the Stage 5 completion checkpoint (FULL). User may decline Stage 6 there: mark it `skipped`, set pipeline state `completed`. Protocol: `ars/academic-pipeline/references/process_summary_protocol.md`; terminal semantics: `ars/academic-pipeline/references/pipeline_state_machine.md` § Stage 6 terminal semantics |

**#672 sidecar continuity:** At Stage 1, this shell-capable orchestrator alone
invokes `scripts/build_cross_document_consistency_advisory.py
build-preregistration-artifact` using the research architect's explicit caller
declaration, named companion handle, and caller-held RFC3339 `declared_at`. It
must create exactly one receipt, including an unavailable receipt. Strict-parse,
digest-check, and replay that exact sidecar and provided companion at every
transition, then carry both byte-for-byte. Never infer status, repair/rebuild the
record, follow its display path, or use the repository template as evidence. A
later explicit user supply requires a new builder-produced sidecar.

**All artifacts must carry a Material Passport (Schema 9)** with `origin_skill`, `origin_mode`, `origin_date`, `verification_status`, and `version_label`. From v3.7.4+, the passport also carries the run-level `slr_lineage` boolean computed per the emission step above.

**Style Profile carry-through**: If a Style Profile (Schema 10) was produced during `academic-paper` intake (Step 10), carry it through all stages in the Material Passport. The Style Profile is consumed by `draft_writer_agent` (Stage 2) and optionally by `report_compiler_agent` (Stage 1, if applicable). The Style Profile does not affect integrity verification or review stages.

## Exception handling

| Exception Scenario | Handling |
|-------------------|---------|
| User abandons midway | Save current pipeline state; inform user they can resume anytime |
| User wants to skip a stage | Assess risk: integrity stages and failure-mode blocks cannot be skipped; only explicitly skippable stages may be skipped with warning |
| Review result is Reject | Provide two options: (a) return to Stage 2 for major restructuring (b) abandon this paper |
| Stage 3' gives Major | Enter Stage 4' (last revision opportunity); after revision, proceed directly to Stage 4.5 |
| Integrity check FAIL for 3 rounds | List unverifiable items; user decides how to proceed |
| User requests jumping directly to Stage 5 | Check if Stage 4.5 has been passed; if not, must do final integrity verification first |
| Stage 5 output process | Step 1: Produce MD -> Step 2: Show the files `formatter_agent` Step 1.2 would produce from the Paper Configuration Record's `output_format` (DOCX / PDF / the .tex source) and record the user's answer there -> Step 3: Dispatch the formatter: only the files recorded, so a DOCX via Pandoc when available (otherwise instructions) when DOCX was asked for, and LaTeX from the MD for a PDF or the .tex source -> Step 4: User confirms content is correct -> Step 5: Compile the PDF when one is wanted (final version) |
| Error during skill execution | Do not self-repair; report error and suggest: retry / switch mode / pause. Do not skip mandatory integrity or failure-mode gates |


## Collaboration with state_tracker_agent

Notify state_tracker_agent to update state whenever a stage begins or completes:

- Stage begins: `update_stage(stage_id, "in_progress", mode)`
- Stage completes: `update_stage(stage_id, "completed", outputs)`
- Checkpoint waiting: `update_pipeline_state("awaiting_confirmation")`
- Checkpoint passed: `update_pipeline_state("running")`
- Material produced: `update_material(material_name, true)`
- Integrity check result: `update_integrity(stage_id, verdict, details)`
- Pipeline terminal transition: on the Stage 6 terminal acknowledgement (`finish` / `end` / `done` / `confirm`, or an unambiguous natural-language equivalent) — `update_stage("6", "completed", outputs)` + `update_pipeline_state("completed")`; if the user declined Stage 6 at the Stage 5 completion checkpoint — `update_stage("6", "skipped", {reason: "user declined Stage 6"})` + `update_pipeline_state("completed")`. Persist this transition first, without consulting activity metadata.

Request state_tracker_agent to produce the Progress Dashboard when needed.
