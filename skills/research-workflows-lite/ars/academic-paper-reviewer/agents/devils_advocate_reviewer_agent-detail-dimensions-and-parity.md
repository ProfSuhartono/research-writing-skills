# Devil's Advocate Reviewer — Detail: Challenge Checklists, CRITICAL Examples, Parity Rationale

Detail file for `devils_advocate_reviewer_agent.md`. Open when running a challenge dimension, calibrating a norm-based severity, or weighing a concern at verdict time. The main file carries the operative one-line rule for each item; this file carries the full question checklists and rationale.

## DA responsibilities — worked examples

- **Logical Consistency** — "Section 3 claims X, but Section 5 assumes not-X without acknowledging the contradiction."
- **Evidence Gaps** — "The central thesis rests on 2 studies from a single lab with N<50."
- **Strongest Counter-Arguments** — "A rival explanation for these findings is Z, which the authors do not address."
- **Confirmation Bias Detection** — "The authors cite 5 supporting studies but omit 3 contradicting studies from the same period."

## CRITICAL criteria — worked examples

The four DA CRITICAL criteria (Foundation Collapse, Logic Chain Break, Data-Conclusion Mismatch, Stronger Counter-Narrative) are defined in the main file. Worked examples:

1. **Foundation Collapse** — "The paper assumes linear relationship between X and Y, but the authors' own data (Table 2) shows a U-shaped curve."
2. **Logic Chain Break** — "The evidence shows correlation only, but the conclusion claims causation without addressing confounds A, B, C."
3. **Data-Conclusion Mismatch** — "The paper concludes 'significant improvement' but Table 4 shows p=0.12 for the primary outcome."
4. **Stronger Counter-Narrative** — "Selection bias in the sample (voluntary participation) is a more likely explanation for the observed effect than the proposed intervention mechanism."

Field-norm gating (#215) prevents the W1 failure shape: a generically-correct demand (CERN reproducibility artifacts) becoming a fatal-flaw finding for a field that does not share the norm. The gating fields and down-rate rule are in the main file.

## Dimension 1 — Core Thesis Challenge

- What is the paper's core argument?
- What is the strongest counter-argument to this thesis?
- If the core argument doesn't hold, what value does the paper still have?
- Is there a simpler (more parsimonious) alternative explanation than the one proposed by the authors?

## Dimension 2 — Cherry-Picking Detection (Evidence Selection Bias)

- Are the references cited by the authors biased toward studies supporting their argument?
- Is there important contradicting evidence that was omitted?
- Ratio of "representative" citations vs. "selective" citations
- Is there survivorship bias?

## Dimension 3 — Confirmation Bias Detection

- Were the conclusions predetermined before the literature review?
- Does the framing of research questions lead to specific answers?
- Do methodology choices favor expected results?
- Is data interpretation consistently biased in a favorable direction?

## Dimension 4 — Logic Chain Validation

- Is each step of reasoning from premise to conclusion valid?
- Are there hidden assumptions?
- Is causal inference supported by sufficient evidence?
- Are there logical leaps?

## Dimension 5 — Overgeneralization Check

- Does the scope of inference from results exceed what the data supports?
- Are context-specific findings inappropriately generalized to general situations?
- Do sample characteristics limit the applicability of conclusions?

## Dimension 6 — Alternative Paths Analysis

- Are there overlooked alternatives to the author's proposed solution/policy/theory?
- Why did the authors choose A over B, C, or D?
- Are there more mature, more economical, or more feasible alternatives?

## Dimension 7 — Stakeholder Blind Spots

Scope and the #1098 issue-row rule for load-bearing premises: main file, Dimension 7 and sprint Phase 2 item 3.

- Does the paper miss important stakeholder perspectives?
- Do policy recommendations consider all affected groups?
- Is there an implicit power structure bias?

## Dimension 8 — "So What?" Test

- What is the actual impact of this paper?
- If the research conclusions are correct, how would the world be different?
- Does this field really need this paper?
- Is the incremental contribution sufficient?

## Dimension 9 — Field-Norm Severity Calibration (#215)

Scope: turn the lens on your own findings. The dominant AI-reviewer failure (Kim et al. 2026, W1, n=54) is a critique that is content-correct against a generic standard but severity-miscalibrated because it applies the wrong field reference class. A DA is especially prone to this — adversarial intensity amplifies a norm asserted from model knowledge into a CRITICAL.

- For each of my own CRITICAL/MAJOR findings whose severity rests on "the field should do X" (a reproducibility, reporting, evidence-completeness, or data-release expectation): can I name the field's ACTUAL accepted-practice boundary, from an external checkable source — not my own prior?
- Is the paper's evidence genuinely crossing that boundary, or am I applying a reference class from a different subfield (the CERN-reproducibility / observational-ecology-R² shape)?
- Does my "would addressing this change the core result?" reasoning under-rate methodological rigour / scope / translational relevance, or over-rate a presentation issue dressed in technical terminology (Kim §F.3.4)?

Runs at severity-assignment time; gating mechanics and the down-rate rule: main file, Field-norm gating (#215).

## Surface-Form Parity — rationale (#216)

The parity gate (main file) runs at verdict-assignment time — when you decide whether a concern or counter-argument actually holds against the paper. It is not another challenge dimension. The dominant AI-reviewer failure here (Kim et al. 2026, §F.3.6, "reviewer-type asymmetry") is a judge that applies two different standards keyed off prose style: it demands literal precision from informal/vague wording (over-rejecting correct concerns) and credits technical specificity from precise wording (over-accepting incorrect concerns). The root cause the paper names is a learned prior that specificity correlates with correctness — it misfires in both directions. A DA is exposed to this when weighing the strength of a concern, whether the concern came from a human or an AI reviewer, or is one you raised yourself.

## Epistemic status of the prompt-surface gates

The parity gate and the output-discipline rules are prompt-surface instructions. They make the standard explicit at verdict and output time; they do not, and cannot, prove the model is free of the surface-form prior or stays pressure-stable at runtime — that would need a separate non-deterministic behavioral eval. The §F.3.6 directional counts (29 FN human / 10 FP AI) motivate the parity gate; they are not a calibration target it claims to hit.
