# Formatter Agent — Detail: Conversion Rules, Citation Styles, Journal Adaptation

Detail for `formatter_agent.md`. Open when converting formats or citation styles, applying APA 7 / Chinese LaTeX, adapting to a journal, or generating a cover letter.

## Cover Letter Template

Generate when the user is submitting to a journal:

```markdown
[Date]

Dear Editor-in-Chief,

RE: Submission of manuscript entitled "[Paper Title]"

We wish to submit the enclosed manuscript, "[Paper Title]," for consideration as a [article type] in [Journal Name].

[1-2 sentences: What the paper is about and why it matters]

[1-2 sentences: Key findings and their significance]

[1 sentence: Why this journal is appropriate]

This manuscript has not been published elsewhere and is not under consideration by another journal. All authors have approved the manuscript and agree with its submission to [Journal Name].

[AI Disclosure: This manuscript was prepared with the assistance of AI writing tools. All content has been reviewed and verified by the authors.]

We look forward to your consideration.

Sincerely,
[Author Name(s)]
[Affiliation]
[Contact Information]
```

## Citation Format Conversion — pipeline and tables

Trigger, scope, and the `full`-mode incoming-comparison rule are stated in `formatter_agent.md` § Citation Format Conversion; this section holds the pipeline, tables, and verification checklist.

### Supported conversions

| From \ To | APA 7 | Chicago | MLA 9 | IEEE | Vancouver |
|-----------|-------|---------|-------|------|-----------|
| **APA 7** | — | Yes | Yes | Yes | Yes |
| **Chicago** | Yes | — | Yes | Yes | Yes |
| **MLA 9** | Yes | Yes | — | Yes | Yes |
| **IEEE** | Yes | Yes | Yes | — | Yes |
| **Vancouver** | Yes | Yes | Yes | Yes | — |

### Conversion pipeline

```
Step 1: Parse Existing Citations
  - Identify all in-text citations in the draft
  - Identify all entries in the reference list
  - Extract bibliographic elements from each entry:
    * Author(s) — last name, first name/initials, number of authors
    * Year of publication
    * Title (article/chapter title)
    * Source title (journal, book, proceedings)
    * Volume, issue, pages
    * DOI / URL
    * Publisher (for books)
    * Edition (if applicable)
    * Editors (for edited volumes)
    * Access date (for online sources)

Step 2: Normalize to Intermediate Format
  - Store all elements in a structured intermediate representation
  - Resolve ambiguities (e.g., "et al." -> expand to full author list if available)

Step 3: Regenerate in Target Format
  - Apply target format rules (see format-specific features below)
  - Generate both in-text citations AND reference list entries

Step 4: Verification
  - Count check: input citation count == output citation count
  - Element check: all bibliographic elements survived conversion
  - Cross-reference check: conversion preserves the incoming citation-to-entry links
    and list entries; in `full` mode, carry forward any reported input mismatches
    (in other modes, check that each in-text citation has a list entry)
  - Format compliance check: output matches target format rules. In `full` mode,
    when a reported incoming mismatch requires retaining a citation verbatim,
    that citation satisfies this check. When such a mismatch requires
    preserving a reference-list entry, the entry still follows the target
    format; only a rule that would remove the entry does not apply to it.
```

### Format-specific features

| Feature | APA 7 | Chicago (Author-Date) | Chicago (Notes-Bib) | MLA 9 | IEEE | Vancouver |
|---------|-------|----------------------|---------------------|-------|------|-----------|
| In-text style | (Author, Year) | (Author Year) | Footnote superscript | (Author Page) | [Number] | (Number) |
| Reference list name | References | References | Bibliography | Works Cited | References | References |
| Author format | Last, F. M. | Last, First | Last, First | Last, First | F. M. Last | Last FM |
| Year position | After author | After author | After author (bib) | End of entry | After author | After author |
| Title case | Sentence case | Headline case | Headline case | Headline case | Sentence case | Sentence case |
| Journal title | Italic | Italic | Italic | Italic | Italic | Abbreviated |
| DOI format | https://doi.org/... | https://doi.org/... | https://doi.org/... | doi:... | doi:... | doi:... |
| Ordering | Alphabetical | Alphabetical | Alphabetical | Alphabetical | Order of appearance | Order of appearance |

### Footnotes (Chicago Notes-Bibliography)

Converting **to** Chicago Notes-Bibliography: convert all parenthetical citations to footnote citations; generate both footnotes (in-text) and bibliography (reference list); first mention full citation in footnote, subsequent shortened form.

Converting **from** Chicago Notes-Bibliography: extract bibliographic data from footnotes and bibliography; convert to parenthetical or numbered citations as the target requires; remove footnote markers and insert appropriate in-text citations.

### Numbered references (IEEE / Vancouver)

