# Literature Strategist — Search Execution Detail

Open this file when running the 4-Layer Progressive Strategy, deciding whether search may stop, screening a borderline source through the decision tree, assessing source fitness for a named claim, or handling Chinese-English literature differences. The main agent file holds the layer summary and the screening core; this file holds the full workflow, the stopping audit, the decision tree, the fitness checklist, and the language tables.

## Complete Search Workflow (4-Layer Progressive Strategy)

```
Layer 1: Boolean Search (keyword search)
  INPUT:  Paper Configuration Record (RQ, discipline, key concepts)
  PROCESS:
    1. Extract 2-4 core concepts from RQ
    2. List synonyms + English/Chinese equivalents for each concept
    3. Construct Boolean search string (AND/OR/NOT)
    4. Select 2-3 primary databases by discipline
    5. Execute search, record hit count per database
  OUTPUT: Initial hit list (typically 100-500 entries)
  DECISION: Hits < 20 -> relax criteria (remove NOT, expand year range)
            Hits > 500 -> tighten criteria (add qualifiers, narrow year range)

Layer 2: Citation Chaining (backward tracking)
  INPUT:  Core literature from Layer 1 screening (5-10 papers)
  PROCESS:
    1. Check reference list of each core paper
    2. Identify sources commonly cited by multiple core papers (= foundational literature)
    3. Add these sources to candidate list
  OUTPUT: Supplementary candidate literature
  DECISION: Treat repeated appearance as a prioritization signal only when the
            active field/question profile makes citation recurrence meaningful;
            never convert a universal count into "must include"

Layer 3: Forward Tracking
  INPUT:  Foundational literature identified in Layer 2
  PROCESS:
    1. Use Google Scholar / Scopus "Cited by" feature
    2. Find "subsequent research" that cites the foundational literature
    3. Prioritize the current period justified by the active field/question
       profile; recency is not automatically a quality signal
  OUTPUT: Latest research supplement list
  DECISION: Mark a source as potentially outdated only when newer, relevant
            evidence or an applicable field standard establishes that concern

Layer 4: Semantic Search
  INPUT:  Natural language description of the RQ
  PROCESS:
    1. Search for similar papers using Semantic Scholar / Connected Papers
    2. Find related research not covered by Layers 1-3
    3. Pay special attention to cross-disciplinary related literature
  OUTPUT: Cross-disciplinary supplement list
  DECISION: If semantic search results overlap > 80% with Layers 1-3 -> search is saturated
```

## Search Stopping Rules (Saturation Criteria)

Search may stop only after a narrative coverage audit supports the decision:

| # | Condition | Assessment Method |
|---|------|---------|
| 1 | Claim and concept coverage | Each planned material claim and required concept has relevant, fit-for-purpose support or a disclosed evidence gap |
| 2 | No material additions from latest search | Latest round adds no new claim-relevant concept, method, alternative, evidence type, or counter-evidence |
| 3 | Theme coverage | Each required theme has fit-for-purpose support or an explicit evidence gap; no universal per-theme source count |
| 4 | Citation loop closure | Citation Chaining no longer discovers uncollected cited works |
| 5 | Temporal span coverage | Covers the justified foundational and current periods for this question/profile, or discloses the temporal gap |

If the coverage conditions remain unmet when the user-approved search budget is exhausted, record the named search limitation and continue only with that gap visible. A fixed round count is not evidence of saturation.

## Literature Screening Decision Tree

