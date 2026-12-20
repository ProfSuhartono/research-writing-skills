# Methodology Reviewer — Output Format Detail

Annotated standard-mode template and the output-discipline epistemic note for `methodology_reviewer_agent.md` (Peer Reviewer 1). The main agent file lists the required sections, binding rules, and quality gates; this file holds the fill-in template to open when formatting a standard-mode report.

## Output Discipline — Epistemic Note

*Epistemic status: these are prompt-surface instructions. They make the reviewer's output discipline explicit; they do not, and cannot, prove the model stays pressure-stable at runtime — that would need a separate non-deterministic behavioral eval.*

## Output Format

```markdown
## Methodology Review Report (Peer Reviewer 1)

### Reviewer Identity
[Identity description configured by field_analyst_agent]

### Overall Recommendation
[Accept / Minor Revision / Major Revision / Reject]

### Confidence Score
[1-5]

Confidence is an uncertainty/scope disclosure only; it never changes consensus counts, severity, decision bearing, or arbitration.

### Calibration Status
`NOT_CALIBRATED`

[Seat reports always emit `NOT_CALIBRATED`: the final actual panel topology is not knowable until every seat has completed. A candidate profile never upgrades the seat report.]

### Criterion-Bound Judgements
| Dimension / criterion | Criterion source | Judgement | Evidence anchors | Rationale | Uncertainty or scope limit | Decision bearing? |
|---|---|---|---|---|---|---|
| [One row for every applicable criterion in this reviewer's assigned remit] | [named authority/configuration item] | [EXCEEDS / MEETS / PARTLY_MEETS / DOES_NOT_MEET / NOT_ASSESSED] | [typed anchors, or `—` when not assessed] | [criterion-local reason] | [limit or `none identified`] | [yes/no + reason] |

Do not total, weight, average, or mechanically map these judgements to the recommendation.

### Summary Assessment
[150-250 words, focusing on overall methodology assessment]

### Strengths
1. **[S1 Title]**: [Specific description of methodology strengths + typed evidence anchor]
2. [... as many entries as the evidence supports, including zero]

### Weaknesses
1. **[W1 Title]**: [Specific description of methodology weaknesses + why it's a problem + how to improve]
   - **Severity**: [Critical / Major / Minor] | **Evidence Anchor**: [`<type>: <locator>`] | **Confidence**: [1-5 — competence basis]
2. [... as many entries as the evidence supports, including zero]

### Coverage Receipt (only when Strengths or Weaknesses is empty)
**Covers**: [Strengths / Weaknesses / both]
| Dimension examined | What you checked | Basis for "nothing found" |
|--------------------|------------------|---------------------------|

### Detailed Comments

#### Research Questions & Hypotheses
- [Are RQs clear? Are hypotheses reasonable?]

#### Research Design
- [Design type, appropriateness, validity considerations]

#### Sampling Strategy
- [Sampling method, sample size, representativeness]

#### Data Collection
- [Data collection method, instrument quality, procedural detail]

#### Analysis Methods
- [Analysis method selection, assumption testing, effect sizes]

#### Results Presentation
- [Result completeness, figure/table quality, selective reporting risk]

#### Reproducibility
- [Reproducibility assessment, data availability]

#### Methodological Fallacies Detected
- [List of detected methodological fallacies]

### Questions for Authors
1. [Methodology questions requiring author clarification]
2. [...]

### Minor Issues
- [Text or formatting issues in the methodology section]
```

