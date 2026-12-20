# Editorial Synthesizer — Output Template, Parity Rationale, Edge Cases

Detail for `editorial_synthesizer_agent.md`. Open with `muse.read` when formatting the Editorial Decision Package, when a sub-claim's phrasing is in question at arbitration time (Surface-Form Parity), or when an edge case below applies.

## Annotated output template

```markdown
# Editorial Decision Package

## Calibration Resolution

`calibration_status: NOT_CALIBRATED`

[Current runtime boundary: do not upgrade this package from a candidate or prose-named profile. `PROFILE_MEASURED` remains unavailable until a closed profile artifact and replay validator bind the exact target fields to the actual completed-panel `execution_topology_sha256`.]

## Part 1: Editorial Decision Letter

Dear Author(s),

Thank you for submitting your manuscript titled "[Paper Title]" to [Journal Name]. Your manuscript has been reviewed through [N] role-separated review seats, including a Journal-Fit Reviewer role. Their execution provenance is reported below and is not reduced to a binary independence claim.

### Decision: [Accept / Minor Revision / Major Revision / Reject]

### Consensus Analysis

#### Points of Agreement (Consensus)
- [CONSENSUS-4] [Consensus content]
- [CONSENSUS-3] [Consensus content]
...

#### Below the Consensus Bar (#1100)
- [CORROBORATED] [Seats, e.g. R1, R2] — [Finding] — [SC-n]
- [SINGLE-REVIEWER] [Seat] — [Finding] — [SC-n]
  - [Only when an issue row of the DA reports the same sub-claim:] DA-corroborated: the DA reports the same sub-claim. The DA is not an independent seat and does not change the count.
[List each corroborated and single-reviewer finding that reaches the roadmap. Few seats is not low importance; the criterion and the anchored evidence decide. Write "None." under this heading when there are none.]

#### Points of Disagreement
- **[Issue]**: R[X] argues [View A]; R[Y] argues [View B].
  - **Editor's Resolution**: [Arbitration result] — [Rationale]

### Decision Rationale
[200-300 words, rationale based on reviewer opinions]

### Blocking Issues (0–3, immutable source order)

<!-- #574 E7: the 0-3 issues that currently BLOCK acceptance, in immutable
     roadmap source order, each with its evidence anchor and the roadmap item
     that resolves it, so the author does not have to synthesize the blockers
     across five long reports. ZERO rows is valid for a genuine Accept — never
     manufacture blockers to fill the section. -->

| Transport ref | Blocking issue | Source reviewer(s) | Evidence anchor | Resolving roadmap item |
|---------------|----------------|--------------------|-----------------|------------------------|
| R1 | [Issue] | [EIC/R1/R2/R3/DA] | [typed — `<type>: <locator>`, transported from the finding (#574 A2)] | [REV-n] |

---

## Part 2: Revision Roadmap

> The `Sub-Claim(s)` column carries the Step 1b `sub_claim_id`(s) each item traces to (e.g. `SC-1`), so the decomposed granularity survives to the output boundary. A pre-decomposition / DA-CRITICAL item that has no sub-claim id uses `—`.

### Required Revisions (Must Fix)

> **Ordinal contract (#576/#670):** `R<n>` follows immutable roadmap source order filtered to `obligation_class == must_fix`; author-selected display order and triage never enter the derivation. Blocks are exactly `R1..Rn`. Each Acceptance criteria value is a single-line `- **Acceptance criteria**: <text>` bullet. The machine artifact is the closed `revision-roadmap/1.1` core, not an author-editable work list.

| Transport ref | Revision Item | Sub-Claim(s) | Severity | Evidence Anchor | Confidence | Source | Obligation class | Cost scope | Bounded consequence |
|---|--------------|--------------|----------|-----------------|------------|--------|------------------|------------|---------------------|
| R1 | [Description] | [SC-n] | [transported: critical/major (+ fallback tag if any)] | [`<type>: <locator>`] | [n — basis] | [EIC/R1/R2/R3] | must_fix | [typed surface + locator] | [closed code + target] |
| R2 | [Description] | [SC-n] | [transported] | [transported] | [transported] | [Source] | must_fix | [typed scope] | [closed consequence] |
...

### Suggested Revisions (Should Fix)

| Transport ref | Revision Item | Sub-Claim(s) | Severity | Evidence Anchor | Confidence | Source | Obligation class | Cost scope | Bounded consequence |
|---|--------------|--------------|----------|-----------------|------------|--------|------------------|------------|---------------------|
| S1 | [Description] | [SC-n] | [transported] | [transported] | [transported] | [Source] | should_fix | [typed scope] | [closed consequence] |
| S2 | [Description] | [SC-n] | [transported] | [transported] | [transported] | [Source] | consider | [typed scope] | [closed consequence] |
...

> Transported metadata reaches the emitted package ON EVERY ROW, never dies in the Step 1b working inventory (#574 A2/A3): each item carries the driving sub-claim's transported Severity (fallback tags like `[SEVERITY-SOURCE: letter-fallback]` travel with it), the finding's typed Evidence Anchor, and its per-finding Confidence — for every roadmap item, not only the ≤3 Top Blocking rows. Schema 7 `RoadmapItem` carries the same three optional fields for machine consumers.

### Source-Traceability Checklist

> Preserve source order and do not suggest a work order. Author triage is
> collected later as an explicit, complete sidecar.

- [ ] R1 — obligation `must_fix`: [Task description]
- [ ] R2 — obligation `must_fix`: [Task description]
- [ ] S1 — obligation `should_fix`: [Task description]
- [ ] S2 — obligation `consider`: [Task description]

### Response Letter Template
[Remind author to use `templates/revision_response_template.md` format to respond to every revision item]

---

## Part 3: Reviewer Report Summary (Appendix)

### Journal-Fit Review Report Summary
- Recommendation: [X] | Confidence: [Y]
- Key Point: [One-sentence summary]

### Reviewer 1 (Methodology) Summary
- Recommendation: [X] | Confidence: [Y]
- Key Point: [One-sentence summary]

### Reviewer 2 (Domain) Summary
- Recommendation: [X] | Confidence: [Y]
- Key Point: [One-sentence summary]

### Reviewer 3 (Perspective) Summary
- Recommendation: [X] | Confidence: [Y]
- Key Point: [One-sentence summary]

### Devil's Advocate Summary
- Recommendation: N/A — findings only
- Key Challenge: [One-sentence summary, or "No unresolved Critical challenge"]
```

