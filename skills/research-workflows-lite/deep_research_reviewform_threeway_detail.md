# Deep Research — Review-Form Note Procedure and Three-Way Scan Format

Detail for `ars/deep-research/WORKFLOW.md`. Open before showing the review-form note or running `three-way-scan`. The note texts themselves are canonical in `ars/shared/references/review_form_note.md` — copy from there verbatim; this file holds the procedure around them.

## Review-form note (#921) — full procedure

The author decides whether to run a systematic review. ARS reminds the author that the choice exists; it does not judge whether a question fits a systematic review, and no review form is ever a default step.

**When to show it.** At the first of these two author actions:

1. The author selects `lit-review` mode (in `deep-research` or `academic-paper`, by slash command or request).
2. The author confirms the research question: in `full` mode, confirming the RQ Brief before Phase 2; in `socratic` mode, confirming the Mentor's closing RQ Brief or RQ Summary. Show it right after that confirmation. An unconfirmed Socratic ending (turn cap, author calls it unfinished, stagnation suggestion to switch to `full`, or a switch to `full`) is not this point; a later confirmation is.

Appearance must not depend on topic, wording, or question kind. Never show it elsewhere, and never show or withhold it because a question looks like an effect question.

**When not to show it.**

- Already answered or skipped in this project or run. With a passport file, check for a `checkpoint_closed` entry with `checkpoint_id: review-form-note` in `python3 scripts/run_ledger.py show --passport-path <passport>` output (in this prompt-only install, check the conversation and any ledger record manually and label it manual); without a passport, check this conversation. Across separate sessions without a passport it may appear again; accepted. If the ledger holds `checkpoint_opened` with no closing entry, the note still awaits its answer: show it again, append no second opening, append the closing after the reply.
- The author already named a review form in their own words or actions: entered `systematic-review` mode, asked for a systematic, scoping, rapid, narrative, or integrative review, or said they want no formal review. Read what the author said, not the question's content.

**How to show it.**

- Verbatim text from `ars/shared/references/review_form_note.md`: English text in English conversations, Traditional Chinese text in Traditional Chinese conversations, English in every other language. No shortening, reordering, paraphrase, additions, recommendation, default, or fit comment before or after.
- Stop and wait for the reply. No literature search, review, or Phase 2 before the author replies.
- The note does not reopen workflow choice; a skip continues the requested mode unchanged.
- If asked which form fits, say the choice is theirs; on request describe forms in more detail without a comparison favouring one for their question.

**After the reply.**

- Skip, or a reply keeping current work: continue in the current mode. Skipping is a decision.
- Systematic review: offer `systematic-review` mode; enter only on the author's confirmation.
- Scoping or rapid review: continue in the current mode; say once that ARS has no separate mode for the form, so its protocol and reporting checklist (PRISMA-ScR for scoping) stay with the author.
- Narrative/integrative review or no formal review: continue in the current mode.
- Passport runs record via `scripts/run_ledger.py append` (manual equivalent in this install): before waiting, a `checkpoint_opened` entry (`checkpoint_id: review-form-note`, `stage`: current stage or mode, `checkpoint_type: SLIM`, `question`: note as shown, `options`: five forms + `skip`), unless already present; after the reply, `checkpoint_closed` with `answer`: form chosen or `skip`, and the author's exact words in `user_words`.
- No path enters `systematic-review` on ARS's initiative. Only the author's explicit choice does.

## Three-way scan — per-paper format

```markdown
## <paper title>
Source: <provider> | Year: <year> | Link: <url>

- WHY: ...
- HOW: ...
- WHAT: ...
  - Method weaknesses: ...
```

After the per-paper entries, add: common WHY, divergent HOW, strongest WHAT, unresolved global gap.

## Method weaknesses (canonical block #916, verbatim)

Canonical source: `ars/shared/references/per_source_method_weaknesses.md` (`scripts/check_method_weaknesses_sync.py` upstream keeps copies byte-identical).

<!-- method-weaknesses:begin -->
**Method weaknesses (per source, #916).** Information only. Nothing here blocks, gates, scores, or asks the scholar a question.

1. **Named design and failure condition.** Name the specific design, measure, sample, or analysis choice, and the condition under which it would distort the result. "Small sample" alone is not enough; "n = 24 from one site, so the site effect cannot be separated from the treatment" is.
2. **Provenance label on every item.** Mark each item `author-acknowledged` or `reader-inferred`. An `author-acknowledged` item carries a locator in one of the v3.7.3 anchor kinds (`quote`, `page`, `section`, `paragraph`). A `reader-inferred` item is an untested inference and says so.
3. **Bounded absence claims.** A statement that the authors do not address X names the sections that were checked (the #548 search-bounded pattern). If those sections cannot be named, do not make the absence claim.
4. **Fixed aspect checklist.** Use the source's paper-type table in `academic-paper-reviewer/references/review_criteria_framework.md` §2 (empirical, theoretical, review / meta-analysis, case study, policy). Mark each criterion in that table `checked: found`, `checked: none found`, or `not checked`. Stop at the end of the table; do not keep adding items until the list feels complete.
5. **No method-level weakness without the text.** When only the abstract or table of contents is available, or the recorded read scope (`/ars-mark-read --scope`) is `abstract_only`, `toc_only`, or `unknown`, write `not assessed (read scope: <scope>)` and no inferred weaknesses. For `sections`, stay within the declared sections.

Do not turn a weakness into an improvement suggestion or research direction; that step stays with the scholar. Keep the entry short:

```
- **Method weaknesses** (<paper type>; read: <what was read>)
  - checked: found: <criterion>, ... | checked: none found: <criterion>, ... | not checked: <criterion>, ...
  - <design choice>; distorts the result when <condition>. [author-acknowledged, <anchor kind>: <locator>] or [reader-inferred]
```

or, when rule 5 applies, `- **Method weaknesses**: not assessed (read scope: <scope>)`.
<!-- method-weaknesses:end -->
