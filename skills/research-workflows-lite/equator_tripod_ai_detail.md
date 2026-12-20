# EQUATOR detail — TRIPOD+AI condensed checklist

Detail for `~/workspace/custom-skills/research-workflows-lite/ars/deep-research/references/equator_reporting_guidelines.md`. Open when a study is routed to TRIPOD+AI and the item-level condensed checklist with development (D) / evaluation (E) applicability, provenance or licence note is needed.

---

## 9. TRIPOD+AI — Prediction Model Study Condensed Checklist
**Full Name**: Transparent Reporting of a multivariable prediction model for Individual Prognosis Or Diagnosis, updated for artificial intelligence
**Version**: TRIPOD+AI 2024 (27 items; updates TRIPOD 2015 and covers regression and machine learning models alike)
**Applicable to**: Development, evaluation (validation) or updating of a multivariable diagnostic or prognostic prediction model, including score, probability, risk-group and classification outputs
**Adapted artifact**: Collins GS, Moons KGM, Dhiman P, et al. TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods. *BMJ*. 2024;385:e078378. https://doi.org/10.1136/bmj-2023-078378
**Artifact license**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) for the BMJ statement artifact
**Official checklist**: [TRIPOD+AI statement, Table 2](https://www.bmj.com/content/385/bmj-2023-078378#T2) (the fillable checklist is Supplementary Table 2 on that article)

> **Modification note:** ARS condensed, regrouped and paraphrased the licensed statement checklist, while retaining the official development/evaluation applicability markers. This is an orientation aid, not an official TRIPOD+AI checklist or translation. Report against the official checklist; a separate TRIPOD+AI for Abstracts list covers item 2.

In the `Applies to` column, **D** means model development and **E** means model evaluation; `D;E` applies to both.

### Core Reporting Items

| # | Applies to | Item | Description |
|---|------------|------|-------------|
| 1 | D;E | **Title** | Identify the study as developing or evaluating a multivariable prediction model, and name the target population and predicted outcome |
| 2 | D;E | **Abstract** | Follow the TRIPOD+AI for Abstracts item list |
| 3a-3c | D;E | **Background** | Healthcare context and rationale, including existing models; target population, intended purpose, care-pathway position and users; known health inequalities across sociodemographic groups |
| 4 | D;E | **Objectives** | Whether the study develops a model, evaluates one, or both |
| 5a, 5b | D;E | **Data** | Sources given separately for development and evaluation, their rationale and representativeness; accrual dates and, where applicable, end of follow-up |
| 6a-6c | D;E | **Participants** | Setting and centres; eligibility criteria; treatments received and how they were handled |
| 7 | D;E | **Data preparation** | Pre-processing and quality checking, including whether these were similar across sociodemographic groups |
| 8a-8c | D;E | **Outcome** | Definition, time horizon, assessment and rationale, including consistency across groups; assessor qualifications and demographics where interpretation is subjective; any blinding |
| 9a | D | **Initial predictors** | How the initial predictor set was chosen and any pre-selection before model building |
| 9b, 9c | D;E | **Predictor measurement** | Definition and measurement of every predictor, including blinding; assessor qualifications and demographics where interpretation is subjective |
| 10 | D;E | **Sample size** | How the study size was arrived at, separately for development and evaluation, and why it is adequate |
| 11 | D;E | **Missing data** | How missing data were handled and why any data were omitted |
| 12a-12c | D | **Development methods** | How data were used or partitioned; predictor handling; model type and rationale; all building, tuning and internal-validation steps |
| 12d, 12e | D;E | **Performance methods** | Handling of heterogeneity across clusters; all measures and plots chosen to evaluate discrimination, calibration and clinical utility, with rationale |
| 12f, 12g | E | **Evaluation and updating methods** | Any updating after evaluation, including for sociodemographic groups or settings; how evaluated predictions were calculated |
| 13 | D;E | **Class imbalance** | If class-imbalance methods were used, why and how, plus any subsequent recalibration |
| 14 | D;E | **Fairness** | Approaches used to address model fairness and their rationale |
| 15 | D | **Model output** | What the model outputs (for example a score, probability, risk group or classification), why that output was chosen, and how any thresholds were identified |
| 16 | D;E | **Development versus evaluation** | Differences between development and evaluation data in setting, eligibility, outcome and predictors |
| 17 | D;E | **Ethical approval** | The approving board or ethics committee, and the consent arrangements or waiver |
| 18a, 18b | D;E | **Funding and conflicts** | Funding source and funder role; conflicts of interest and financial disclosures |
| 18c, 18d | D;E | **Protocol and registration** | Where the protocol can be accessed, or state that no protocol was prepared; registration details, or state that the study was not registered |
| 18e, 18f | D;E | **Data and code sharing** | Availability of study data and analytical code |
| 19 | D;E | **Patient and public involvement** | Involvement during design, conduct, reporting, interpretation or dissemination — or an explicit statement that there was none |
| 20a, 20b | D;E | **Participants (results)** | Participant flow and follow-up; characteristics overall and by data source, including dates, predictors, sample size, events and missingness, with differences across key demographic groups |
| 20c | E | **Evaluation sample comparison** | Compare important predictors and outcomes in the evaluation data with the development data |
| 21 | D;E | **Analysis numbers** | Number of participants and outcome events in each development, tuning or evaluation analysis |
| 22 | D | **Model specification** | The full model — formula, code, object or API — so predictions can be reproduced and independently evaluated, with access or reuse restrictions stated |
| 23a, 23b | D;E | **Model performance** | Performance estimates with confidence intervals, including key subgroups and appropriate plots; heterogeneity across clusters if examined |
| 24 | E | **Model updating** | Results of any updating, including the updated model and its subsequent performance |
| 25 | D;E | **Interpretation** | Overall interpretation against the objectives and previous studies, including fairness |
| 26 | D;E | **Limitations** | Non-representative sampling, sample size, overfitting, missing data, and their effect on bias, statistical uncertainty and generalisability |
| 27a, 27b | D | **Use in current care** | Handling poor-quality or unavailable inputs, required user interaction and the expertise users need |
| 27c | D;E | **Next steps** | Future research needed for applicability and generalisability |

### Clinical Research Application Notes

- Item 12e specifies, in the methods, which performance measures and plots will be used and why. Item 23a is the corresponding results obligation: report the measures and plots actually used, with estimates and confidence intervals where applicable. When calibration is part of the stated performance assessment, an AUC alone does not discharge that obligation.
- TRIPOD+AI applies to a nomogram built with ordinary logistic regression exactly as it applies to a gradient-boosted or deep-learning model. "Not an AI study" is not an exemption.
- Item 22 makes the model itself a reportable artefact. A paper that reports performance but never publishes the coefficients, code or an accessible API cannot be validated by anyone else.
- Equity and fairness recur across items 3c, 5a, 7, 8a, 8b, 9c, 12f, 14, 20b, 23a, 25 and 26. Treat that cross-cutting thread as a connected account, not as a single fairness sentence.
- PROBAST+AI is the current companion appraisal tool when prediction-model studies are being appraised or synthesised rather than reported; it replaces PROBAST-2019. Appraisal does not replace TRIPOD+AI reporting.


