# Academic Paper Reviewer — Detail: Advisory Attachments and Author Letter

Open before writing the Editorial Decision Letter's attachments or the author letter. Paths: this file sits beside `WORKFLOW.md` in `ars/academic-paper-reviewer/`; `scripts/…` names the upstream helper scripts. This install is prompt-only and ships no upstream scripts: where a step names a script, do the equivalent check by hand, label it manual, or use the section's did-not-run line. Never claim a script ran when it did not.

## Attachment order and isolation (all three checks)

The dispatching session appends three advisory attachments to the Editorial Decision Letter after synthesis, in this order: suggested-reference check (#1001), reviewer claim check (#1002), acronym check (#849) last. Each attachment is script output (or its manual equivalent), not a reviewer finding:

- No call that writes this round's decision, roadmap, or Editorial Decision Letter sees any attachment report.
- The author letter (#1078), written after the package is complete, names the attachments only in its appendix.
- Later readers of the package or the author letter take nothing from them: no weakness, consensus item, revision, or roadmap entry comes from an attachment, and no attachment asks for a reply.
- A re-review reads the attachments as `references/re_review_mode_protocol.md` input 7 says.

## Acronym check attachment (#849)

Added as the letter's last write: after `scripts/check_panel_synthesis.py` exits 0 (`references/sprint_contract_protocol.md` §8.1) and after any #518 cross-model decision check has added its line or divergence subsection (Step 4b of `agents/editorial_synthesizer_agent.md`). The session runs `python3 scripts/check_acronyms.py --input <manuscript file> --lang <en|zh-TW>` on the reviewed manuscript, in the user's language, and appends the printed report unchanged under `## Attachment: Acronym Check (advisory, #849)`. With no manuscript file, or when the check cannot run, the section is one line saying the acronym check did not run. Manual equivalent: list acronyms used before first expansion, expanded inconsistently, or never expanded, with locations.

## Suggested-reference check attachment (#1001)

Added after `scripts/check_panel_synthesis.py` exits 0 and after any #518 cross-model decision check has written to the letter, before the acronym check. The session saves the Phase 2 reports of Reviewer 2 and Reviewer 3 unchanged to files and runs `python3 scripts/verify_panel_recommendations.py --report R2=<R2 report file> --report R3=<R3 report file> --lang <en|zh-TW>` in the user's language, with one `--report` for each of those seats that ran, and appends the printed report unchanged under `## Attachment: Suggested-Reference Check (advisory, #1001)`. The script reads each seat's `yaml suggested-references` block and looks each work up in the four bibliographic indexes of the citation gate, sending only the suggested titles and identifiers (`docs/DATA_FLOWS.md`). When neither seat ran, or the check cannot run, the section is one line saying the suggested-reference check did not run. Manual equivalent: verify each suggested reference against a bibliographic index or publisher page, sending only titles and identifiers. A suggestion the report cannot find stays in the reviewer's report and in the roadmap as the reviewer wrote it; the author reads the attachment before acting on it.

## Reviewer claim check attachment (#1002)

Added after the suggested-reference check and before the acronym check. The session saves the five Phase 2 reports unchanged to files and runs `python3 scripts/audit_panel_claims.py prompt --manuscript <manuscript file> --report eic=<file> --report methodology=<file> --report domain=<file> --report perspective=<file> --report da=<file> --out-dir <work dir>`, with one `--report` for each seat that ran. It sends the written `prompt.md` unchanged to one subagent of the session model with no tools, saves the reply to a file, runs `python3 scripts/audit_panel_claims.py render --manuscript <manuscript file> --out-dir <work dir> --reply <reply file> --lang <en|zh-TW>` in the user's language, and appends the printed report unchanged under `## Attachment: Reviewer Claim Check (advisory, #1002)`.

- The prompt leaves out which seat wrote each finding and orders the findings by hash; a finding's own words can still show its seat.
- The report lists a finding the judge marked as contradicted only when the judge's quote passes the script's check against the manuscript. The check reads only the quote's words, not its location or whether it contradicts the finding.
- When `ARS_PANEL_CLAIM_CHECK=0`, the section is one line saying the reviewer claim check is turned off. With no manuscript file, or when the subagent or script cannot complete, the section is one line saying the reviewer claim check did not run.
- The author decides what to do with a contradicted finding.

Manual equivalent: for each seat finding that asserts manuscript content, locate the supporting or contradicting manuscript passage and list only contradictions backed by an exact quote.

## Author letter (#1078)

The Editorial Decision Package is written for the checker and later stages; its machine lines and ids are hard for an author to read. After a `full` review's package is complete, with the acronym check attachment as its last write, the dispatching session writes a separate author letter from the finished package, the Phase 0 Coverage section, and the Phase 2 reports (for strengths and questions only), following `templates/author_letter_template.md`:

- Contents: the decision and its main reasons, strengths, every required and suggested change with its location, questions for the authors, and an appendix with how the review was run, its limits, the reviewer summaries, the advisory checks, and an item map from the letter's numbers to the roadmap's transport refs.
- The whole letter is in the user's language, headings included; a quotation of the manuscript keeps the manuscript's language.
- The letter holds no machine line or internal id; transport refs appear only in the appendix's item map.
- The letter changes nothing in the package and adds no finding, drops none, and ranks none. It reads the package's advisory attachments only to name their results in the appendix; nothing in the body comes from them.
- The session shows the author letter first and the package after it.
- `scripts/check_panel_synthesis.py`, re-review, the revision coach, and `academic-pipeline` read the package; none of them reads the author letter.

### Letter check

The session saves the letter and the package to files and runs `python3 scripts/check_author_letter.py --letter <letter file> --package <package file> --manuscript <manuscript file>`. The script fails:

- a quotation that is not in the manuscript;
- a machine line or internal id anywhere in the letter (a bare `R1` or `S1` is not searched for, because a location such as "Table S1" has the same form);
- an item map — the appendix's last level-3 subsection — that does not list each roadmap row once. It does not compare the item map's numbers with the body's numbered changes.

Quotation matching uses the reviewer claim check's (#1002) match: NFC, case folded, each whitespace run one space, double quotation marks `"` `“` `”` removed, `‘` `’` read as `'`, `「」` and `『』` and every other mark kept, whole words not checked. It reads only `“…”`, `"…"`, `‘…’`, `「…」`, and `『…』`; an unpaired or empty mark can pair with the wrong mark and leave the words after it unchecked. A line break between two CJK characters, in the letter or the manuscript file, becomes a space, so a true quotation across one is reported as not found. The script's docstring lists these limits. It reads the letter's last level-2 heading as the appendix, in any language.

When the script reports a problem, the session corrects the letter (a failed quotation becomes a paraphrase without quotation marks) and runs it once more. When the second run still reports a problem, the letter carries one line under its title, in the user's language, that names each kind of problem left, says that the decision package is the record, and repeats no quotation or id (template Rule 8).

- With no manuscript file, the session writes in the letter's Limits part that the quotation check did not run, and runs the script without `--manuscript`.
- When the script exits 2 because it cannot read the manuscript file, the session adds that line to the Limits part, saves the letter again, and runs the script without `--manuscript`, with the same one correction when that run reports a problem.
- When the script cannot run at all, the letter carries one line under its title, in the user's language, that says the letter check did not run and that the decision package is the record.

Manual equivalent: verify every quotation against the manuscript text, scan for machine lines and internal ids, and confirm the item map lists each roadmap row exactly once; apply the same one-correction and disclosure rules.
