---
name: pdf-visual-qc
description: Visual quality control for PDFs. Use when creating, revising, or reviewing any PDF where rendering and layout matter. Render pages to images and inspect layout, tables, and figures before delivery. This skill is the local amendment to the system documents skill workflow.
category: documents
---

# PDF Visual QC

Adapted 16 December 2026 from the visual-check pattern of the `pdf`
skill in openai/skills (Apache License 2.0 — see LICENSE.txt in this
folder). Written as a custom skill because system skills are read-only:
this skill amends the workflow of
`/opt/muse/skills/documents/SKILL.md` for PDF work. When both apply,
follow the documents skill for format choice, evidence, and delivery,
and follow this skill for the render-and-inspect gate.

Core rule: never judge a PDF by extracted text alone. Render the pages
and look at them.

## When to use

- Before delivering any PDF Friday creates or revises (proposals,
  letters, reports, dashboards exported to PDF, certificates).
- When reviewing a PDF whose layout, tables, figures, or scans affect
  the answer.
- After every meaningful layout change, before the next delivery.

## Workflow

### 1. Render the pages

- `pdftoppm` (Poppler) is installed on this VM. Render at 150 dpi for
  inspection:

  ```bash
  mkdir -p /tmp/pdf-qc/<slug>
  pdftoppm -png -r 150 <input.pdf> /tmp/pdf-qc/<slug>/page
  ```

- For a long document, render all pages but inspect in batches: cover,
  table of contents, every page with a table or figure, and the last
  page. State which pages you inspected.
- Keep intermediate renders in `/tmp/pdf-qc/` and delete them after
  final approval. Keep final PDFs in their project folder under
  `~/workspace/`.

### 2. Inspect each rendered page

Read the page images and check:

- Text: no clipped lines, no overflow past margins, no overlapping
  elements, no black squares or unreadable glyphs, no placeholder
  strings or tool tokens left in the text.
- Tables: columns aligned, headers repeat or stay clear, numbers
  legible, no cell text cut off, totals readable.
- Figures and charts: sharp, labeled, caption present and correct,
  axis labels legible at final size.
- Structure: headings in order, page numbers present and sequential,
  headers and footers correct, section transitions clean, no blank or
  half-empty pages that the design did not intend.
- Facts on the page: names, numbers, dates, and totals match the
  source. Visual QC checks the rendered claim, not only the layout.

### 3. Fix and re-render

- Fix defects in the editable source (never patch the rendered PDF by
  hand when a source exists), rebuild, and re-render the changed
  pages.
- Repeat until the latest inspection shows zero visual or formatting
  defects. Record what you fixed in the delivery note when it matters.

### 4. Text checks stay secondary

- Use text extraction (`pdftotext`, or the documents skill pipelines)
  for wording checks, search, and citations. Do not use extraction to
  judge layout fidelity.
- If rendering is impossible, say plainly what you could not check.

## Generation notes

- Generate PDFs through the documents skill flow (artifact tools and
  the PDF guide) or the project's established pipeline (for example
  fpdf2 in `~/workspace/venvs/fpdf/`). This skill governs the QC gate,
  not the generator choice.
- Keep typography consistent: one body font, clear heading hierarchy,
  steady margins and spacing. Indonesian official documents follow
  their stated format (for example A4, margins 3/3/2/2 cm, Times New
  Roman 12, 1.5 spacing) when the task specifies one.
- Citations and references must be human-readable in the rendered page.

## Delivery gate

Do not deliver the PDF until:

1. The latest render of every inspected page shows zero defects.
2. Headers, footers, and page numbering look correct.
3. Consequential names, numbers, and dates on the pages match the
   source.
4. The editable source is kept next to the PDF for later revisions.

Sharing the PDF beyond the conversation stays the user's decision.
