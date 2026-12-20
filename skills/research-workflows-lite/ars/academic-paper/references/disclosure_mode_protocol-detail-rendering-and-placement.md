# Disclosure Mode — Detail: Rendering and Placement (Phases 3–5)

Detail file for `disclosure_mode_protocol.md`. Open it for Phase 3 matching, Phase 4 text generation (including the JAMA scientific-study labelling rules), and Phase 5 placement, advisories, and checklists (ICMJE-alongside, Frontiers, The Lancet graphical abstract, Elsevier cover art, Chinese Nursing reminder).

## Phase 3: Match categories to the venue's required phrasing

Run Phase 3 and Phase 4 only for a `REQUIRED` result with
`execution_status=READY`. `ACTION_ONLY` skips prose generation and proceeds
directly to Phase 5 with its audit-backed action checklist. `NOT_REQUIRED`
emits the applicability decision and policy basis with zero venue disclosure
blocks. When `NOT_REQUIRED` rests on a confirmed venue exemption rather than an
all-`NOT USED` inventory, continue to Phase 5 only for applicable advisories;
an all-`NOT USED` result terminates after the decision and basis.

The Phase-2a predicates and Phase-2b table are the venue track's executable category-to-field mapping. `venue_disclosure_policies.md` is the evidence layer: it supplies the policy summary, wording elements, prohibited uses, and placement channels. Do not claim that the seven-field policy row itself contains a machine-readable category mapping, and do not infer extra mandatory fields from free prose during rendering. If the evidence row appears to require a field absent from Phase 2b, halt and report a contract gap so the two coordinated surfaces can be updated together. If a category remains UNCERTAIN, a required fact is UNKNOWN, or a required value is INCOMPATIBLE, Phase 3 does not run.

## Phase 4: Generate the disclosure text

Generate a disclosure bundle containing one tailored block per required placement channel, using:
- The venue's preferred voice (first person vs passive, past tense vs present)
- The venue's required phrasing elements (many venues require the phrase "The authors take full responsibility for the content" or equivalent)
- The confirmed tool/service, provider/developer, model, and version values from the ledger, including one identity per tool when more than one tool was used
- The specific categories marked USED

Never hard-code Claude, ChatGPT, or any other product as the current tool. Never
emit square-bracket placeholders. When a version/provider field is policy-required,
an absent value remains `UNKNOWN` and the render halts; when it is genuinely
optional, omit it rather than inventing it. Nature's venue row does not make a
model version mandatory, so an unknown version alone does not halt that venue
render.

For JAMA scientific-study use, label the generated Methods text as the **AI-use
disclosure portion only**. When the corresponding predicates are true, include
the confirmed description of the copyright-holder permission/license for
protected model input and the confirmed publication-rights/permission facts for
included AI-generated content. The permission/license copy itself is a separate
submission-package action: report its confirmed evidence pointer in the audit
bundle, but do not paste the license document into Methods. Put item-specific
image rights in the relevant legend when that is the confirmed channel, and
generate a separately labelled block rather than hiding it in the general
Methods paragraph. Append a scope note directing the author to JAMA's remaining
current study-design and reporting instructions; do not call the output a
complete or submission-ready Methods section.

## Phase 5: Placement instructions

Output includes explicit placement instructions matching the venue's policy for every block:

```
Placement: Methods section (Nature policy, accessed YYYY-MM-DD from
https://www.nature.com/.../policy-url). Include as the final
subsection of Methods, before Data Availability.
```

If the venue requires placement in multiple locations (e.g., Methods + cover letter + Acknowledgements), the mode generates separately labelled, purpose-tailored text for each location rather than one paragraph copied into every channel. A policy phrase such as "at submission" is a timing instruction, not a manuscript location; when the source does not name a section, say that the section is unspecified and direct the author to the submission system/current journal instructions instead of inventing one.

For the ICMJE-member targets in this database (`BMJ`, `JAMA`, `NEJM`, and `The
Lancet`), append a separate **ICMJE-alongside advisory** whenever at least one AI
use is confirmed, including a `NOT_REQUIRED/READY` result based on the selected
venue's exemption. Put it after the selected venue's placement instructions
when those exist, or after the exemption decision and basis when the venue emits
zero blocks. The advisory states that ICMJE calls for AI use to be described in
both the cover letter and the submitted work, with writing assistance in
Acknowledgments and study/data-collection/analysis/figure use in Methods as
applicable. This is an additional author-facing reminder, not a merge,
precedence, or deduplication engine: do not overwrite the selected venue's
channels, do not silently collapse two requirements, and surface any unresolved
conflict for author/editor confirmation. Do not emit this advisory for an
all-`NOT USED` inventory.

For Frontiers, append a clearly labelled **pre-submission action checklist**
after the disclosure placement instructions. This checklist is a separate
action carrier, not a disclosure fact ledger or a new schema. Select actions per
use record from this matrix:

<!-- 619-frontiers-action-matrix:BEGIN -->

| Use record | Factual-accuracy check | Plagiarism-free check | Accuracy-to-data check |
|---|---|---|---|
| Created written content | REQUIRED | REQUIRED | — |
| Edited written content | — | REQUIRED | — |
| Produced non-data visual content | REQUIRED | REQUIRED | — |
| Edited non-data visual content | — | REQUIRED | — |
| Produced figure representing manuscript data | REQUIRED | REQUIRED | REQUIRED |
| Edited figure representing manuscript data | — | REQUIRED | REQUIRED |

<!-- 619-frontiers-action-matrix:END -->

Here `REQUIRED` means display that action for the author to complete before
submission: check factual accuracy for applicable GenAI-created content; check
that GenAI-produced or GenAI-edited written or visual content is plagiarism-free;
and check accuracy to the underlying manuscript data only for a figure that
represents those data. A confirmed true action may be labelled `CONFIRMED`.
An UNKNOWN or false action state is OUTSTANDING and must remain visibly
outstanding; it never becomes a disclosure `UNKNOWN` halt, an incompatible fact,
or a falsely affirmative sentence. If whether a figure represents manuscript
data is unresolved, keep that classification as an outstanding routing action;
do not select or confirm the accuracy-to-data action until the author resolves
the routing fact as true, and do not halt or withhold the otherwise complete
disclosure. AI authorship and editor/reviewer
upload of manuscript content to external GenAI tools remain separate hard
prohibitions and are never represented as checklist actions.

For The Lancet / Elsevier, when Phase 2a.1 confirms the permitted AI-assisted
graphical-abstract path, generate a distinct caption disclosure naming the
illustration tool and place it in the graphical-abstract image caption. Preserve
the confirmed publication-rights/license basis and accuracy/originality checks
in the audit ledger; add attribution to the caption when applicable. Never reuse
the general manuscript-preparation declaration as a substitute for this caption.

For an Elsevier `ACTION_ONLY` cover-art result, emit zero manuscript disclosure
blocks and a labelled pre-submission checklist recording the confirmed editor
permission, publisher permission, whether third-party material is present and
its permissions when applicable, appropriate content-attribution details (or a
confirmed `none_applicable` basis), and the global image responsibility facts. Do not
invent a manuscript section for those actions. When cover art accompanies
another disclosable use, append the same checklist to the normal placement
instructions.

For Chinese Nursing Journals Publishing House, also emit a non-blocking
submission reminder that authors should cooperate with the editorial office in
submitting and archiving AI-assisted text, figures, or code as supplementary
material. Do not invent a first-submission attachment slot or make that
operational cooperation clause a disclosure-rendering field.
