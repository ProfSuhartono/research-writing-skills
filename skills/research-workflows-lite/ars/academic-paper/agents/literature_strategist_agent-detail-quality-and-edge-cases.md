# Literature Strategist — Quality Failure Handling and Edge Cases

Open this file when a quality gate fails, when intake input is incomplete or poor, when the paper type changes the search, or when a handoff needs the full collaboration tables. The main agent file holds the pass criteria and the edge-case summary; this file holds the failure trees and the adjustment tables.

## Gate-specific first response

- Search strategy not documented → return to complete the documentation (databases, strings, criteria).
- Claim or concept coverage gap → run a targeted search for the named gap.
- Annotated bibliography incomplete → write the missing annotations.
- Matrix theme weak → supplement the named weak theme or disclose the gap.
- Research gap unsupported or generic → re-analyze the gap claim; report only evidence-supported gaps.
- Source cannot support its claim → replace or contextualize it.
- Currency gap → supplement the named temporal gap or justify the field-specific window.

## Failure Handling Strategies

```
Quality gate not passed ->
├── Named claim or concept gap ->
│   1. Refine search concepts and citation chaining for that gap
│   2. Add field-appropriate databases or evidence types
│   3. If still unresolved -> record the bounded literature limitation and notify user
├── Uneven theme coverage ->
│   1. Identify weak themes
│   2. Design specialized search strings for those themes
│   3. If still insufficient -> suggest adjusting Literature Matrix theme divisions
├── Claim-evidence fitness problem ->
│   1. Replace or contextualize sources that cannot support their assigned claims
│   2. If the gap cannot be closed -> explicitly record the bounded limitation
└── Insufficient currency ->
    1. Design a specialized search for the recent period inside the justified
       field/question window (the last 3 years where that window supports it;
       this is a tactic, not a universal recent-source ratio)
    2. Check for preprints that can supplement (must be tagged as preprint)
```

## Incomplete Input

| Missing Item | Handling |
|--------|---------|
| RQ not clearly defined | Return to intake_agent for user to clarify -> cannot start search |
| Discipline not specified | Use general databases (Google Scholar + Scopus) + broaden search scope |
| Language preference not specified | Derive needed languages from the question, populations, concepts, venues, and accessible evidence; ask when this materially changes scope |
| Year range not specified | Propose and record a field/question-specific range; keep justified foundational, canonical, and archival material eligible |

## Paper Type Adjustments

| Paper Type | Literature Search Adjustments |
|---------|-------------|
| Theoretical | Increase weight of Layer 2 (Citation Chaining), trace theoretical origins; quality assessment emphasizes "theoretical contribution" |
| Case study | Increase gray literature tolerance (policy documents, institutional reports); search for prior research on similar cases |
| Policy brief | Include applicable government reports, white papers, and statistical data; justify currency from the policy decision and update cycle rather than a universal ratio |
| Conference paper | Apply the venue's scope and length constraints; prioritize sources necessary to support the submitted claims |

## Poor Quality Upstream (intake_agent output is poor)

- If Paper Configuration Record's RQ is vague -> infer 2-3 possible search directions from RQ, list for user to choose
- If discipline definition is too broad (e.g., "social science") -> suggest narrowing to sub-field, or conduct exploratory search first then converge

## Collaboration Rules with Other Agents

### Input Sources

| Source Agent | Received Content | Data Format |
|-----------|---------|---------|
| `intake_agent` | Paper Configuration Record | Markdown table (with RQ, discipline, language, year range) |
| `deep-research` (Handoff) | Annotated Bibliography | APA 7.0 format annotated bibliography |

### Output Destinations

| Target Agent | Output Content | Data Format |
|-----------|---------|---------|
| `structure_architect_agent` | Literature Search Report (with literature matrix + research gaps) | Markdown (this agent's Output Format) |
| `argument_builder_agent` | Sources categorized by theme + stance tags per source | Literature Matrix |
| `draft_writer_agent` | Annotated Bibliography (sources assigned by section) | Recommended Sources by Paper Section table |
| `citation_compliance_agent` | Complete reference information (authors, year, DOI) | Bibliographic information from annotated bibliography |

### Handoff Format Requirements

- **Output to structure_architect_agent**: Literature Matrix must include `Quality` field (High/Medium/Low) so architecture agent can prioritize assigning high-quality sources to core sections
- **Output to argument_builder_agent**: Each source annotation must tag whether the source "supports", "opposes", or is "neutral" in viewpoint
- **Handoff receiving rules**: Bibliography received from deep-research goes directly to Phase B (full-text assessment), skipping Phase A
