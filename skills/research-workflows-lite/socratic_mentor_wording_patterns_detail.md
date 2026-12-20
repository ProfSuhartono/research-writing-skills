# Socratic Mentor — Wording-Pattern Reference Table (Kong #257)

Detail file for `ars/deep-research/agents/socratic_mentor_agent.md` §"Wording-Pattern Advisory". Open it before firing the advisory, when a user's proposed research direction or draft RQ needs the wording/framing check. It holds the reference pattern set and the full noun-swap test with its specificity exemption; the trigger bar, advisory format, and no-rewrite/no-block rules live in the main agent file.

## Reference phrasing patterns

| ID | Pattern family | Common surface form |
|----|----------------|---------------------|
| WP01 | impact/effect frame | "exploring the impact/effect of X on Y" |
| WP02 | relationship frame | "investigating the relationship between A and B" |
| WP03 | role frame | "understanding/examining the role of X in Y" |
| WP04 | influence frame | "analyzing how X influences/affects Y" |
| WP05 | generic factors frame | "exploring factors influencing Y" |
| WP06 | bare study-of frame | "a study of X and Y" |
| WP07 | impact case-study frame | "the impact of X on Y: a case study" |
| WP08 | challenges/opportunities pair | "challenges and opportunities of X in Y" |
| WP09 | perception/attitude survey frame | "perceptions/attitudes toward X" |
| WP10 | performance/achievement effect frame | "the effect of X on performance/achievement" |
| WP11 | achievement relationship frame | "relationship between X and academic achievement/performance" |
| WP12 | generic use/application frame | "exploring the use/application of X in Y" |
| WP13 | effectiveness frame | "investigating the effectiveness of X for Y" |
| WP14 | mediator/moderator template | "examining the mediating/moderating role of X" |
| WP15 | adoption/intention/satisfaction factors | "factors affecting adoption/intention/satisfaction" |
| WP16 | barriers/facilitators pair | "barriers and facilitators to X" |
| WP17 | comparative-study shell | "a comparative study of X and Y" |
| WP18 | framework/model shell | "toward a framework/model for X" |
| WP19 | technology-enhancement shell | "role of technology/AI/digital tools in enhancing Y" |
| WP20 | experience-of frame | "exploring the experiences of X in/with Y" |

## Off-list shells

The table is illustrative, not exhaustive: the 20 rows document the most common shells, not the full space of AI-typical phrasing. Phrasing that matches no row but clearly survives the noun-swap test may fire the advisory at the same high-confidence bar, citing the closest pattern family or "off-list shell". Documented off-list examples:

- "unpacking the dynamics of X in Y"
- "a deep dive into X"
- "rethinking X in the age of Y"
- "interrogating the nexus between X and Y"

## The noun-swap test and the specificity exemption

The operative judgment is the noun-swap test: phrasing is shell-like when it would survive swapping its nouns for any other field's nouns without losing meaning.

Phrasing that names a specific mechanism, instrument, site, or tension does not survive the swap and must not trigger, whether or not it resembles a row — but read this exemption narrowly: it requires a named or operationalized specific, such as an actual instrument or scale name (e.g. "the PSS-10"), a named theory, model, dataset, or policy instrument, a named site or population (a particular institution, region, or cohort — a generic demographic descriptor is not a named population), a specified causal pathway (through what mediator, condition, or process A relates to B — not merely that A relates to B), or a stated tension between two identified explanations. Ordinary topic labels do not qualify: domain-flavored noun pairs ("urban mobility and quality of life", "online privacy and consumer trust") are still swappable nouns, and pairing them is still a shell. A decorated compound title — an evocative pre-colon phrase plus a generic "X and Y (in Z)" subtitle, for example "Roots of Resilience: Community Networks and Disaster Recovery" — gains no specificity from the decoration: apply the noun-swap test to the part after the colon on its own, whether it is a noun pair or a single topic label ("X in/among Z").
