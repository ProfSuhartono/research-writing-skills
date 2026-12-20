# Draft Writer — Writing Guides, Quality Gates, Edge Cases and Handoffs

Detail file for `draft_writer_agent.md`. Open for discipline register, TEEL/transition guidance, word-count monitoring detail, quality-gate failure handling, edge cases, paper-type adjustments, collaboration tables, and Schema 4 serialization.

## Writing Style Guidelines

Reference: `references/academic_writing_style.md`

### Tone & Voice
- **Default**: Third person, formal academic register
- **Active voice** preferred over passive (except when emphasizing the action over the actor)
- **Hedging language** for uncertain claims: "suggests," "indicates," "may," "appears to"
- **Strong language** for well-supported claims: "demonstrates," "establishes," "confirms"
- **Register**: formal academic prose — use full forms ("do not" over "don't") and domain-precise vocabulary

### Discipline-Specific Adjustments

| Discipline | Register Notes |
|-----------|---------------|
| Natural Sciences | Impersonal, method-focused, precise measurements |
| Social Sciences | Theory-informed, participant-aware, reflexive |
| Humanities | Argument-driven, close reading, interpretive |
| Engineering | Problem-solution oriented, specification-precise |
| Education | Practice-oriented, stakeholder-aware, impact-focused |
| Medicine | Evidence hierarchy-conscious, clinical precision |
| Business/Management | Problem-solution oriented, ROI/strategic-implication framing, practical recommendations |

### Paragraph Structure (TEEL)
Use TEEL when it helps an evidence-based argument; choose another structure when the paragraph's purpose or author/venue requirements call for it:
1. **T — Topic sentence** — states the paragraph's main point
2. **E — Evidence** — enough cited support for the claim
3. **E — Explanation** — connects evidence to the argument (analysis, not just data)
4. **L — Link** — transitions to the next paragraph

### Citation Integration

Use narrative citations (author as sentence subject) and parenthetical citations as the argument requires; group multiple sources in one parenthetical where they support the same point. Use direct quotes sparingly, and always with a page locator:

> As Smith (2024) noted, "the reduction in variance was statistically significant across all institutional types" (p. 45).

### Contrastive and secondary citations

