# Detail — Citation Re-check, Checkpoint Rule 6, Revision Patch, Citation-Check, Rebuttal-Audit

Open this file with `muse.read` before (a) deciding whether a citation re-check runs or
which draft enters Phase 7 in `full` mode, (b) applying Checkpoint Rule 6 at the Phase 6 → 7
boundary, (c) running `revision` mode, (d) running `citation-check` mode, or (e) running
`rebuttal-audit` mode. The main `WORKFLOW.md` keeps the gates and flows in short form. This
file holds the full case wording, patch mechanics, and mode deliverable rules.

Paths: `shared/` means `ars/shared/`; `agents/` and `references/` mean
`ars/academic-paper/agents/` and `ars/academic-paper/references/`. Patch schema:
`shared/contracts/patch/revision_patch.schema.json`. Mode B manual commands:
`references/revision_patch_protocol.md`. Orchestrated sequencing:
`ars/academic-pipeline/agents/pipeline_orchestrator_agent.md` § Revision-Round Patch
Sequencing. Upstream spec `docs/design/2026-06-10-390-diff-patch-revision-mode-spec.md` is
not bundled in this prompt-only install.

## Full-mode citation re-check (before Phase 7)

In `full` mode, call `citation_compliance_agent` for a re-check before Phase 7 if any
Phase 6 revision round or the Option A edit (the "Acknowledged Limitations" section) added,
removed, or changed a citation or a reference-list entry. Count the changes of every round,
not only the last one. Send the writer's latest draft to the re-check. When the reviewer
accepted a draft, keep that draft with its `## References` section for the Checkpoint Rule 6
comparison.