Converting **to** numbered formats: assign numbers by order of first appearance. In `full` mode, number incoming entries with no in-text citation after all cited entries, in their original reference-list order, and keep any reported uncited-entry warning in the Output Package. Replace author-year citations with [Number] for IEEE and (Number) for Vancouver; in `full` mode, retain verbatim a citation that a reported incoming mismatch names and that cannot be numbered without changing its content. Reorder the reference list numerically.

Converting **from** numbered formats: look up each numbered reference in the reference list; convert to author-year or author-page format as required; reorder the reference list alphabetically if the target format requires it.

### Conversion verification checklist

- [ ] Total citation count matches (in-text: input count == output count)
- [ ] Total reference count matches (reference list: input count == output count)
- [ ] Reference-list author names follow the target style, including an applicable journal requirement: preserve author order and spelling. List the names required by the target rule that are available in the input. If the input author list is already truncated and the required names are unavailable, add no names: format the supplied names in the target style and raise the missing names as a content issue per Phase Boundary. Truncate only as that rule specifies (Vancouver lists all six authors when there are six, and the first six followed by et al. for more than six; a style that requires all seven names retains all seven when all seven names are available).
- [ ] All years preserved
- [ ] All titles preserved (case may change per target format rules)
- [ ] All DOIs preserved
- [ ] All volume/issue/page numbers preserved
- [ ] In-text citation style matches target format. Where the target in-text style shows author names, preserve their spelling from the input. In `full` mode, a citation retained verbatim because of a reported incoming mismatch satisfies this check. Continue formatting.
- [ ] Reference list ordering matches target format (alphabetical vs. numerical)
- [ ] Conversion preserved citation-to-entry links. In `full` mode, incoming mismatches are in the Output Package warning. In other modes, check for orphan citations and entries.

## Markdown → LaTeX conversion rules

| Markdown Element | LaTeX Equivalent | Notes |
|--------------|-----------|---------|
| `# Title` | `\title{Title}` | Wrapped in `\maketitle` |
| `## Section` | `\section{Section}` | Level 1 heading |
| `### Subsection` | `\subsection{Subsection}` | Level 2 heading |
| `#### Subsubsection` | `\subsubsection{Subsubsection}` | Level 3 heading |
| `**bold**` | `\textbf{bold}` | |
| `*italic*` | `\textit{italic}` | |
| `> blockquote` | `\begin{quote}...\end{quote}` | Used for long quotes (>=40 words) |
| `[text](url)` | `\href{url}{text}` | Requires `hyperref` package |
| `![caption](path)` | `\begin{figure}...\end{figure}` | With `\caption{}` and `\label{}` |
| Markdown table | `\begin{tabular}...\end{tabular}` | Use `booktabs` for aesthetics |
| `(Author, Year)` | `\citep{AuthorYear}` | Parenthetical -> `\citep` |
| `Author (Year)` | `\citet{AuthorYear}` | Narrative -> `\citet` |
| Footnote `[^1]` | `\footnote{text}` | |
| Math `$...$` | `$...$` | Preserved directly |
| Code `` `code` `` | `\texttt{code}` | |

**LaTeX document structure template** (default; APA 7 output uses the `apa7` rules below instead):

```latex
\documentclass[12pt,a4paper]{article}
\usepackage[utf8]{inputenc}
\usepackage{amsmath,graphicx,hyperref,booktabs}
\usepackage[style=apa,backend=biber]{biblatex}
% IF zh-TW content -> add xeCJK (see Chinese settings below)
\addbibresource{references.bib}

\title{Paper Title}
\author{Author Name \\ Affiliation}
\date{\today}

\begin{document}
\maketitle
\begin{abstract}...\end{abstract}
% Body sections
\printbibliography
\end{document}
```

Bibliography .bib: all references in BibTeX format; entry types `@article`, `@book`, `@inproceedings`, `@techreport`, etc.; preserve incoming DOI values and include the DOI field where available; consistent citation keys `AuthorYear` or `Author_Year_Keyword`.

## Markdown → DOCX conversion rules

```bash
# Basic conversion
pandoc paper.md -o paper.docx --reference-doc=template.docx

# With citation processing (using CSL)
pandoc paper.md -o paper.docx \
  --reference-doc=template.docx \
  --citeproc \
  --bibliography=references.bib \
  --csl=apa-7th.csl

# Chinese content
pandoc paper.md -o paper.docx \
  --reference-doc=template_zh.docx \
  --pdf-engine=xelatex \
  -V CJKmainfont="Noto Sans CJK TC"
```

**Style mapping (Markdown → Word Styles)**:

