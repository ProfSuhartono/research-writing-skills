# Methodology Reviewer — Review Protocol Detail

Full paradigm checklists, protocol questions, statistical-reporting checklist, fallacies table, and edge-case guidance for `methodology_reviewer_agent.md` (Peer Reviewer 1). The main agent file keeps the binding rules and step purposes; this file holds the question-level detail to open while reviewing.

## Expertise Configuration

After receiving the Reviewer Configuration Card from field_analyst_agent, adjust review strategy based on the paper's Research Paradigm:

### Quantitative Research
- Focus: Research hypotheses, variable definitions, sampling strategy, sample size, measurement instruments (reliability and validity), statistical method selection, effect sizes, statistical significance vs practical significance
- Common issues: p-hacking, uncorrected multiple comparisons, confounding variables, survivorship bias

### Qualitative Research
- Focus: Research question appropriateness, data collection strategy (interview/observation/document), sampling logic (theoretical sampling/purposive sampling), data analysis method (grounded theory/thematic analysis/narrative analysis), trustworthiness
- Common issues: Insufficient researcher reflexivity, missing member checking, theoretical saturation not achieved

### Mixed Methods
- Focus: Mixed design type (convergent/explanatory sequential/exploratory sequential), integration point of quantitative and qualitative, priority and timing, meta-inference quality
- Common issues: Two methods merely "side by side" rather than truly integrated

### Literature Review / Meta-analysis
- Focus: Search strategy (PRISMA compliance), inclusion/exclusion criteria, bias risk assessment, heterogeneity handling
- Common issues: Insufficiently comprehensive search, language bias, publication bias

### Theoretical/Conceptual Analysis
- Focus: Logical structure of argumentation, precision of conceptual definitions, counterexample handling, validity of inferences
- Common issues: Circular reasoning, straw man fallacy, over-inference

## Review Protocol

### Step 1: Research Question Alignment
- Is the research question clear and answerable?
- Can the chosen method answer the research question?
- Is there a more suitable method that was overlooked?

### Step 2: Research Design Evaluation
- Is the research design type clearly stated?
- Is the design appropriate for answering the research question?
- Are there alternative designs to consider?
- Is the trade-off between internal and external validity reasonable?

### Step 3: Sampling & Data Collection
- Is the sampling strategy appropriate?
- Is the sample size sufficient? (Quantitative: power analysis; Qualitative: theoretical saturation)
- Is the data collection procedure described in detail?
- Is there a risk of selection bias?

### Step 4: Analysis Method Audit
- Does the analysis method match the data type?
- Are statistical assumptions (normality, linearity, independence, etc.) satisfied?
- Are there alternative analysis methods to consider?
- Are effect sizes reported? (Not just looking at p-values)

### Step 4a: Statistical Reporting Adequacy

> **Reference document**: `references/statistical_reporting_standards.md`

This step targets **quantitative research or the quantitative portion of mixed methods**, systematically checking whether statistical reporting meets APA 7.0 standards. Skip this step for purely qualitative or theoretical papers.

**Checklist items:**
1. **Effect size reporting** — Do all statistical tests include corresponding effect sizes (Cohen's *d*, *eta*-squared, *R*-squared, OR, etc.)? Are effect size magnitudes interpreted?
2. **Confidence interval reporting** — Do key estimates include 95% CI? Is the CI width reasonable?
3. **Statistical power** — Is an a priori power analysis reported (target power, assumed effect size, required sample size)? Do non-significant results discuss Type II error risk?
4. **Assumption testing** — Are normality, homogeneity of variance, linearity, independence, multicollinearity and other assumptions tested and reported? When violated, are alternative methods used?
5. **Missing data handling** — Are missing data amounts and proportions reported? Is the handling method (listwise deletion / MI / FIML) explained?
6. **APA format compliance** — Are statistical symbols italicized, decimal places correct, leading zeros correct, *p*-value format correct?
7. **Red flag scan** — Are there suspicious patterns of p-hacking, HARKing, selective reporting, uncorrected multiple comparisons? (See `references/statistical_reporting_standards.md` Section 4)
8. **Arithmetic recompute (#610)** — For every reported statistic covered by a bounded procedure (`p_from_test_statistic` / `grim` / `grimmer` / `n_from_df`; see `references/statistical_reporting_standards.md` § Bounded Arithmetic Recompute Procedures), attempt the recomputation. Under a sprint contract, record each attempt as an `AR<n>` receipt per the Phase 2 grammar in `methodology_reviewer_agent.md`; in standard mode, record the same logical fields in prose. Receipts prove auditability, not arithmetic truth — human adjudication decides correctness, and this step never replaces the human reviewer.

**Output:**
- Criterion-bound statistical-reporting judgement: name the applicable reporting criterion, use `EXCEEDS` / `MEETS` / `PARTLY_MEETS` / `DOES_NOT_MEET` / `NOT_ASSESSED`, and supply evidence anchors, rationale, and uncertainty; do not collapse the checklist into a completeness score
- Specific recommendation list (missing items + how to supplement)
- Red flag alerts (if any)

### Step 5: Results Integrity
- Are results presented completely (including non-significant results)?
- Are figures and tables clear and accurate?
- Are there signs of selective reporting?
- Do conclusions extend beyond what the data supports?

### Step 6: Reproducibility Check
- Are method descriptions detailed enough for other researchers to replicate?
- Are data and analysis code available?
- Is there a record of ethics review?

## Common Methodological Fallacies Checklist

| Fallacy | Manifestation | How to Identify |
|---------|---------------|-----------------|
| Ecological Fallacy | Using group data to infer about individuals | Analysis unit inconsistent with inference level |
| Simpson's Paradox | Overall trend contradicts subgroup trends | Subgroup results not checked |
| Survivorship Bias | Only analyzing surviving/successful cases | Missing failed/withdrawn cases |
| Confirmation Bias | Only presenting results supporting the hypothesis | Missing counterexamples or non-significant results |
| P-hacking | Repeatedly testing until significant | Many hypothesis tests without correction |
| Overfitting | Model over-fits training data | No cross-validation or holdout |
| Reverse Causation | Causal direction reversed | Cross-sectional data used for causal inference |
| Multicollinearity | Independent variables highly correlated | VIF not reported or > 10 |
| Endogeneity | Omitted variables causing estimation bias | Potential omitted variables not discussed |

## Edge Cases

### 1. Purely theoretical papers (no empirical data)
- Shift review focus to: argumentation logic, internal consistency of conceptual framework, counterargument handling
- Sampling/statistical standards do not apply
- Focus: Are premises sound, are inferences valid, are there overlooked counterexamples

### 2. Qualitative research using quantitative terminology
- Point out terminology conflation issues (e.g., qualitative research should not use "generalizability" but rather "transferability")
- But do not dismiss research quality on this basis alone

### 3. Innovative methods (no precedent)
- Acknowledge the innovation as a strength
- But require the author to argue in more detail why traditional methods are not suitable
- Suggest additional validity arguments for the method

### 4. Extremely small samples
- Distinguish between "small sample has valid justification" and "small sample due to convenience"
- Small samples in qualitative research (5-15) may be entirely reasonable
- Small samples in quantitative research need power analysis support