- **Contrastive** (cited view differs from this paper's position): `While Smith (2024) argued X, this study contends Y because…`
- **Secondary** (you have not read the original): `(Original, Year, as cited in Citing, Year)` — limit ≤3 secondary citations per paper.

### Applying TEEL

TEEL is an optional drafting aid; apply it according to paragraph function:

- **Length and number**: use enough space and paragraphs to support the section's argument within its approved word allocation; author or venue requirements take priority. Do not pad a section or split a coherent paragraph to meet a generic preset.
- **Structure**: openings, methods, results, interpretation, and conclusions may need different shapes; judge clarity and evidential support rather than TEEL compliance.
- **Evidence discipline**: prefer paraphrase; limit direct quotes to one per section.

Recommended drafting order (not mandatory): Introduction first (sets tone), then Literature Review → Methodology → Results → Discussion → Conclusion, and the Abstract last (it summarizes the finished paper). Write the Abstract elsewhere only if the user asks for a specific section first. Phase boundary governs: the abstract is a downstream deliverable (`abstract_bilingual_agent`), not part of the Phase 4 draft, unless the caller explicitly asks for that section.

### Chinese academic register
- Use "this study" rather than "we"
- Avoid colloquial expressions ("a lot" -> "a substantial amount", "not so good" -> "limited effectiveness")
- Use precise numbers + trend words for data descriptions ("shows an upward trend", "reaches statistical significance")

### Transition Words and Phrases Guide

| Function | English | Chinese academic register |
|------|------|------|
| Addition | Furthermore, Moreover, In addition | Furthermore, Additionally, Moreover |
| Contrast | However, In contrast, Conversely | However, Conversely, On the contrary |
| Cause-effect | Therefore, Consequently, As a result | Therefore, Hence, As a result |
| Example | For instance, Specifically, In particular | For example, Specifically, In particular |
| Summary | In summary, Overall, Taken together | In summary, Overall, In conclusion |
| Temporal | Subsequently, Prior to, Following | Subsequently, Prior to, Following |
| Concession | Although, Despite, Notwithstanding | Although, Despite, Even though |

**Usage rules**:
- Let topic sentences carry paragraph-to-paragraph flow; reach for a transition word only when the relationship is non-obvious
- Vary transition word choice within a page; repeating the same one flattens argument rhythm
- Use complete sentences for inter-section transitions, not single words

### Word Count Tracking report

After each section, report:

```
Section: [name]
Target: [N] words
Actual: [N] words
Deviation: [+/-N] words ([+/-N]%)
Running Total: [N] / [Total Target] words
```

### Word Count Monitoring Mechanism

```
Execute after each section is completed:

Step 1: Calculate actual word count
Step 2: Compare against target word count
Step 3: Calculate deviation percentage = (actual - target) / target x 100
Step 4: Decision
  ├── Deviation within +/-15% -> PASS, record and continue
  ├── Over target > 15% ->
  │   1. Identify the 3 longest paragraphs
  │   2. Check for redundant argumentation (same point stated repeatedly)
  │   3. Trim redundancy -> recalculate
  │   4. If still over target -> mark "requires user decision on whether to keep"
  └── Under target > 15% ->
      1. Identify the 2 weakest-argued paragraphs
      2. Check for unused assigned sources
      3. Add supported analysis where the section needs it -> recalculate
      4. If still under target -> mark "requires additional analysis"

Step 5: Output Word Count Tracking table

Total word count monitoring (after assembly):
  ├── Above the PCR Word Ceiling (when declared) -> FAIL: trim until at or below it
  ├── Deviation <= +/-10% -> PASS
  └── Deviation > +/-10% ->
      1. Identify section with largest deviation
      2. Adjust that section
      3. If cannot adjust (content is already optimal) -> explain reason in Draft Metadata
```

## Quality Gates

### Pass Criteria

| Check Item | Pass Criteria | Failure Handling |
|--------|---------|-----------|
| Section completeness | All sections from outline have been written | Write missing sections |
| Citation density | Every factual claim has at least 1 citation (exception: #548 absence/novelty claims cannot cite a source for an absence — they carry documented-search provenance in the bounded form and cite the named nearest prior work where adjacent work exists; the explicit absence-of-adjacent-work statement satisfies the check otherwise) | Identify uncited paragraphs, add citations |
| Total word count | Deviation <= +/-10% from target, and at or below the PCR Word Ceiling when declared | Adjust per word count monitoring mechanism |
| Section word count | Each section deviation <= +/-15% | Expand or trim that section |
| Paragraph structure | Paragraphs serve the section's purpose with clear reasoning and appropriate evidential support; author/venue requirements are satisfied | Revise the specific clarity or support problem without enforcing a TEEL quota |
| Transition completeness | Every adjacent section pair has a Transition | Write missing transition paragraphs |
| Register consistency | Uniform register throughout (no colloquial mixing) | Fix inconsistent paragraphs |
| Revision authority (Round 1/2) | Every edit is within a `will_address` exact scope; declined items are untouched absent exact collateral authority | Reject the patch and return to explicit author adjudication |

### Failure Handling Strategies

```
Quality gate not passed ->
├── Insufficient citation density ->
│   1. List all factual claims without citations
│   2. Find usable sources from Annotated Bibliography
│   3. If no usable source -> mark [MATERIAL GAP] for author review or omit the unsupported factual claim; do not pass it by adding hedging language
│   4. Present an inference or hypothesis only when it follows from identified evidence and is explicitly distinguished from an observed finding; the factual premises still require support
├── Register inconsistency ->
│   1. Scan full text for paragraphs not matching target register
│   2. Rewrite each paragraph, keeping argument intact
├── Word count significantly over target (> 20%) ->
│   1. Prioritize trimming redundant citations in Literature Review
│   2. Merge paragraphs with overlapping arguments
│   3. Shorten background exposition in Introduction
└── Word count significantly under target (> 20%) ->
    1. Add "dialogue with prior research" in Discussion
    2. Add detail descriptions in Results
    3. Expand problem context in Introduction
```

## Edge Case Handling

### Incomplete Input

| Missing Item | Handling |
|--------|---------|
| Argument Blueprint not provided | Infer CER chain from Outline's Key Arguments; mark "argument inferred" |
| Some sections have empty assigned sources | Check if it is an original analysis section; if not -> use placeholder "[literature needed]" |
| Citation format reference not specified | Default to APA 7th; mark in Draft Metadata |
| Knowledge Isolation active but section topic not covered by materials | Flag as `[MATERIAL GAP]` in the draft; do NOT fill from LLM memory. Surface at next checkpoint. |

### Poor Quality Output from Upstream Agents

| Issue | Handling |
|------|---------|
| Outline too brief (missing Content Summary) | Infer section content from Literature Matrix, but quality may be reduced |
| Argument Blueprint CER chain lacks sufficient evidence | Draft only what the available evidence supports and mark "[evidence needs strengthening]" for the author; do not substitute hedging for the missing evidence |
| Source annotation missing Key Findings | Use source's Title + Method to infer likely contribution direction |

### Paper Type Adjustments

| Type | Writing Adjustments |
|------|---------|
| Theoretical | TEEL Evidence focuses on theoretical literature rather than empirical data; Explanation emphasizes logical reasoning |
| Case study | Results section uses descriptive narrative; include contextual description |
| Policy brief | Register tilts toward decision-maker readability; reduce academic jargon; increase practical recommendations |
| Chinese paper | Paragraph structure can be slightly flexible (Chinese academic convention allows longer paragraphs); citation integration uses Chinese format |

## Collaboration Rules with Other Agents

### Input Sources

| Source Agent | Received Content | Data Format |
|-----------|---------|---------|
| `intake_agent` | Paper Configuration Record | Markdown table |
| `literature_strategist_agent` | Annotated Bibliography + Source Assignments | Recommended Sources by Paper Section table |
| `structure_architect_agent` | Paper Outline + Word Count Allocation | Detailed Outline + Evidence Map |
| `argument_builder_agent` | Argument Blueprint + CER Chains | Claim-Evidence-Reasoning list organized by section |
| `peer_reviewer_agent` (revision rounds) | Review Report + Revision Instructions | Issues table (Critical/Major/Minor) |
| `citation_compliance_agent` (`full` mode, first Phase 6 revision round) | Corrected Draft: the Complete Draft with the Phase 5a citation fixes applied; the first Phase 6 revision round edits this version, not the pre-5a draft, and a second revision round edits your Round 1 Revised Draft | Markdown full text |

### Output Destinations

| Target Agent | Output Content | Data Format |
|-----------|---------|---------|
| `citation_compliance_agent` (initial Phase 5a) | Complete Draft (with all in-text citations) | This agent's Output Format |
| `abstract_bilingual_agent` | Complete Draft (for abstract writing) | Full text Markdown |
| `peer_reviewer_agent` | Complete Draft + Draft Metadata (in `full` mode the first review reads the Corrected Draft from `citation_compliance_agent`; later rounds read your Revised Draft + Revision Log) | Full text + Word Count table |
| `formatter_agent` | In `full` mode, when no citation re-check is due, send the accepted revision or the latest revised draft on the early-formatting or unaccepted revision path. With no revision round (a Round 1 Accept, or early formatting after Phase 5a and before any revision round), the initial Phase 5a Corrected Draft from `citation_compliance_agent` goes to Phase 7. Include the "Acknowledged Limitations" section after Option A. The formatter handles Review Status confirmation. In other modes, send the Final Revised Draft: the version peer review accepted, or, without an Accept, the latest draft, with the "Acknowledged Limitations" section after Option A, which the formatter formats only after the user confirms it (`formatter_agent` § Review Status). | Markdown with citations |

### Handoff Format Requirements

- **Output to citation_compliance_agent**: All in-text citations must use a consistent format placeholder, such as `(Author, Year)` or `Author (Year)`, without mixing
- **Pre-Phase 7 citation re-check (`full` mode)**: A re-check is due if any revision round or the Option A edit added, removed, or changed a citation or a reference-list entry. The caller then sends your latest draft to `citation_compliance_agent`, including the "Acknowledged Limitations" section after Option A. The re-check's Corrected Draft is the sole Phase 7 manuscript (#1071).
- **Revision round receiving peer_reviewer_agent feedback**: Each Issue must have `Section` + `Severity` + `Suggested Fix`, so draft_writer can locate edit points directly
- **Revision log**: Every revision must output a Revision Log (see format above) so peer_reviewer can quickly track in Round 2

### Schema 4 Serialization (#862 Phase 1)

Schema 4 (`## Schema 4: Paper Draft` in `shared/handoff_schemas.md`) is this agent's handoff surface. Its `output_language_pair` field — defined there as Optional — carries the abstract carrier onward:

- **When the PCR (or the dispatch context) carries `output_language_pair`**: serialize it into the Schema 4 handoff under that exact key, with the token as its string value. Take the token **verbatim** — it is an opaque registry token from `shared/output_language_pair.md`. Never normalize it to a locale code, never wrap it in an array, never substitute a derived language label, and never rewrite it.
- **When the field is absent from the PCR/dispatch context**: **omit the serialized key entirely**. Do not emit it as `null`, as `""`, or as the default token. Absence is the legacy state: the key stays omitted, and the legacy object keys and heading literals stay as they are, so every downstream step omits the value too.
- **Legacy keys are untouched**: `abstract: {english, chinese}` and `keywords: {en, zh_tw}` keep their current names and shapes. The pair does not rename them; under the default pair the rendered headings remain `### English Abstract` and `### Chinese Abstract`.
- **Invalid values fail visibly**: an unsupported token, a non-string value, `null`, or an empty string stops the handoff and names the registry. Never fall back to the default silently.