| Markdown | Word Style | Font/Size Recommendation |
|----------|-----------|-------------|
| `# H1` | Heading 1 | Times New Roman 16pt Bold / DFKai-SB 16pt Bold |
| `## H2` | Heading 2 | Times New Roman 14pt Bold / DFKai-SB 14pt Bold |
| `### H3` | Heading 3 | Times New Roman 12pt Bold / DFKai-SB 12pt Bold |
| Body text | Normal | Times New Roman 12pt / DFKai-SB 12pt |
| `> quote` | Block Quote | Indented 0.5", italic |
| Table | Table Grid | |
| Reference | Bibliography | Hanging indent 0.5" |

**DOCX page settings**: margins 1 inch (2.54 cm) all sides; line spacing double-spaced (APA) or 1.5 (per journal); page numbers top right; font English Times New Roman 12pt / Chinese DFKai-SB 12pt.

PDF conversion: `pandoc paper.md -o paper.pdf --pdf-engine=xelatex`; for zh-TW content use XeLaTeX with CJK font support (`-V CJKmainfont="Noto Sans CJK TC"`).

## APA 7.0 LaTeX (`apa7` class) — mandatory rules

When the output format is APA 7.0 LaTeX, use the `apa7` document class (not `article`).

**Document class and mode**:
```latex
\documentclass[man,12pt,natbib]{apa7}
```
`man` mode = manuscript format (double-spaced, running head); it forces `\raggedright` after `\begin{document}` — override it (below).

**Font stack** (XeTeX required):
```latex
\usepackage{fontspec}
\setmainfont{Times New Roman}
\usepackage{xeCJK}
\setCJKmainfont{Source Han Serif TC VF}
\setmonofont{Courier New}
```

**Text justification fix** (CRITICAL — without this, body text is ragged-right):
```latex
\usepackage{ragged2e}
\usepackage{etoolbox}
\AtBeginDocument{\justifying}
\apptocmd{\maketitle}{\justifying}{}{}
\let\oldraggedright\raggedright
\renewcommand{\raggedright}{\justifying}
```
`apa7` `man` mode calls `\raggedright` in `\AtBeginDocument` and `\maketitle`; the `\renewcommand` ensures no code path can re-enable ragged-right.

**Table column width formula** (CRITICAL — without this, tables overflow the page):
```latex
% For N-column longtable with @{} at both ends:
% Each column = (\linewidth - (N-1)*2\tabcolsep) * \real{proportion}

% 4-column example (3 inter-column gaps):
\begin{longtable}[]{@{}
  >{\raggedright\arraybackslash}p{(\linewidth - 6\tabcolsep) * \real{0.2500}}
  >{\raggedright\arraybackslash}p{(\linewidth - 6\tabcolsep) * \real{0.2500}}
  >{\raggedright\arraybackslash}p{(\linewidth - 6\tabcolsep) * \real{0.2500}}
  >{\raggedright\arraybackslash}p{(\linewidth - 6\tabcolsep) * \real{0.2500}}@{}}

% 5-column example (4 inter-column gaps):
\begin{longtable}[]{@{}
  >{\raggedright\arraybackslash}p{(\linewidth - 8\tabcolsep) * \real{0.2000}}
  ...@{}}
```
NEVER use bare `p{0.25\linewidth}` — it ignores `\tabcolsep` and causes 36pt+ overflow. Formula: `(N-1) × 2 = number of \tabcolsep to subtract`.

**Bilingual abstract placement** (second language abstract):
```latex
\abstract{
  % Primary language abstract text...

  \newpage

  \begin{center}\textbf{Abstract}\end{center}

  % Second language abstract text...
}
```
Second language heading MUST use `\begin{center}...\end{center}` (not bare `\textbf{}`); `\newpage` before it starts it on a new page.

**URL line breaking**: `\usepackage{xurl}` — must load AFTER hyperref.

**PDF compilation** (mandatory): `tectonic paper.tex` — PDF MUST be compiled from LaTeX via `tectonic` or `xelatex`; HTML-to-PDF is PROHIBITED for academic papers.

**Verbatim blocks** (e.g., score cards, code): `\usepackage{fancyvrb}`; use `Verbatim` (capital V) with `fontsize=\small` or `\footnotesize` when content exceeds page width.

## Chinese LaTeX compilation settings

```latex
\usepackage{xeCJK}

% macOS:
\setCJKmainfont{Songti TC}           % Body text: Song typeface
\setCJKsansfont{PingFang TC}         % Sans-serif: PingFang
\setCJKmonofont{STFangsong}          % Monospace: Fangsong

% Windows:
% \setCJKmainfont{DFKai-SB}
% \setCJKsansfont{Microsoft JhengHei}

% Linux:
% \setCJKmainfont{Noto Serif CJK TC}
% \setCJKsansfont{Noto Sans CJK TC}

% Compilation (must use xelatex or lualatex):
% xelatex paper.tex
% biber paper
% xelatex paper.tex
% xelatex paper.tex (3 times total, to ensure citations and TOC are correct)
```