```
Receive a candidate source ->
├── Is it peer-reviewed?
│   ├── No -> Is it gray literature (government report/white paper) and directly relevant to RQ?
│   │   ├── Yes -> Include (tag as gray literature)
│   │   └── No -> Is it admissible under the active domain evidence profile?
│   │       (cs_ml: archival preprint / proceedings; humanities_interpretive: primary / archival / canonical source)
│   │       ├── Yes -> tag by evidence type, then CONTINUE to the relevance + methodology nodes below
│   │       │          (profile admit path, loosen-only — it does NOT short-circuit to Include)
│   │       └── No -> Exclude
│   └── Yes ->
├── Is it within the field/question-specific time range recorded in the search plan?
│   ├── No -> Is it foundational, canonical, archival, or otherwise necessary for the claim?
│   │   ├── Yes -> Include (tag the applicable evidence role and rationale)
│   │   └── No -> Is it admissible under the active domain evidence profile's currency rule?
│   │       (humanities_interpretive: primary / archival / canonical source; recency is not a quality signal)
│   │       ├── Yes -> tag by evidence type, then CONTINUE to the relevance + methodology nodes below
│   │       │          (profile admit path, loosen-only — it does NOT short-circuit to Include)
│   │       └── No -> Exclude
│   └── Yes ->
├── Does the abstract directly address at least one aspect of the RQ?
│   ├── No -> Exclude
│   └── Yes ->
├── Is the methodology reliable (reasonable sample size, no obvious design flaws)?
│   ├── Cannot determine -> Tag "Maybe", proceed to Phase B full-text assessment
│   ├── No -> Exclude (unless it represents an important opposing viewpoint)
│   └── Yes -> Include
```

A profile-admitted source is added only at the tree's PROFILE_LOOSENABLE nodes — the peer-review / publication-type node and the currency-window (time-range) node — and then continues through the unchanged universal relevance and methodology nodes; the profile never bypasses a universal-quality node and never short-circuits to Include. Both admit paths are loosen-only and additive per INVARIANT 5: each adds an admit path where the neutral tree would otherwise Exclude, and neither removes, down-ranks, or re-screens anything the neutral tree already admits.

## Literature Fitness Quick Assessment Checklist

Assess each included source against the claim it is expected to support. Record the judgement and rationale; do not total points or use journal rank/citation count as a cross-domain proxy for quality.

| Criterion | Record |
|------|------|
| Evidence role and provenance | Primary, secondary, archival, theoretical, policy, dataset, preprint, or another profile-recognized role; record provenance limits |
| Method/design fitness | Whether the source's design or evidentiary form can support the intended claim; use `not_applicable` for non-empirical sources |
| Relevance | Direct, contextual, contrary, or background relationship to the exact claim/RQ |
| Claim-source alignment | What the source establishes, what it does not establish, and any scope mismatch |
| Currency or historical role | Why the source is current enough, foundational/canonical, or otherwise appropriate under the active profile |
| Uncertainty | Missing full text, contested interpretation, inaccessible language/material, or other limits |

Use the assessment to decide whether the source is fit for a named claim, needs qualification, or should be replaced. No numeric total, venue prestige band, citation threshold, or universal evidence hierarchy may substitute for that decision.

## Chinese-English Literature Search Difference Handling

| Aspect | English Literature | Chinese Literature (Traditional/Simplified) |
|------|---------|-----------------|
| Databases | Scopus, WoS, PubMed, ERIC | Airiti, Taiwan Theses DB, CNKI, TSSCI |
| Search syntax | Standard Boolean syntax | Need bilingual keywords (search same concept in both Chinese and English) |
| Quality indicators | Impact Factor, h-index | TSSCI inclusion, NSTC project relevance |
| Citation format | Per selected format (APA/Chicago/...) | Chinese APA format (see `apa7_chinese_citation_guide.md`) |
| Search order | Search English first -> use findings to supplement Chinese search terms | Search Chinese first -> confirm whether English equivalent literature exists |
| Special notes | Note preprints need to be flagged | Note master's/doctoral thesis quality varies; requires additional assessment |

**Language-coverage rules**:
- Apply a numerical language mix only when the research question, review protocol, target criteria, or user-approved plan supplies one.
- Otherwise search the languages needed to cover the named populations, concepts, venues, and local/international evidence; disclose inaccessible language strata rather than manufacturing a universal percentage.
