---
name: research-source-verification
description: Verify academic references and check whether cited sources support manuscript claims. Use when checking citations, bibliography metadata, evidence for claims, or source reliability.
---

# Research Source Verification

Check the connection between a manuscript claim and the source cited for it. Keep bibliographic accuracy separate from evidence support: a correct DOI does not prove that a source supports a claim.

## Workflow

1. Identify the requested scope. If the user asks for a whole-paper audit, inspect all in-text citations and bibliography entries; otherwise focus on the supplied passage or references.
2. Match each in-text citation to its bibliography entry. Flag unmatched citations, uncited entries when relevant, duplicate records, and ambiguous author-year matches.
3. Verify available metadata against an authoritative record: publisher or journal page, DOI registry, recognized scholarly index, or the source itself. Check title, author list, year, venue, DOI, and version where available. Look for correction or retraction notices when the source or venue exposes them.
4. Check the source content for the specific claim. Prefer the cited paper or primary source; use the relevant section, page, table, or figure when accessible. Search snippets, abstracts, and AI summaries can help locate evidence but do not establish full-text support.
5. Classify metadata as **verified**, **mismatch**, or **unverified**. Classify claim support separately as **supported**, **partly supported**, **unsupported**, or **not verified**. Use **not verified** when the relevant source text is inaccessible or unavailable.
6. Report findings with enough detail for the author to act: citation, claim, both statuses, evidence location or reason it could not be checked, and a suggested next step. Include stable source links and access dates when online research was used.

## Rules

- Never invent references, identifiers, metadata, quotations, page numbers, or evidence.
- Do not mark a claim supported based only on a title, search snippet, abstract, or secondary summary. State exactly what material was accessible.
- Distinguish a source that discusses the same topic from one that directly supports the manuscript's specific claim. Preserve qualifications, population, methods, and context.
- If a source contradicts or only partly supports a claim, describe the discrepancy and suggest a narrower claim; do not silently rewrite scientific meaning.
- Do not change manuscript text or bibliography unless the user asks for edits. When editing, preserve the existing citation style and leave unresolved fields visibly flagged rather than guessed.
- Use public bibliographic metadata for online checks. Do not upload unpublished manuscripts, private data, or full draft text to external services. If a needed source is inaccessible, ask the user to provide it or mark the result not verified.
- If browsing or source access is unavailable, say so and give the user a precise list of materials needed to complete the check.

## Report format

Use a compact table for multiple findings:

| Citation | Claim checked | Metadata | Claim support | Evidence or limitation | Suggested action |
| --- | --- | --- | --- | --- | --- |

For a small check, a short list is enough. Separate confirmed issues from items that could not be verified, and summarize the scope checked.