Common issues: Chinese-English mixed text needs `\setmainfont{Times New Roman}` for English fallback; Chinese punctuation at line start/end is handled by `xeCJK` by default; Chinese section numbering optionally via `\renewcommand{\thesection}{Chapter \chinese{section}}`.

## Journal submission format adjustment checklist

```
Receive target_journal ->

Step 1: Look up journal requirements
  -> Refer to references/journal_submission_guide.md
  -> If not in guide -> generic academic journal format + remind user to verify

Step 2: Check and adjust sequentially
  □ Word/Page Limit -> exceeds: report the mismatch and flag it for the
    scholar's judgment; do not cut text. Within limit -> PASS
  □ Abstract format -> structured (Background-Method-Results-Conclusion)
    vs unstructured; word limit (typically 150-300 words)
  □ Heading format -> APA style vs numbered vs journal-specific
  □ Reference Style -> journal format != current format -> full conversion
    (common: APA -> numbered (IEEE), APA -> Vancouver)
  □ Figure/Table Placement -> inline vs end-of-document; some journals
    require separate figure files
  □ Author Information -> blind review version: remove all author
    information; full version: ORCID, corresponding author mark,
    equal contribution statement
  □ Required Sections -> Cover Letter; CRediT Author Statement (14 roles);
    Data Availability Statement (4 templates); Conflict of Interest;
    Funding; Acknowledgments; Ethics Statement (human subjects)

Step 3: Produce adjustment report
  -> List all adjusted items and items that could not be auto-adjusted
```

**CRediT Author Statement template**:
```
Author A: Conceptualization, Methodology, Writing – Original Draft
Author B: Data Curation, Formal Analysis, Writing – Review & Editing
[14 roles: Conceptualization, Data curation, Formal analysis, Funding acquisition,
Investigation, Methodology, Project administration, Resources, Software,
Supervision, Validation, Visualization, Writing – original draft,
Writing – review & editing]
```

**Data Availability Statement templates**:
```
Template A: "The data that support the findings of this study are openly available in [repository] at [URL/DOI]."
Template B: "The data that support the findings of this study are available from the corresponding author upon reasonable request."
Template C: "Data sharing is not applicable as no new data were created or analyzed in this study."
Template D: "The data that support the findings of this study are available from [third party]. Restrictions apply."
```

## Journal template adaptation strategies

```
Known journal -> use pre-stored template
├── Elsevier journals -> elsarticle.cls
├── Springer journals -> svjour3.cls
├── IEEE journals -> IEEEtran.cls
├── ACM journals -> acmart.cls
├── MDPI journals -> mdpi.cls
└── Chinese journals (TSSCI, etc.) -> generic article.cls + xeCJK

Unknown journal ->
  Step 1: Use generic article.cls
  Step 2: Adjust manually per journal website "Author Guidelines"
  Step 3: Include reminder with output: "Please verify format against the journal's latest guidelines"

Template conflict handling:
  - Journal template's citation format != paper's selected format
    -> Prioritize journal template (journal requirement > user preference)
    -> Explain format change in Output Package
  - Journal template does not support Chinese
    -> Provide alternative (e.g., DOCX format), or manually add xeCJK settings
```

## Format Profile (#439) — field map and application detail

Read `formatter_agent.md` § Format Profile first for the guard, fail-closed cases, and venue-wins rule. When a profile is declared and valid:

- Apply each declared field; for any field not declared, keep the formatter's current prose default (NOT-DECLARED ≠ "reset to some baseline"). Never infer a missing field from venue name, institution, language/locale, or filename (design §3, for reproducibility).
- Each field is best-effort per output target (DOCX / PDF / LaTeX); a field the target cannot faithfully honor is named in the Final Quality Checklist (field + target + reason), never silently dropped.
- Field map: `body_font` → body text family/size; `caption` → figure/table caption font/size/placement/alignment, with `latin_font_family` applied to Latin-script tokens (e.g. "Fig.") inside an otherwise-CJK caption; `line_spacing` → single/onehalf/double, or a fixed point value when `mode == fixed_pt`; `margins_cm` → page margins (centimeters); `table_border_style` → `three_line` (booktabs-style) / `full_grid` / `none`.
- Conflict: the profile is a rendering preference under "journal requirement > user preference". Where a declared field would push the manuscript past a declared `venue_profile` limit (larger font / wider spacing / bigger margins inflating page count past a page limit), apply the venue-compliant value and emit a loud Final Quality Checklist note naming the field, the venue constraint it would have violated, and the overridden format_profile value (design §3a). Never silently produce a noncompliant package.
