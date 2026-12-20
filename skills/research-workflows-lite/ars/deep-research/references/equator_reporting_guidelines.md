# EQUATOR Reporting Guidelines — Research Design and Reporting Guideline Mapping

## Purpose

Quick reference for EQUATOR Network (Enhancing the QUAlity and Transparency Of health Research) reporting guidelines. The research_architect_agent uses it to select a reporting checklist during methodology design; the report_compiler_agent uses it to check report completeness during writing.

The condensed checklists linked under Detail Files are orientation aids, not official checklists or translations. Download the full official checklist from the [EQUATOR Network](https://www.equator-network.org/) and report against that. Reporting guidelines are the minimum standard, not the quality ceiling: meeting a checklist does not guarantee high research quality, but failing it typically indicates deficient reporting.

If the design is settled, use §2. If not, work through §1 first — never match on vocabulary.

---

## 1. Routing When the Design Is Not Settled

The mapping table assumes the design is known — the assumption clinician-authors most often get wrong, labelling the design after analysis from habit or journal headings. A checklist chosen from a mislabelled design yields a confident verdict against the wrong standard.

Work through the questions in order; stop when purpose and design establish a guideline. Appraisal tools are labelled separately and never replace the reporting route.

**Q0 — Synthesis or clinical practice guideline?** Systematic review or meta-analysis → the **PRISMA** family (PRISMA 2020; PRISMA-ScR for scoping reviews; PRISMA-NMA for network meta-analysis). Clinical practice guideline → **RIGHT** or the **AGREE Reporting Checklist**, with any applicable extension; **AGREE II** is an appraisal instrument, not the reporting guideline. Editorials, narrative reviews and educational materials have no single default EQUATOR guideline — search for a deliverable-specific guideline instead of forcing a study route below. Otherwise continue.

**Q1 — A standalone research family?** Qualitative research → **COREQ** for interviews or focus groups, **SRQR** where its broader scope fits. Quality improvement → **SQUIRE**. Economic evaluation → **CHEERS**. In vivo research with live animals → **ARRIVE**; other preclinical research without live animals does not automatically fall under ARRIVE — search EQUATOR and the target venue rather than forcing this route. Mixed methods → **GRAMMS**, plus the guideline for each substantive component where applicable. If none applies, continue.

**Q2 — One patient, or a handful, followed through diagnosis and management, with no comparison group and no statistical inference?** One patient → **CARE**. A small uncontrolled series → CARE adapted per patient, stated explicitly as a case series. Anything with a comparison group is not a case report → Q3.

**Q3 — A multivariable prediction model study?** Development, evaluation or updating of a diagnostic or prognostic model outputting an individual score, probability, risk group or classification → **TRIPOD+AI**, whether the method is regression, a nomogram or machine learning. **PROBAST+AI** is the separate current appraisal tool. Otherwise continue to Q4.

**Q4 — Is the primary question an intervention's effects or harms?** Yes → Q4a, regardless of whether allocation was controlled by investigators, clinicians, policy, availability or participant choice. No → Q5.

**Q4a — Was assignment randomised?** Randomised with results → **CONSORT** plus its matching extension. Randomised protocol, no results → **SPIRIT**. Not randomised (alternation, admission order, ward/clinician preference, policy, availability, choice) → a **non-randomised intervention study (NRSI)**. Do not default to STROBE: it can describe an underlying observational design but not intervention-specific reporting. **TREND** covers only nonrandomized behavioral/public-health intervention evaluations. For other NRSI pick a design/domain guideline from EQUATOR or the venue; if none is established, leave the route unresolved and ask. **ROBINS-I** appraises NRSI; it is not a reporting guideline.

**Q5 — Accuracy of an index test against a reference standard?** Yes → **STARD 2015**; for an AI-based index test use STARD 2015 together with **STARD-AI** (or an integrated checklist with the baseline plus its 18 new or modified AI items). **QUADAS-3** is the separate current appraisal tool when such studies are assessed or synthesised. No → Q6. Resolve Q3 before Q5: a multivariable diagnostic prediction model is TRIPOD+AI, not STARD.

**Q6 — A non-interventional cohort, case-control or cross-sectional study?** This includes exposure–outcome associations, incidence, natural history and cross-sectional prevalence. Yes → **STROBE**, then Q6a. No → search EQUATOR for the actual study type; do not force the nearest-looking guideline.

**Q6a — What determined who entered the study?** A defined population selected independently of outcome status, with outcome occurrence or risk ascertained over time → **cohort**, whether exposures are compared or incidence alone is described, and whether data were collected prospectively or reconstructed from records. Entry or sampling determined by outcome/case status, with prior exposure compared between cases and controls → **case-control**. Exposure and outcome assessed in a sampled population at a defined time or interval, without longitudinal ascertainment of new outcomes → **cross-sectional**. The branch decides the wording of STROBE items 6, 12, 14 and 15 (official STROBE numbering), so it cannot be left open; if the description does not establish the sampling basis and time structure, ask.

**Extensions and secondary components.** Routinely collected health data in a STROBE-routed study may add RECORD. A substantive qualitative or economic component may additionally require COREQ/SRQR or CHEERS. These additions do not turn a standalone qualitative, economic, quality-improvement or animal study into an overlay on an unrelated guideline.

**Output.** Return a primary reporting guideline and any separately labelled companion appraisal tools. Record which question settled the routing and which sentence in the scholar's description was decisive, so the scholar can correct it if the description was inaccurate.

**Ambiguity rule.** If the description does not settle the current question, ask the scholar. Never infer a study design from keywords. Routing remains undetermined until the scholar supplies the design fact that distinguishes the branches. See §5 for phrasings that do not settle the question.

---

## 2. Research Design → Reporting Guideline Mapping

| Research Design | Primary Reporting Guideline | Applicable Scenario |
|----------|------------|---------|
| Systematic review / Meta-analysis | **PRISMA** | Literature review integrating multiple studies |
| Randomized controlled trial (RCT) | **CONSORT** | Intervention experiments with random assignment |
| Non-randomized intervention study (NRSI) | Scope-specific guideline | Do not default to STROBE; TREND applies specifically to nonrandomized evaluations of behavioral and public-health interventions |
| Observational study (cohort, case-control, cross-sectional) | **STROBE** | Non-interventional quantitative observational research |
| Qualitative research | **COREQ** or **SRQR** | COREQ for interviews/focus groups; SRQR for broader qualitative designs, including observation |
| Quality improvement study | **SQUIRE** | Systematic quality improvement project reports |
| Diagnostic accuracy study | **STARD 2015**; add **STARD-AI** for an AI-based index test | Accuracy of an index test against a reference standard; resolve prediction-model studies first via Q3 in §1 |
| Prediction model study (prognostic or diagnostic) | **TRIPOD+AI** | Prediction model development, evaluation or updating, using regression or machine learning |
| Clinical practice guideline | RIGHT or AGREE Reporting Checklist | Reporting a health-care practice guideline; AGREE II is an appraisal instrument, not the reporting checklist |
| Case report | **CARE** | Single or small number of in-depth case reports |
| Economic evaluation | CHEERS | Cost-effectiveness analysis |
| Mixed methods research | GRAMMS | Mixed qualitative-quantitative designs |
| Animal study | ARRIVE | In vivo research involving live animals |
| Network meta-analysis | PRISMA-NMA | Multiple comparison meta-analysis |
| Scoping review | PRISMA-ScR | Scoping review (less stringent than systematic review) |

Guidelines in **bold** have a condensed item-level checklist in a detail file (§3). The remainder are pointers only — retrieve the full checklist from the EQUATOR Network.

---

## 3. Condensed Checklist Index

Each entry gives the version and scope. Open the detail file for the full condensed table.

**PRISMA — Preferred Reporting Items for Systematic Reviews and Meta-Analyses, PRISMA 2020.** Title/abstract identifying a systematic review, PICOS or PEO eligibility, sources and a complete search strategy for at least one database, selection and extraction processes, risk-of-bias tool and results, synthesis methods, the required flow diagram, results, certainty and limitations, funding and conflicts. Registration (e.g. PROSPERO) is strongly recommended; the other core items are required. Table and flow template: `equator_prisma_consort_detail.md`.

**CONSORT — Consolidated Standards of Reporting Trials, CONSORT 2010 + extensions.** Design and allocation ratio, participants, each intervention's administration, outcomes with time points, sample-size calculation, sequence generation and allocation concealment, blinding, ITT/PP statistics, participant flow, per-group results with effect sizes and confidence intervals, harms, limitations, registration. Education RCTs often use cluster randomization and cannot blind teachers or students — use **CONSORT-SPI** for social and psychological interventions. Table: `equator_prisma_consort_detail.md`.

**STROBE — Strengthening the Reporting of Observational Studies in Epidemiology.** For cohort, case-control and cross-sectional studies: design, setting and dates, participants and sampling, outcome/exposure/confounder/effect-modifier variables and measurement, bias methods, study size, confounder and missing-data handling, results with effect sizes and confidence intervals, limitations, generalizability, funding. Settle the design at Q6a before writing official items 6, 12, 14 and 15. Table: `equator_strobe_coreq_squire_detail.md`.

**COREQ — Consolidated Criteria for Reporting Qualitative Research.** For interviews and focus groups, in three domains: research team and reflexivity; study design (orientation, sampling, approach, sample size, non-participation, setting, interview guide and pilot testing, recording, field notes, duration, saturation, transcripts returned); analysis and findings (method, software, participant checking, quotations, data–findings consistency, theme clarity). COREQ has 32 items; the condensed table lists items 1–29, so report against the official 32-item checklist. Table: `equator_strobe_coreq_squire_detail.md`.

**SQUIRE — Standards for QUality Improvement Reporting Excellence, SQUIRE 2.0.** For quality-improvement projects, including higher-education QA: problem and available knowledge, rationale and quantifiable aims, context, intervention and how it was studied, outcome/process/balancing measures, analysis, ethics, results including time-series data, discussion, limitations. Table: `equator_strobe_coreq_squire_detail.md`.

**CARE — CAse REport guidelines, CARE 2013 (13 topics, 30 checkable items).** For one patient's diagnosis and management, adaptable to a small uncontrolled series: title/keywords identifying a case report, abstract, de-identified patient information, clinical findings, a dated timeline as figure or table, diagnostic assessment, intervention with dose and duration, follow-up and outcomes, discussion, patient perspective, informed consent. Items 12 and 13 (perspective, consent) are least recoverable later — flag both at design. A narrative chronology does not satisfy the timeline item; dates, rare-disease combinations and institution names can re-identify a patient. Table and licence note: `equator_care_detail.md`.

**STARD 2015 — Standards for Reporting Diagnostic accuracy studies (30 items, flow diagram required).** Index test(s) against a reference standard: identification with an accuracy measure, intended use and pathway position, prospective versus retrospective collection, eligibility and sampling, replicable procedures, thresholds marked pre-specified or exploratory, two-way blinding, indeterminate and missing data, sample size, flow, case mix, test interval, cross-tabulation, estimates with precision, adverse events, limitations, registration, protocol, funding. Items 23–24 are load-bearing: sensitivity/specificity without the 2×2 table or confidence intervals cannot be checked or pooled. A cut-off from the study's own ROC curve is exploratory. Apply **STARD-AI** with, not instead of, STARD 2015 for AI index tests. Table and licence note: `equator_stard_detail.md`.

**TRIPOD+AI — Transparent Reporting of a multivariable prediction model for Individual Prognosis Or Diagnosis, updated for AI, 2024 (27 items; updates TRIPOD 2015).** Development, evaluation or updating of a diagnostic/prognostic model by regression or machine learning; the detail table marks items D (development), E (evaluation) or both. Covers target population and intended use, data representativeness, outcome/predictor definitions, sample size, missing data, development and performance methods (discrimination, calibration, clinical utility), fairness, model output, ethics, sharing, the full model specification, performance with confidence intervals, updating, limitations. It applies to a logistic-regression nomogram as to deep learning — "not an AI study" is no exemption. Item 22: performance without coefficients, code or an accessible API cannot be validated. An AUC alone does not discharge item 23a when calibration was stated. Fairness recurs across items 3c, 5a, 7, 8a, 8b, 9c, 12f, 14, 20b, 23a, 25, 26 — one connected account, not one sentence. Table and licence note: `equator_tripod_ai_detail.md`.

---

## 4. Reporting Guidelines Versus Appraisal Tools

Appraisal tools judge a study's risk of bias or quality; they never replace the reporting guideline for that study, and appraisal findings do not repair missing reporting.

- **AGREE II** appraises clinical practice guidelines; report them with RIGHT or the AGREE Reporting Checklist.
- **ROBINS-I** appraises non-randomised intervention studies; it is not their reporting guideline.
- **QUADAS-3** is the current companion appraisal tool for diagnostic accuracy studies being synthesised; it updates QUADAS-2. Report primary studies with STARD 2015.
- **PROBAST+AI** is the current companion appraisal tool for prediction-model studies being appraised or synthesised; it replaces PROBAST-2019. Report primary studies with TRIPOD+AI.

Pointer-only routes from §1 and §2, with no condensed checklist here: RIGHT, AGREE Reporting Checklist, TREND, SPIRIT (trial protocols without results), RECORD (routinely collected data added to STROBE), SRQR, CHEERS, GRAMMS, ARRIVE, PRISMA-ScR and PRISMA-NMA. Retrieve each full checklist from the EQUATOR Network or the target venue.

---

## 5. Phrasings That Do Not Settle the Design

Treat each as a prompt for a specific follow-up question, never as a routing decision. Full text with Chinese-language examples: `equator_routing_and_he_detail.md`.

| Phrasing | Why it does not settle the design | Ask |
|---|---|---|
| "randomly divided into two groups" | May be genuine randomisation or alternation, admission-order or clinician-preference allocation | How was the sequence generated, and was it concealed? Accept CONSORT only then |
| "retrospective analysis of cases treated in our department" | Fits a retrospective cohort, an uncontrolled case series and a cross-sectional study | Is there a comparison group? Were participants followed over time? |
| "observation of clinical efficacy", "comparison of group A and group B" | Usually a non-randomised intervention study, not a trial | Who decided which patients received which treatment? |
| "diagnostic value of X for Y", "area under the ROC curve" | Does not distinguish a prediction model from an index-test accuracy study | Is the deliverable a multivariable model? Is an index test compared with a reference standard? Resolve Q3 before Q5 |
| "a prediction model was established", "nomogram" | Settles the route the other way: TRIPOD+AI even for ordinary logistic regression | Confirm model output, development/evaluation stage |
| "analysis of risk factors" | Cohort or case-control | Q6a: did outcome status determine entry or sampling? |

---

## 6. Higher Education Research

Use the canonical sequence in §1. Higher-education topic labels do not change its decisions: an intervention is not CONSORT-routed until random assignment is established, and "retrospective comparison" does not establish cohort versus case-control sampling.

By frequency in higher-education research: PRISMA (policy reviews, teaching-strategy meta-analyses), COREQ (teacher/student interviews), STROBE (surveys and institutional data — cross-sectional; employment tracking — cohort; dropout risk factors — case-control), SQUIRE (teaching QI, curriculum reform, accreditation and institutional-research improvement), CONSORT (teaching experiments; rarer, high impact). Frequency only — not a second routing system. Full table: `equator_routing_and_he_detail.md`.

---

## Detail Files

Detail files live in `~/workspace/custom-skills/research-workflows-lite/`, preserving original §2–§11 numbers. Open the one matching the routed guideline.

- `equator_prisma_consort_detail.md` — PRISMA 2020 14-item condensed table with necessity levels and the flow-diagram template (§2), and the CONSORT 16-item table with higher-education notes (§3). Open with `muse.read` when a study routes to PRISMA or CONSORT and item-level wording or the flow template is needed.
- `equator_strobe_coreq_squire_detail.md` — STROBE 14-item table and higher-education examples (§4), COREQ tables across its three domains (§5), and SQUIRE 2.0 15-item table with higher-education QA uses (§6). Open with `muse.read` when a study routes to STROBE, COREQ or SQUIRE.
- `equator_care_detail.md` — CARE 2013 condensed table (items 1–13), adapted-artifact citation (Gagnier et al., *J Med Case Rep* 2013;7:223, CC BY 2.0), official checklist link, modification note and application notes (§7). Open with `muse.read` when a study routes to CARE.
- `equator_stard_detail.md` — STARD 2015 30-item condensed table, STARD-AI extension note, adapted-artifact citation and CC BY-NC 4.0 licence note, official checklist link and application notes (§8). Open with `muse.read` when a study routes to STARD 2015 or STARD-AI.
- `equator_tripod_ai_detail.md` — TRIPOD+AI 2024 condensed table (items 1–27c) with D/E applicability, adapted-artifact citation (Collins et al., *BMJ* 2024;385:e078378, CC BY 4.0), official checklist link and application notes (§9). Open with `muse.read` when a study routes to TRIPOD+AI.
- `equator_routing_and_he_detail.md` — Full routing sequence Q0–Q6a with scope/version anchor links, output and ambiguity rules, ambiguous phrasings with Chinese-language examples (§10), and the higher-education frequency ranking and quick-selection notes (§11). Open with `muse.read` when the condensed routing in §1 does not settle the design, a scholar's phrasing is ambiguous, or the higher-education detail is needed in full.
