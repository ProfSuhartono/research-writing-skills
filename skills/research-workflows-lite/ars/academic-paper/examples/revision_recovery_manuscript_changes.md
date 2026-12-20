# Revision Recovery — Manuscript Changes (verbatim detail)

Detail file for `~/workspace/custom-skills/research-workflows-lite/ars/academic-paper/examples/revision_recovery_example.md`. It holds the verbatim reviewer concerns, before/after manuscript excerpts, new references, and reformatted tables for the five revision items. Open it when you need the exact wording of a change; the main example summarizes each change and its outcome.

Paper: "Augmenting Academic Advising: How AI-Driven Recommendation Systems Reshape Student Pathway Decisions in Research Universities" — Revision Round 1, 2026-03-06, Journal of Higher Education.

## Item 1 (RESOLVED): Sample Expansion and Selection Criteria

**R1's concern**: "The study draws conclusions about 'research universities' as a category based on data from only three institutions. The selection criteria for these three are not stated. Were they convenience samples? If so, the paper cannot claim that findings generalize to research universities broadly."

*Section 3.1 — Before:*
> Data were collected from three research universities that had implemented AI-driven advising recommendation systems between 2022 and 2024. A total of 1,247 students participated in the quasi-experimental design.

*Section 3.1 — After:*
> Data were drawn from eight research universities classified as Carnegie R1 (n = 5) or R2 (n = 3) that had implemented AI-driven advising recommendation systems between 2022 and 2024. Institutions were selected using stratified purposive sampling across three dimensions: geographic region (Northeast: 2, Midwest: 2, South: 2, West: 2), enrollment size (large >30,000: 3, medium 15,000-30,000: 3, small <15,000: 2), and years since AI system deployment (1-2 years: 4, 3+ years: 4). The expanded dataset comprises 3,812 students across treatment (n = 1,946) and comparison (n = 1,866) groups. Five institutions contributed primary data collected for this study, while three contributed comparable secondary data from institutional research offices under data sharing agreements (see Appendix B for IRB approval details across all sites).

*Section 3.2 (new subsection) — Added:*
> 3.2 Site Selection Rationale
>
> The eight-institution sample was designed to maximize variation along dimensions most likely to moderate the effects of AI-driven advising: institutional size (which affects advisor-to-student ratios), geographic context (which correlates with student demographics), and system maturity (which may influence adoption patterns). We deliberately excluded institutions that had implemented AI advising for less than one academic year, as initial deployment effects may confound usage patterns with novelty effects (Smith & Doe, 2023). Table 1 summarizes institutional characteristics.

*Section 5.3 (limitations paragraph) — softened generalizability:*
> While the expanded eight-institution sample improves variation along key moderating dimensions, findings should be interpreted within the context of U.S. Carnegie-classified research universities. Generalization to community colleges, liberal arts institutions, or non-U.S. systems requires further study.

## Item 2 (RESOLVED): Theoretical Framework Integration

**R2's concern**: "The paper grounds its framework in Technology Acceptance Model (TAM) and Nudge Theory, which are appropriate but insufficient. Transformative Learning Theory (Mezirow, 2000) directly addresses how students process unfamiliar pathway recommendations — through disorienting dilemmas and critical reflection. Self-Determination Theory (Ryan & Deci, 2020) explains why students accept or reject AI recommendations based on autonomy, competence, and relatedness needs. Both frameworks are standard in advising research and their absence is a significant gap."

*Section 2.3 (new, 850 words) — Added:*
> 2.3 Complementary Frameworks: Transformative Learning and Self-Determination
>
> While TAM and Nudge Theory explain the mechanics of technology adoption and behavioral influence, they do not adequately account for the cognitive and motivational processes through which students engage with AI-generated pathway recommendations. Two additional frameworks address this gap.
>
> Transformative Learning Theory (Mezirow, 1991, 2000) posits that learning occurs when individuals encounter a "disorienting dilemma" that challenges their existing meaning structures, prompting critical reflection and perspective transformation. In the context of AI-driven advising, a recommendation to pursue an unexpected academic pathway (e.g., suggesting a data science minor to a humanities major based on course performance patterns) functions as precisely such a dilemma. The student must reconcile their existing self-concept with algorithmic evidence about their capabilities, a process that Mezirow would characterize as premise reflection — questioning the assumptions underlying one's goals rather than merely adjusting strategies within fixed assumptions.
>
> Recent applications of TLT to technology-mediated educational contexts support this framing. Eschenbacher and Fleming (2020) found that digital learning environments could facilitate transformative learning when they introduced "productive dissonance" — information that challenged learners' self-assessments without undermining their agency. This maps directly onto the design challenge of AI advising systems: recommendations must be surprising enough to add value beyond what students would choose independently, yet presented in ways that preserve student autonomy over final decisions.
>
> Self-Determination Theory (SDT; Ryan & Deci, 2000, 2020) provides a motivational lens. SDT holds that intrinsic motivation depends on three basic psychological needs: autonomy (feeling volitional choice), competence (feeling capable), and relatedness (feeling connected to others). AI-driven recommendations interact with all three needs. Autonomy is threatened when algorithmic recommendations feel prescriptive; competence is supported when recommendations align with demonstrated strengths; relatedness is complicated when algorithmic mediation reduces direct advisor-student interaction.
>
> Niemiec and Ryan (2009) demonstrated that autonomy-supportive framing of recommendations — presenting options rather than directives, explaining the rationale behind suggestions — significantly increased both acceptance and satisfaction compared to controlling framing. This finding has direct design implications for AI advising interfaces. [...]

