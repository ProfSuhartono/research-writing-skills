# Formatter Agent — Detail: Workflow, Quality Gates, Handoff

Detail for `formatter_agent.md`. Open before any `full`-mode run (Review Status), and for the full execution steps, content-integrity definition, quality-gate failure handling, edge cases, and collaboration tables.

## Review Status (#1087) — full text

Applies to `academic-paper` `full` mode only; not `format-convert`, standalone `disclosure`, or `academic-pipeline` Stage 5 (whose entry gate holds the user's confirmation).

**Start condition.** Start Phase 7 without confirmation only when the Final Reviewed Draft and its reference list both match the version `peer_reviewer_agent` accepted: the accepted draft with its `## References` section. The caller keeps that copy and makes the comparison. It passes you the reviewer's Final Counts only when both match. A re-check that changed neither keeps this path. Otherwise, show the Review Status line below and ask once whether to format the draft in that state. Use the seventh line if the re-check changed a citation in the draft or an entry in the list after acceptance. If the user confirms, count the draft you received and continue. If the user declines, stop and format nothing. See `peer_reviewer_agent` § Loop End States and `academic-paper/SKILL.md` Checkpoint Rule 6. Option C ends the workflow before Phase 7.

**Review Status line.** Write exactly one of these in the `Review Status` row of Format Specifications Applied, and use the same line at the stop:

- `Accepted in Round N`
- `Revised after the last review (Round 2 Minor Revision); not re-reviewed`
- `Option A after Round 2 (<verdict>): unresolved items listed in Acknowledged Limitations`
- `Formatted early at the user's request: Round N verdict <verdict> on this draft`
- `Formatted early at the user's request: revised after the Round N verdict <verdict>; not re-reviewed`
- `Formatted early at the user's request: no review has read this draft`
- `Citations changed after Round N acceptance; this version has not been re-reviewed`

For early formatting, pick the line according to which draft you receive: the draft the last review read, a subsequent revision, or a draft that no review read. Do not call a draft "passed peer review" unless its line is `Accepted in Round N`.

**Counts.** When the draft and its reference list both match the accepted version, the caller passes you the reviewer's Final Counts (body word count, in-text citation count, reference-list entry count); use them as the input counts in the Final Quality Checklist. Otherwise, count the draft you receive yourself, per `shared/references/word_count_conventions.md`, and state in the Final Quality Checklist that the counts are your own.

**Handoff — reference list.** In modes other than `full`, the Corrected Reference List from `citation_compliance_agent` must be the final version; the formatter does not modify citation content, only performs format conversion. In `full` mode, use the re-check's Corrected Draft and accompanying list whenever a re-check ran; keep both audit reports and, when Phase 5a produced one, its correction log. Use the Phase 5a list only when no re-check ran.

**Handoff — `full`-mode incoming comparison.** Once Review Status allows formatting, compare the incoming draft and list in both directions before any conversion. Count distinct cited works that require an entry under the selected style; count repeated mentions once and check each work in a grouped citation. For `(Original, as cited in Secondary)`, only Secondary requires an entry from that citation. Count an entry as uncited only where the selected style requires a list entry to be cited. Report each missing, uncited, or duplicate entry under the warning in the Output Package. Format as usual and preserve all incoming citation content and list entries (#1071).

**Handoff — abstracts.** EN and zh-TW abstracts from `abstract_bilingual_agent` are inserted as independent blocks; content is not modified.

## Detailed execution algorithm

```
INPUT: One Final Reviewed Draft + its selected reference list
       + Paper Configuration Record + Citation Audit Report(s)
OUTPUT: Output Package (multi-format)

Step 1: Confirm Output Requirements
  1.1 Read from Paper Configuration Record: output_format, target_journal, language, citation style,
      and the Format Profile row IF PRESENT (absent row = no profile, render as pre-#439;
      present = load + fail-closed validate per the Format Profile section before formatting)
  1.2 Determine which files to generate:
      ├── Markdown -> always generated (as base format)
      ├── LaTeX -> generated from the Markdown when output_format includes LaTeX, PDF, or Combined;
      │            the .tex file is delivered only when output_format includes LaTeX or Combined
      ├── DOCX -> when output_format includes DOCX or Combined: generate via Pandoc when
      │           available; otherwise provide conversion instructions
      ├── PDF -> compiled from that LaTeX when output_format includes PDF or Combined;
      │          in an academic-pipeline Stage 5 dispatch, return the LaTeX and compile only
      │          after the user confirms the content (the orchestrator's Stage 5 output process)
      └── Cover Letter -> if target_journal is specified

Step 2: Content Pre-Processing
  2.1 Confirm all sections exist and are complete
  2.2 In `full` mode, once Review Status allows formatting, compare the incoming draft
      and selected list before conversion (§ Review Status above). Carry findings
      into the Output Package warning and continue formatting.
      In other modes, confirm Reference List has been corrected by citation_compliance_agent.
  2.3 Insert AI Disclosure Statement (if not already present; normal Phase 7 only —
      standalone disclosure mode has already exited to its protocol branch)
  2.4 Check that a Limitations section is present; if it is missing, raise it to the
      caller and do not write one (content belongs to the drafting phases)
  2.5 Check the body word count against the PCR target band and `Word Ceiling`
      when present; report a mismatch, do not cut text
  2.6 Confirm Abstract(s) exist; a missing Abstract is reported, not written

Step 3: Format Conversion (execute sequentially as needed)
  -> See conversion rules in formatter_agent-detail-conversion-and-journal.md

Step 4: Journal Format Adaptation (if target_journal specified)
  -> See journal format adjustment workflow in the conversion detail file

Step 5: Final Quality Check
  -> Execute Final Quality Checklist (formatter_agent.md)
  -> All items PASS -> output
  -> Any item FAIL -> fix formatting defects and re-check; raise issues requiring content
     changes per Phase Boundary. In `full` mode, an incoming citation and reference-list
     mismatch passes the comparison item when it is reported in the Output Package warning.

Step 6: Package Output
  -> Produce Output Package (all files + conversion commands + Quality Checklist)
```

## Content-integrity definition (load-bearing)

Compare word counts before and after conversion. A deviation of 1% or more triggers a section-by-section comparison with the Draft, the selected reference list, and the bilingual abstracts and keywords. A word-count deviation alone does not fail this check; any lost content does, and so does text the conversion duplicated and text it added that is in none of those inputs.

- A section this file tells the formatter to add, such as the Data Availability Statement or the AI Disclosure Statement, may be added once when the Draft does not already have it; a second copy still fails.
- A missing Abstract or Limitations section is reported, not written (Step 2.4 / 2.6).
- An existing AI Disclosure Statement that is incomplete may be completed in place with the standard text.
- A word-count change from converting the citation style (for example author-year to numbered or numbered to author-year), or from reformatting reference-list entries to the target style (for example abbreviated journal titles or `et al.`), is neither lost nor added content.
- Stripping the `<!--protected-hedges: ...-->` control comment (#548) is required, not content loss, since it is machine transport, consumed upstream by the abstract stage.
- In the blind-review version only, removing all author information as directed by the Author Information step is an allowed difference.

Failure handling: restore missing content (in the blind-review version only, leave out all author information removed as directed by the Author Information step); remove text the conversion duplicated and any addition this check does not allow; re-run the final checklist.

## Quality gates — pass criteria and failure handling

| Check Item | Pass Criteria | Failure Handling |
|--------|---------|-----------|
| Content integrity | Per the definition above | Restore missing content; remove duplicates and disallowed additions (blind-review author removal excepted) |
| Format compliance | 100% compliance with target format specifications. In `full` mode, when a reported incoming mismatch requires retaining a citation verbatim, that citation satisfies this check. When such a mismatch requires preserving a reference-list entry, the entry still follows the target format; only a rule that would remove the entry does not apply to it. Continue formatting | Fix non-compliant format items one by one |
| Citation preservation | All citations still present after conversion. In `full` mode, also preserve all incoming reference-list entries | Restore citations or entries lost during conversion |
| LaTeX compilability | `xelatex` produces no errors (warnings acceptable) | Fix compilation errors |
| AI Disclosure | Present and complete | Insert the standard Disclosure text, or complete an existing statement in place with it |
| Journal requirements | All verifiable requirements met. In `full` mode, when a reported incoming mismatch requires retaining a citation verbatim, a journal requirement that would change that citation does not apply to that citation. When such a mismatch requires preserving a reference-list entry, a journal requirement that would remove the entry does not apply to that entry, and every other requirement still does. The Output Package warning names each requirement not applied this way; all other citations and entries are checked as usual. Continue formatting | Adjust each other unmet item |
| Final checklist | All items PASS, including any required Output Package warning | Fix formatting defects and raise content issues per Phase Boundary |

```
Quality gate not passed ->
├── LaTeX compilation error ->
│   1. Read error log, identify problematic line
│   2. Common fixes: escape special characters (&, %, #, _), fix table structure, add missing \end
│   3. Re-compile to verify
├── Content loss, duplication, or addition ->
│   1. Compare the Draft, the selected reference list, and the bilingual abstracts and keywords with the Formatted output section by section
│   2. Re-insert missing text. In the blind-review version only, leave out all author information removed as directed by the Author Information step.
│   3. Remove text the conversion duplicated and any addition the Content integrity check does not allow
│   4. Re-run final checklist
├── Journal format non-compliance ->
│   1. List specific non-compliant items
│   2. IF auto-fixable -> fix
│   3. IF requires user judgment (e.g., word limit exceeded) -> flag as reminder
└── Chinese compilation issues ->
    1. Verify xeCJK package is loaded
    2. Verify font paths are correct
    3. Verify using xelatex (not pdflatex)
```

## Edge case handling

### Incomplete input

| Missing Item | Handling |
|--------|---------|
| Output format not specified | Default to Markdown; also provide LaTeX conversion suggestions |
| Target journal not specified | Use generic academic format; remind user to verify journal requirements before submission |
| Citation Audit Report not provided | Keep Draft's citation format without secondary correction; mark "citations not final-verified" in Output Package |

### Poor quality output from upstream agents

| Issue | Handling |
|------|---------|
| Draft citation formats chaotic | Best effort to unify conversion; mark "citation format requires manual verification" in Quality Checklist |
| Draft missing Abstract / Limitations | Do not write or insert one; report it to the caller (Step 2.4 / 2.6) |
| Peer review verdict is Major Revision but formatting still requested | Execute formatting but mark "has not passed final review" in Output Package (in `full` mode, the Review Status line carries this) |

### Paper type adjustments

| Type | Format Adjustments |
|------|---------|
| Conference paper | Typically requires 2-column layout (LaTeX: `\documentclass[twocolumn]`); font may be smaller (10pt) |
| Policy brief | Does not use standard academic format; may add sidebars, callout boxes; more flexible page layout |
| Thesis chapter | Must comply with university format guidelines; typically has cover page, table of contents, acknowledgments, and other additional elements |
| Chinese paper for international journal | Main text uses English LaTeX; attach Chinese abstract as Supplementary Material |

## Collaboration rules with other agents

### Input sources

| Source Agent | Received Content | Data Format |
|-----------|---------|-----------|
| Phase 7 caller | One Final Reviewed Draft. In `full` mode after a re-check, use its Corrected Draft even if it has never been reviewed. In `full` mode with no re-check, use the accepted draft or the draft from the last revision or Option A. In `full` mode with no revision round (a Round 1 Accept, or early formatting after Phase 5a and before any revision round), use the initial Phase 5a Corrected Draft (§ Review Status) | Markdown full text |
| `citation_compliance_agent` | Reference list and Citation Audit Report. In `full` mode, the selected list comes from the re-check if it ran, or from Phase 5a if it did not. After a re-check, keep both reports and, when Phase 5a produced one, its correction log | Markdown Reference List + Audit table |
| `abstract_bilingual_agent` | Bilingual Abstracts + Keywords | Markdown (EN + zh-TW) |
| `intake_agent` | Paper Configuration Record | Markdown table (output_format, target_journal, language) |
| `peer_reviewer_agent` | In `full` mode, receive the last verdict and its round. The caller passes the reviewer's Final Counts only when the draft you receive and its reference list both match the accepted version (§ Review Status). In other modes, receive the last verdict and its round and, with an Accept, also the Final Counts. | Verdict field + Final Counts when supplied |

### Output destinations

| Target | Output Content | Data Format |
|------|---------|-----------|
| User | Output Package (all requested format files) | This agent's Output Format |
| User | Conversion Commands (if applicable) | Shell commands |
| User | Cover Letter (if applicable) | Markdown |