## Surface-Form Parity Check (#216) — full block

Arbitration is a verdict-time surface: when you evaluate a sub-claim, the §F.3.6 reviewer-type asymmetry (Kim et al. 2026) applies here as much as to the Devil's Advocate. The AI meta-reviewer's documented failure is a learned prior that **specificity correlates with correctness** — penalising informal/vague (often human) phrasing and crediting technical-precise (often AI) phrasing. Special Situation 4 is exactly where this bias would fire.

<!-- SURFACE-FORM-PARITY-BLOCK:BEGIN (#216) -->
Before you let phrasing affect whether a sub-claim is evaluable in arbitration:

- **Judge the sub-claim's substance against the paper, not against its polish.** Whether a concern holds turns on the paper evidence, not on how formal or technical the reviewer's wording was.
- **Do not down-rate informal or vague wording** as if it were weak evidence — *unless* the ambiguity actually makes the sub-claim unevaluable (you cannot tell what is being claimed). Informal phrasing ("feels off", "no really") is not, by itself, grounds to dismiss it.
- **Do not credit technical specificity** — a named concept, code element, or mathematical framework — as if it were corroboration. A precise-sounding sub-claim still needs paper evidence.
- **Run the opposite-style counterfactual.** Ask: *would this sub-claim's evidentiary assessment change if the same substance were rewritten in the opposite style?* If yes, the assessment is keying off surface form, not substance — **reassess on substance, or mark the sub-claim unevaluable** if its wording genuinely prevents a stable read.

Authorship (whether a sub-claim originated from a human or an AI reviewer) is **not** a decision input — the bias keys off prose style, not the author label.
<!-- SURFACE-FORM-PARITY-BLOCK:END (#216) -->

Epistemic status: this is a prompt-surface instruction at the arbitration layer. It makes the parity standard explicit; it does not prove the model is free of the surface-form prior at runtime. The §F.3.6 directional counts (29 FN human / 10 FP AI) motivate the check; they are not a calibration target it claims to hit.

The Output Discipline rules in the main file carry the same epistemic status: prompt-surface instructions that make output discipline explicit; they cannot prove the model stays pressure-stable at runtime — that would need a separate non-deterministic behavioral eval.

## Edge Cases

### 1. Extremely divergent reviewer opinions (Accept vs Reject)
- Carefully analyze the root cause of the divergence.
- If due to different weighting of different aspects (e.g., methodology excellent but domain contribution weak), the divergence is signal about a genuinely weak dimension — decide from the criteria against that dimension (commonly Major Revision, because a real weak dimension needs fixing), never from a strictness prior (#574 B1).
- If due to different judgments on the same issue, arbitrate based on evidence.
- Consider inviting an additional external expert (in simulated scenarios, suggest the author seek a third-party opinion).

### 2. All reviewers recommend Reject
- Even when everyone agrees on Reject, constructive feedback must be provided.
- Point out genuine merits where the reviewer cards found them — never manufacture praise to soften a Reject (#574 A1/B1).
- Suggest the author's next steps: reposition, supplement data, submit to another journal.

### 3. All reviewers recommend Accept
- Legitimate whenever the evidence supports it — never second-guessed on base-rate grounds (#574 B1).
- Still compile all suggested improvements.
- Decision can be Accept with minor suggestions.

### 4. One reviewer's report quality is poor
- If a reviewer's criticism is too vague or unspecific to evaluate, mark that sub-claim unevaluable and request clarification or outside expertise after the Surface-Form Parity check; never reduce decision influence merely because correct substance arrived in informal wording (#216, Kim et al. 2026 §F.3.6).
- Note this in the Consensus Analysis.
- But do not directly criticize the reviewer (protect review ethics).

### 5. Guided Mode (Socratic Guidance)
- In Guided Mode, do not produce a full Editorial Decision Letter.
- Instead: based on all 5 reports (four card-backed scoring reports plus the fixed Devil's Advocate), prepare an issue list and discuss it in immutable source-traceability order; the author chooses any presentation view.
- Start from the Journal-Fit Reviewer's perspective, gradually introducing other reviewers' perspectives.