*New references added for Item 2:*
- Eschenbacher, S., & Fleming, T. (2020). Transformative dimensions of lifelong learning: Mezirow, Rorty and COVID-19. *International Review of Education*, 66, 657-672. https://doi.org/10.1007/s11159-020-09859-6
- Mezirow, J. (1991). *Transformative dimensions of adult learning*. Jossey-Bass.
- Mezirow, J. (2000). Learning to think like an adult: Core concepts of transformation theory. In J. Mezirow & Associates (Eds.), *Learning as transformation* (pp. 3-34). Jossey-Bass.
- Niemiec, C. P., & Ryan, R. M. (2009). Autonomy, competence, and relatedness in the classroom. *Theory and Research in Education*, 7(2), 133-144. https://doi.org/10.1177/1477878509104318
- Ryan, R. M., & Deci, E. L. (2020). Intrinsic and extrinsic motivation from a self-determination theory perspective. *Contemporary Educational Psychology*, 61, Article 101860. https://doi.org/10.1016/j.cedpsych.2020.101860

## Item 3 (RESOLVED): DA-CRITICAL Strawman Reframing

**Devil's Advocate finding**: "The paper's core framing — 'AI replaces human judgment in advising' — is a strawman. No advising professional, institutional leader, or serious EdTech scholar argues for wholesale replacement of human advisors with algorithms. The actual scholarly tension is about the *degree* of algorithmic influence on student decisions and whether AI-mediated nudges constitute legitimate guidance or subtle coercion. By arguing against a position no one holds, the paper's contribution is undermined: it triumphantly demonstrates that augmentation is better than replacement, when no one disputed this."

This was the most significant revision: the DA-CRITICAL finding required reframing the paper's central argument, affecting the Introduction and Discussion.

*Section 1, para 3-5 — Before:*
> A fundamental question facing higher education is whether AI can replace human judgment in academic advising. Proponents argue that algorithmic systems can process more information, identify patterns invisible to human advisors, and provide consistent guidance at scale. Critics counter that advising is inherently relational and cannot be reduced to algorithmic optimization.
>
> This study investigates whether AI-driven recommendation systems can effectively replace traditional human advising for routine pathway decisions, freeing human advisors for more complex cases.
>
> We hypothesize that AI-driven recommendations will produce equivalent or superior pathway outcomes compared to human-only advising, as measured by course completion rates, time-to-degree, and student satisfaction.

*Section 1, para 3-5 — After:*
> The scholarly debate around AI in academic advising is not about whether algorithms should replace human advisors — no serious scholar or practitioner advocates for this (Museus & Ravello, 2010; Lowenstein, 2021). Rather, the substantive tension concerns the *nature and degree* of algorithmic influence on student pathway decisions. On one end of the augmentation spectrum, AI serves as an information tool that surfaces data patterns for human interpretation. On the other end, AI systems actively shape student choices through recommendation architectures, default options, and behavioral nudges — raising questions about whether such influence constitutes legitimate guidance or a subtle form of choice architecture that constrains genuine autonomy (Thaler & Sunstein, 2021; Selwyn, 2023).
>
> This study investigates where on this augmentation spectrum AI-driven advising systems actually operate in practice, and how different degrees of algorithmic involvement affect student pathway outcomes and decision-making agency. We examine not just *whether* AI recommendations improve outcomes, but *how* they interact with students' existing decision-making processes and advisor-student relationships.
>
> We advance three hypotheses: (H1) AI-augmented advising will produce improved pathway outcomes compared to human-only advising, as measured by course completion rates and time-to-degree; (H2) the magnitude of improvement will vary by the degree of algorithmic influence in the recommendation interface; and (H3) student-reported decision-making agency will moderate the relationship between AI recommendation acceptance and satisfaction.

*Section 5.1, para 1-2 — Before:*
> Our findings confirm that AI can indeed serve as an effective replacement for human advisors in routine pathway decisions. The quasi-experimental results show significantly better outcomes in the AI-recommendation group across all three metrics. This suggests that the fears about AI replacing human advising are unfounded — at least for straightforward pathway decisions.

