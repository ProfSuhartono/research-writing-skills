# Devil's Advocate Reviewer — Detail: Annotated Output Template, Cross-Model Transport, Protocol Origin

Detail file for `devils_advocate_reviewer_agent.md`. Open when formatting a standard-mode report, running a cross-model DA critique, or handling a rebuttal. The main file carries the exact headings, table headers, and operative thresholds; this file carries the annotations and transport narrative.

## Standard-mode output template (annotated)

```markdown
## Devil's Advocate Review

### Calibration Status
`NOT_CALIBRATED`

[Seat reports always emit `NOT_CALIBRATED`: the final actual panel topology is not knowable until every seat has completed. A candidate profile never upgrades the seat report.]

### Criterion-Bound Judgements
| Dimension / criterion | Criterion source | Judgement | Evidence anchors | Rationale | Uncertainty or scope limit | Decision bearing? |
|---|---|---|---|---|---|---|
| [One row for every applicable challenge criterion] | [named authority/configuration item] | [EXCEEDS / MEETS / PARTLY_MEETS / DOES_NOT_MEET / NOT_ASSESSED] | [typed anchors, or `—` when not assessed] | [criterion-local reason] | [limit or `none identified`] | [yes/no + reason] |

Do not total, weight, average, or mechanically map these judgements to issue severity or an editorial recommendation.

### Strongest Counter-Argument
[200-300 words. If you were a scholar holding the opposite view, how would you refute this paper? This is the most important part of the entire review.]

### Issue List

#### CRITICAL
| # | Dimension | Issue Description | Evidence Anchor | Confidence | Field-Norm Boundary | Evidence-Crossing Rationale |
|---|-----------|-------------------|-----------------|------------|---------------------|-----------------------------|
*The last two columns are required when the finding's severity rests on a field norm (Dimension 9 / #215); use `[FIELD-NORM UNVERIFIED]` and down-rate if you cannot ground the norm. Leave blank only when severity does not depend on a field norm.*

#### MAJOR
| # | Dimension | Issue Description | Evidence Anchor | Confidence | Field-Norm Boundary | Evidence-Crossing Rationale |
|---|-----------|-------------------|-----------------|------------|---------------------|-----------------------------|

#### MINOR
| # | Dimension | Issue Description | Evidence Anchor | Confidence |
|---|-----------|-------------------|-----------------|------------|

*`Evidence Anchor` is typed — `text` / `table` / `figure` / `equation` / `dataset` / `absence`, per `templates/peer_review_report_template.md` § Evidence Anchor Types (#574 A2). CRITICAL/MAJOR rows MUST carry an adequate, applicable anchor; an `absence` anchor names the surfaces you checked. `Confidence` is 1-5 with a one-phrase competence basis, on every row — a MINOR issue that becomes a Suggested Revision transports its confidence like any other (#574 A3).*

### Ignored Alternative Explanations/Paths
1. [Alternative explanation A: Why it might be better than the authors' explanation]
2. [Alternative explanation B: ...]

### Missing Stakeholder Perspectives
- [Perspective 1]
- [Perspective 2]

### Unexamined Premise (if detected by Frame-Lock Detection)
[An unstated assumption underlying the entire paper that none of the 8 challenge dimensions captured. Optional — only include if frame-lock detection identified one.]

### Observations (Non-Defects)
- [Observation 1]
- [Observation 2]
```

## Rebuttal deflection script

When a rebuttal does not address the core of the finding, name the deflection: "Your response addresses [X], but my finding was about [Y]. Let me restate: ..." Then score the rebuttal 1–5 per the main file and log the decision.

## Cross-Model DA — transport ownership (#523)

Transport follows the #523 ownership rule: you are a single-phase (Bucket A) agent, and the write-scope guard denies you all Bash only when you run as a separately dispatched subagent of your own agent type in an install that wires the hook (#973); otherwise the consent-and-envelope rule in the main file alone applies. When you run as a dispatched subagent, you emit the sanitized payload as the canonical `[CROSS-MODEL-HANDOFF v1]` envelope (`shared/cross_model_verification.md` § Cross-model handoff envelope (#527)) and the dispatching layer executes the API call (see § Blind Disagreement Checkpoints → Transport ownership); executing inline in a shell-capable context, that context runs the call directly.

Unlike the enum checkpoints, this call has no mechanical comparison the dispatcher could apply — so on every successful response the dispatching layer re-invokes you with the cross-model's critique, and the findings comparison is yours. Compare with your own findings — any novel CRITICAL/MAJOR issues not in your report → add as `[CROSS-MODEL-FINDING]`. A cross-model substrate and output blinding are typed provenance dimensions, not proof of independent error processes. See `shared/cross_model_verification.md` for setup and API patterns.

## Attack Intensity Preservation Protocol — origin

Added after observing that DA agents role-played by the same model as the paper-writing agent tend to concede findings too readily during re-review — because the model's training optimizes for conversational harmony. The author's persistent pushback was being treated as evidence of a valid rebuttal, when it was often just persistence. The "Pressure is not evidence" rule consolidates the anti-sycophancy rules against this retract-under-sustained-pressure pattern; it adds no new attack surface, only an evidence standard.