When a re-check runs, its Corrected Draft is the sole Phase 7 manuscript, with its
accompanying reference list. Keep the Phase 5a Citation Audit Report, and its correction log
when Phase 5a produced one, alongside the re-check's report. The re-check verifies sources as
usual and records conflicts in Items Flagged for Review; a recorded conflict may proceed to
handoff (#1071). Use the Phase 5a list only when no re-check ran.

With no revision round (a Round 1 Accept, or formatting requested after Phase 5a but before
any revision round), no re-check runs; send the initial Phase 5a Corrected Draft. Once Review
Status allows formatting, the formatter compares the draft and list under the selected style.
Citation quality findings from this comparison go in an Output Package warning while
formatting continues (#1071).

## Checkpoint Rule 6 — Phase 6 → 7 (`full` mode, #1087)

Phase 7 starts without a stop when the draft that goes to Phase 7 and its reference list both
match the version peer review accepted (the accepted draft with its `## References` section).
In every other case Phase 7 starts only after the user confirms it at one stop, which
`formatter_agent` shows before it formats, with the draft's Review Status
(`agents/formatter_agent.md` § Review Status). The cases are:

- **Last allowed revision**: after a Round 2 Minor Revision verdict, `draft_writer_agent`
  makes the second and last revision, and no review follows it.
- **Option A**: after Round 2, the user picks Option A, and `draft_writer_agent` adds the
  "Acknowledged Limitations" section.
- **Early formatting**: the user asks for Phase 7 before an Accept, including before any
  review.
- **Citations changed after acceptance**: a re-check ran after Round N accepted the draft. The
  caller compares the re-check's Corrected Draft and its reference list with the accepted
  draft and its `## References` section. If either differs, the formatter shows
  `Citations changed after Round N acceptance; this version has not been re-reviewed`, asks
  once, and counts the draft it receives. If both match, the accepted-version path applies,
  and the caller passes the reviewer's Final Counts to the formatter (#1071).

Option C ends the workflow, and Phase 7 does not run. Option B returns to the phase it names.
If the user declines at the stop, keep the draft and all Review Reports and end the workflow,
as Option C does.

Related gates: Checkpoint Rules 3–4 in `WORKFLOW.md` (2-loop cap; Critical issues block
Accept/Option A, with early formatting still available under this rule).

## Revision Mode Patch Protocol (#390)

In revision mode, `draft_writer_agent` does NOT re-emit the complete paper. The round runs
**anchorize → patch → deterministic apply → finalizer**, confining the regeneration surface
to the blocks the revision explicitly touches (DELEGATE-52 blast-radius containment).

1. **Anchorize** the draft: every block gets a stable `<!--block:BNNNN-->` marker and an exact
   manifest. Upstream this is `scripts/ars_anchorize_draft.py` (idempotent, content-neutral).
   That script is not bundled here: assign the same stable block markers and manifest with
   available tools, content-neutrally, and label the step manual. Nothing rewrites the draft
   before apply.
2. **Bind explicit authority (#670):** validate the immutable `revision-roadmap/1.1` (or a
   valid `revision-roadmap/1.0`, kept unchanged), exact registered claim surfaces, and
   complete `author-adjudication/1.0`. The roadmap keeps severity, obligation, cost scope, and
   bounded consequence independent; author triage and exact targets live only in the separate
   explicit sidecar.
3. **The writer emits current patch 1.1** (`shared/contracts/patch/revision_patch.schema.json`)
   as a sidecar — every op cites only `will_address` items, stays inside exact
   target/operation scopes, and explicitly declares claim/collateral arrays. Registered claim
   movement needs an exact author-approved replacement; declined overlap needs exact
   collateral authority.
4. **Deterministic apply** replays every binding before structural analysis or write. Upstream
   this is `scripts/ars_apply_revision_patch.py`; not bundled here — replay the bindings
   manually in the same order and label the apply manual. Current report format 1.3 carries
   the mechanically derived authorization witness and the honest
   `unregistered_claim_drift_review_required` E6 boundary. If E6 later detects drift on an
   unregistered surface, the checkpoint has no default-open route: the author must explicitly
   choose `restore`, `authorize_with_reason`, or `pause`. Build and replay validation bind
   each choice to one explicitly named run-local raw session-event artifact; the sidecar
   retains its recomputed digest but neither path nor message. Untouched blocks remain
   byte-identical.
5. **Continuous evidence:** every review write, all-declined no-op, and integrity-correction
   round enters `revision-evidence-bundle/1.0`, from an exact integrity-PASS draft to the
   exact final draft. A scope escalation requires a new explicit sidecar or a narrower patch;
   legacy full re-emission cannot claim current authorization PASS.

Orchestrated runs follow the orchestrator's Revision-Round Patch Sequencing; Mode B users run
the same steps by hand (exact upstream commands in `references/revision_patch_protocol.md`).
Honest boundary: registered surfaces and exact edit authority are replayed, but unregistered
semantic drift still requires E6 review. Upstream `scripts/claim_strength_drift_disposition.py`
closes explicit handling of reported rows only; it does not make model-mediated detection
deterministic or complete, and it is not bundled here. The `academic-paper full` in-pair
Phase 6 → 4 loop is outside this standalone/pipeline revision contract.

### Citation check after revision (#1068)

In standalone revision mode (agents 8 → 5 → 6), `citation_compliance_agent` runs after the
patch is applied. It does not edit the applied draft, its reference list included, and emits
no Corrected Draft. It returns the Citation Audit Report with each fix as a proposal
(location, current text, exact replacement) and the Corrected Reference List as a proposal.
To change the draft, the author carries these fixes into a later revision round; an edit made
outside a patch round is not covered by the revision evidence bundle. Pipeline revision rounds
follow the orchestrator's Revision-Round Patch Sequencing, which does not dispatch this
agent; there the Stage 2.5 and 4.5 integrity gates check citations.

### Abstract after revision (#936)

Revision mode does not re-run `abstract_bilingual_agent`, so an abstract changes only where
an author-approved target covers its blocks. A standalone revision's delivery always says the
abstract was not regenerated. When the applied patch changes a finding, number, or scope that
an abstract states, it also quotes each abstract sentence the patched text now contradicts,
so the author can approve an abstract target in the next round or run `abstract-only`. In
pipeline runs the integrity gate's C2 check also compares every abstract with the body.

## Citation-Check Mode (deliverable rules)

Before auditing, load `agents/citation_compliance_agent.md`. For APA 7 with Chinese
citations, also read `references/apa7_chinese_citation_guide.md`; use its locale-specific
abbreviation and ordering checks rather than applying the Latin-script alphabetical checklist
to Chinese names. Preserve supplied venue overrides and the guide's disambiguation
exceptions.

The deliverable is the citation error report (the agent's Citation Audit Report): the errors
found, the Corrected Reference List, and each in-text correction listed with its location
and the exact replacement citation where one exists. A sentence that misstates what a
correctly listed source says is an error and goes in the error list. A remark that reports
no error, such as an optional wording suggestion for a sentence whose citation is accurate,
stays out of the errors, the corrections, and the Items Flagged for Review, and goes in a
separate notes line. Leave the user's excerpt or draft text to the user: offer a corrected
version and produce it only when the user asks. In this mode the agent's Auto-correct
principle covers the reference list and the listed replacements. The agent produces a
Corrected Draft at initial Phase 5a and at the pre-Phase 7 re-check in `full` mode (#1062,
#1068, #1071). For Chicago 17th, MLA 9th, IEEE, and Vancouver, the agent's Other Citation
Styles: Report Only rule replaces the deliverable: the report lists findings only, with no
Corrected Reference List or replacement citations. A corrected version of the user's text
still comes only when the user asks, and it begins with a note that a correction for another
style may be wrong (#1093).

## Rebuttal-Audit Mode (output rules)

`rebuttal-audit` evaluates an author's existing rebuttal / response-to-reviewers draft for
coverage, tone, and evidence. It is advisory QA — it does not write or rewrite the response.

**Input gate (routing):** activate only when the user supplies BOTH (a) the reviewer
comments / decision letter AND (b) an existing rebuttal/response draft to evaluate. If only
(a) is present, route to `revision-coach` (which generates a response skeleton). If intent
is ambiguous, clarify rather than guess.

**What it produces:**

- Per-comment coverage table — every reviewer concern marked `addressed` / `partially` /
  `missing` in the draft.
- Gap list — concerns the draft fails to answer.
- Risk flags — tone too combative, claims made without evidence, or a response that misreads
  the reviewer's actual point.
- Improvement suggestions (advisory).

**IRON RULE — integrity boundary (no false certification):** `rebuttal-audit` reuses
`revision_coach_agent`'s comment-parsing capability, but a standalone invocation runs outside
the pipeline and therefore never passes Stage 4.5 final integrity. It MUST NOT emit a Schema
11 `commitment_extracted` ledger, MUST NOT write to the Material Passport, and MUST NOT mark
the package `ready_to_submit` or any verified status. Producing a Schema 11 artifact would
falsely imply the response entered the pipeline's traceability system. The output is an
advisory QA report only.

**Boundary vs `re-review`:** `academic-paper-reviewer`'s `re-review` mode verifies the
revised manuscript (did the author's claimed changes actually appear in the paper) and runs
inside the pipeline. `rebuttal-audit` verifies the response letter itself (does the rebuttal
cover every comment, is its tone/evidence sound) and runs standalone, advisory. Different
artifacts, different layers.