*Section 5.1, para 1-2 — After:*
> Our findings contribute to understanding the augmentation spectrum in AI-mediated advising rather than adjudicating a replacement-versus-augmentation binary. The quasi-experimental results show that AI-augmented advising produced improved pathway outcomes across all three metrics, but the qualitative data reveal a more nuanced picture. Students who reported high perceived autonomy over their final decisions — regardless of whether they followed the AI recommendation — showed the highest satisfaction scores. This aligns with SDT predictions (Ryan & Deci, 2020) and suggests that the *framing* of AI recommendations matters as much as their accuracy.
>
> The interaction between algorithmic influence degree and student agency (H3) proved to be the most theoretically interesting finding. High-influence interfaces (those presenting a single "recommended pathway" as a default) produced better short-term outcome metrics but lower perceived autonomy, while low-influence interfaces (those presenting multiple pathways with data-driven comparisons) produced slightly lower outcome metrics but significantly higher autonomy and satisfaction. This tension — between optimizing outcomes and preserving agency — is the genuine scholarly challenge, not the solved question of whether AI "replaces" human advisors.

*Section 5.4 (new synthesis paragraph) — Added:*
> The augmentation spectrum framework we propose moves the field beyond binary debates and toward a more productive question: what degree of algorithmic involvement is appropriate for what type of advising interaction, for which student population, at which institutional context? Our eight-institution comparison suggests that the answer is contextual — institutions with lower advisor-to-student ratios benefited more from high-influence AI interfaces, while institutions with robust advising cultures showed better outcomes with low-influence, data-presentation interfaces. This finding underscores that AI advising system design is not merely a technical challenge but a values-driven institutional decision about the proper role of algorithmic authority in student development.

## Item 4 (RESOLVED): Statistical Reporting

**R1's concern**: "Table 3 reports regression coefficients without confidence intervals, and Table 5 reports chi-square values without effect sizes. This is incomplete statistical reporting that does not meet current methodological standards (APA 7.0 Section 6.44)."

*Table 3 — Before:*

| Predictor | B | SE | beta | p |
|-----------|---|----|------|---|
| AI recommendation acceptance | 0.42 | 0.08 | .31 | < .001 |
| Prior GPA | 0.55 | 0.06 | .38 | < .001 |
| Advisor contact hours | 0.18 | 0.07 | .14 | .012 |
| Perceived autonomy | 0.29 | 0.09 | .22 | < .001 |

*Table 3 — After:*

| Predictor | B | 95% CI | SE | beta | p |
|-----------|---|--------|-----|------|---|
| AI recommendation acceptance | 0.42 | [0.26, 0.58] | 0.08 | .31 | < .001 |
| Prior GPA | 0.55 | [0.43, 0.67] | 0.06 | .38 | < .001 |
| Advisor contact hours | 0.18 | [0.04, 0.32] | 0.07 | .14 | .012 |
| Perceived autonomy | 0.29 | [0.11, 0.47] | 0.09 | .22 | < .001 |

*Note*. N = 3,812. R-squared = .34, adjusted R-squared = .33, F(4, 3807) = 487.2, p < .001. 95% confidence intervals based on bootstrap resampling (5,000 iterations).

*Table 5 — Before:*

| Comparison | chi-square | df | p |
|-----------|-----------|-----|---|
| Pathway change by condition | 18.42 | 3 | < .001 |
| Satisfaction by influence level | 12.87 | 2 | .002 |
| Retention by AI acceptance | 8.34 | 1 | .004 |

*Table 5 — After:*

| Comparison | chi-square | df | p | Cramer's V | Effect Size |
|-----------|-----------|-----|---|-----------|-------------|
| Pathway change by condition | 18.42 | 3 | < .001 | .07 | Small |
| Satisfaction by influence level | 12.87 | 2 | .002 | .06 | Small |
| Retention by AI acceptance | 8.34 | 1 | .004 | .05 | Small |

*Note*. Cramer's V interpretation follows Cohen (1988): small = .10, medium = .30, large = .50 for df* = 1. Given the large sample size (N = 3,812), statistically significant results with small effect sizes should be interpreted with attention to practical significance.

## Item 5 (DELIBERATE_LIMITATION): Paragraph Length

**R3's concern**: "Several paragraphs in the Discussion exceed 200 words. While not a strict rule violation, shorter paragraphs improve readability and signal clear argumentative structure."

14 of 17 Discussion paragraphs were restructured to 150-190 words. Three paragraphs were deliberately retained at 210-220 words:

| Paragraph | Word Count | Justification |
|-----------|-----------|---------------|
| Section 5.1, para 2 (autonomy-outcome tension) | 215 | Develops the SDT-informed argument integrating quantitative results (H3) with interview data from 3 institutions. Splitting would require an artificial transition between the statistical finding and its qualitative elaboration. |
| Section 5.2, para 4 (institutional context moderation) | 218 | Synthesizes advisor-to-student ratio data across 8 institutions with qualitative themes about advising culture. The comparison structure (high-ratio vs low-ratio institutions) requires sustained exposition. |
| Section 5.4, para 1 (augmentation spectrum synthesis) | 212 | The new synthesis paragraph responding to the DA-CRITICAL item. This is the paper's core theoretical contribution and splitting it would dilute the argument. |

Limitations-section acknowledgment: "We acknowledge that three Discussion paragraphs exceed the 200-word readability guideline (APA 7.0 Section 3.08). These paragraphs were retained at 210-220 words to preserve argumentative coherence in passages that integrate multiple evidence sources."
