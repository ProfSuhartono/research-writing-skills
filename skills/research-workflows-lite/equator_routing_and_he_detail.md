# EQUATOR detail — full routing sequence, ambiguous phrasings and higher-education context

Detail for `~/workspace/custom-skills/research-workflows-lite/ars/deep-research/references/equator_reporting_guidelines.md`. Open when the condensed routing in the main file does not settle the design, when a scholar's phrasing is ambiguous (including the Chinese-language examples), or when the higher-education frequency ranking and application examples are needed in full. Section numbers (§4, §7–§10) below are the original numbers, preserved in the detail files; the main file's routing is its §1 and its mapping table its §2.

---

## 10. Study Design → Reporting Guideline Routing
The mapping table (§2 of the main file) assumes the study design is already known. For clinician-authors that assumption is frequently where the error is: the design label in the manuscript is chosen after the analysis, from habit or from the journal's section headings, rather than from what was actually done. Selecting a checklist from a mislabelled design is worse than selecting none, because it produces a confident completeness verdict against the wrong standard.

Scope and version anchors: [RIGHT](https://www.equator-network.org/reporting-guidelines/right-statement/), [TREND](https://www.equator-network.org/reporting-guidelines/improving-the-reporting-quality-of-nonrandomized-evaluations-of-behavioral-and-public-health-interventions-the-trend-statement/), [STARD-AI](https://www.equator-network.org/reporting-guidelines/the-stard-ai-reporting-guideline-for-diagnostic-accuracy-studies-using-artificial-intelligence/), [QUADAS-3](https://doi.org/10.7326/ANNALS-25-02104) and [PROBAST+AI](https://www.bmj.com/content/388/bmj-2024-082505).

Work through the questions in order. Stop when the report's primary purpose and design establish a reporting guideline. Tools for risk-of-bias or quality appraisal are labelled separately and never repair or replace the reporting route.

**Q0 — Is the deliverable a synthesis or a clinical practice guideline?**
A systematic review or meta-analysis → the **PRISMA** family (PRISMA 2020, PRISMA-ScR for scoping reviews, PRISMA-NMA for network meta-analysis). A clinical practice guideline → **RIGHT** or the **AGREE Reporting Checklist**, selecting any applicable extension; **AGREE II** is an appraisal instrument, not the reporting guideline. Editorials, narrative reviews and educational materials have no single default EQUATOR guideline; search for a deliverable-specific guideline rather than forcing one of the study routes below. Otherwise continue.

**Q1 — Is one of these standalone research families the primary deliverable?**
Qualitative research → **COREQ** for interviews or focus groups, or **SRQR** where its broader qualitative scope fits. Quality-improvement research → **SQUIRE**. Economic evaluation → **CHEERS**. In vivo research involving live animals → **ARRIVE**. Other preclinical research without live animals does not automatically fall under ARRIVE; search EQUATOR and the target venue for an applicable guideline rather than forcing this route. Mixed-methods research → **GRAMMS**, plus the reporting guideline for each substantive component where applicable. If none applies, continue.

**Q2 — Is the unit of reporting one patient, or a handful, followed through diagnosis and management, with no comparison group and no statistical inference?**
One patient → **CARE** (§7, `equator_care_detail.md`). A small uncontrolled series → CARE adapted per patient, stated explicitly as a case series. Anything with a comparison group is not a case report → Q3.

**Q3 — Is the deliverable a multivariable prediction model study?**
Development, evaluation or updating of a diagnostic or prognostic model that outputs an individual score, probability, risk group or classification → **TRIPOD+AI** (§9, `equator_tripod_ai_detail.md`), whether the method is regression, a nomogram or machine learning. **PROBAST+AI** is the separate current appraisal tool. Otherwise continue to Q4.

**Q4 — Is the primary study question an estimate of an intervention's effects or harms?**
Yes → Q4a, regardless of whether allocation was controlled by investigators, clinicians, policy, availability or participant choice. No — the study is not evaluating an intervention effect → Q5.

**Q4a — Was assignment randomised?**
Randomised, with results reported → **CONSORT**, plus the extension matching the design. Randomised but the manuscript is a protocol with no results → **SPIRIT**. Not randomised (for example alternate allocation, admission order, ward or clinician preference, routine-care policy, availability or participant choice) → this is a **non-randomised intervention study (NRSI)**. An NRSI may use an observational design, but do not default to STROBE merely because allocation was not random: STROBE can describe an applicable underlying observational design but does not cover intervention-specific reporting. **TREND** is a reporting option only for nonrandomized evaluations of behavioral and public-health interventions. For other NRSI, select a design- and domain-specific reporting guideline from EQUATOR or the target venue; if none is established, leave the route unresolved and ask rather than treating STROBE as a complete intervention-reporting answer. **ROBINS-I** is an appraisal tool for NRSI and is not a reporting guideline.

**Q5 — Is the primary estimate the accuracy of an index test against a reference standard?**
Yes → **STARD 2015** (§8, `equator_stard_detail.md`); for an AI-based index test, use STARD 2015 together with the **STARD-AI** extension (or an integrated checklist containing both the baseline and the 18 new or modified AI items). **QUADAS-3** is the separate current appraisal tool when such studies are assessed or synthesised. No → Q6.

**Q6 — Is this a non-interventional cohort, case-control or cross-sectional study?**
This includes reports of exposure-outcome associations, incidence or natural history, and cross-sectional prevalence. Yes → **STROBE** (§4, `equator_strobe_coreq_squire_detail.md`), then Q6a. No → search EQUATOR for the actual study type; do not force a nearest-looking guideline.

**Q6a — What determined who entered the study?**
A defined population selected independently of outcome status, with outcome occurrence or risk ascertained over time → **cohort**, whether exposures are compared or incidence alone is described, and whether the data were collected prospectively or reconstructed retrospectively from existing records. Entry or sampling determined by outcome/case status, with prior exposure compared between cases and controls → **case-control**. Exposure and outcome assessed for a sampled population at a defined time or interval, without longitudinal ascertainment of new outcome occurrence → **cross-sectional**. The branch decides the wording of STROBE items 6, 12, 14 and 15 (official STROBE numbering), so it cannot be left open. If the description does not establish the sampling basis and time structure, ask.

**Extensions and secondary components:** routinely collected health data in a STROBE-routed study may add RECORD; a substantive qualitative or economic component may additionally require COREQ/SRQR or CHEERS. These additions do not turn a standalone qualitative, economic, quality-improvement or animal study into an overlay on an unrelated guideline.

### Output

The sequence returns a primary reporting guideline and separately labelled companion appraisal tools, if any. Record which question settled the routing and which sentence in the scholar's description was decisive, so the scholar can see the reasoning and correct it if the description was inaccurate.

### Ambiguity rule

**If the description does not settle the current question, ask the scholar. Never infer a study design from keywords.** A guideline chosen from vocabulary rather than from what was done yields a completeness verdict that is confidently wrong. Routing remains undetermined until the scholar supplies the design fact that distinguishes the branches.

### Phrasings that do not settle the question

The following are typical of clinical manuscript descriptions and are compatible with more than one design. Treat each as a prompt for a specific follow-up question, never as a routing decision.

- *"randomly divided into two groups"* (隨機分為兩組) — may describe genuine randomisation or alternation, admission-order or clinician-preference allocation. Ask how the allocation sequence was generated and whether it was concealed before accepting CONSORT.
- *"retrospective analysis of cases treated in our department"* (回顧性分析我科病例) — compatible with a retrospective cohort, an uncontrolled case series and a cross-sectional study. Ask whether there is a comparison group and whether participants were followed over time.
- *"observation of clinical efficacy"*, *"comparison of group A and group B"* (臨床療效觀察) — usually a non-randomised intervention study rather than a trial. Ask who decided which patients received which treatment.
- *"diagnostic value of X for Y"*, *"area under the ROC curve"* — does not distinguish a prediction-model study from an index-test accuracy study. Ask whether the deliverable is a multivariable model and whether an index test is compared with a reference standard; Q3 must be resolved before Q5.
- *"a prediction model was established"*, *"nomogram"* (預測模型、列線圖) — TRIPOD+AI, even when the analysis is ordinary logistic regression.
- *"analysis of risk factors"* (危險因素分析) — cohort or case-control; the sampling direction in Q6a decides, not the phrase.

---

## 11. Higher Education Research Context Recommendations
### Commonly Used Guidelines Ranking

| Rank | Guideline | Common HE Usage Scenario |
|------|------|----------------|
| 1 | **PRISMA** | Systematic review of education policy, teaching strategy meta-analysis |
| 2 | **COREQ** | Teacher/student experience interviews, focus groups |
| 3 | **STROBE** | Student surveys, institutional data analysis |
| 4 | **SQUIRE** | Teaching quality improvement, QA accreditation |
| 5 | **CONSORT** | Teaching intervention experiments (less common but high impact) |

### Research Design Quick Selection

Use the canonical sequence in §10 above (§1 of the main file). Higher-education topic labels do not change its decisions: an intervention is not CONSORT-routed until random assignment is established, and “retrospective comparison” does not establish cohort versus case-control sampling. The ranking above describes frequency of use in higher-education research; it is not a second routing system.


