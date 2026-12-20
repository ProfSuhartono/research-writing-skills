# Reviewer Sprint Prompt Source

This index and its six fragment detail files are the editing source for the
prompt text shared by the five reviewer seats and the sprint-contract
synthesizer. They do not provide a runtime include mechanism. The dispatcher
deliberately sends the two reviewer H3 sections from each agent file verbatim,
and the synthesizer receives its agent prompt as a whole. Therefore every
rendered fragment must remain inlined in the corresponding agent file; the
detail files below are editing source only and are never dispatched.

`scripts/check_reviewer_sprint_prompt_sync.py` renders the bounded slots below
and compares every dispatcher-visible section byte-for-byte. It also requires
the slot table to mirror the render configuration and pins that mapping plus
the canonical fragment bytes by SHA-256, so an intentional protocol edit
requires an explicit same-commit re-pin as well as updates to all inline
mirrors. The checker loads fragments by their `reviewer-sprint-canonical`
marker names; in this split layout it must load the six detail files listed
under Detail Files (the full-install checker reads them from this file path,
so porting the split requires updating its fragment loading; the pinned
digest covers the slot section and the fragment bodies, wherever the bodies
are loaded from). Schema, checker, retry, panel-cardinality, and
failure-routing details remain normative in `sprint_contract_protocol.md`;
they are pointer-safe because they are orchestration instructions, not a
reviewer system prompt.

## Bounded reviewer slots

| Agent file | `ROLE` | `PARAPHRASE_LENS` | `REVIEW_BODY_LENS` | Phase 2 template |
|---|---|---|---|---|
| `eic_agent.md` | `eic` | `editorial oversight` | `editorial oversight` | scoring |
| `methodology_reviewer_agent.md` | `methodology` | `methodology rigor` | `methodology rigor` | scoring + receipts + extraction |
| `domain_reviewer_agent.md` | `domain` | `domain accuracy` | `domain accuracy` | scoring |
| `perspective_reviewer_agent.md` | `perspective` | `cross-disciplinary relevance` | `cross-disciplinary perspective` | scoring |
| `devils_advocate_reviewer_agent.md` | `da` | `adversarial challenge` | — | DA-specific |

## Canonical fragments

The marker bodies are literal prompt bytes. Do not wrap them in code fences,
re-indent them, or introduce an unbounded template slot. The six fragments —
`phase1`, `scoring-phase2`, `methodology-receipt`, `methodology-extraction`,
`da-phase2`, and `synth` — each live in their own detail file (see Detail
Files); text outside the markers in those files is documentation, not prompt
bytes. Each detail file states its fragment's render targets and slots.

### Composition

The methodology seat's Phase 2 section is COMPOSED, not free-standing: the
checker splices the `methodology-receipt` fragment into `scoring-phase2`
immediately before the terminal-preflight paragraph and compares the result
byte-for-byte against the agent file (#610). The shared scoring text therefore
exists exactly once; a scoring-phase2 edit propagates to the methodology
mirror through the same splice, and an edit that touches only one side fails
the sync lint. The splice anchor is the terminal-preflight opener line; it
must occur exactly once in `scoring-phase2`, and rewording it is a protocol
edit that requires updating the checker's anchor in the same commit.

The methodology seat additionally carries a free-standing `### Phase 2E —
Numeric extraction (script-adapter dispatch)` section rendered from the
`methodology-extraction` fragment (#610 step 5). It is dispatched only by an
orchestrator that runs the deterministic calculator between Phase 1 and
Phase 2; a dispatcher that does not is unaffected. No other seat carries a
Phase 2E section.

Blocks repeated across `scoring-phase2` and `da-phase2` (the
data-not-instructions rules, the dissent and raw-HTML rules, the #684 criteria
disclosure, the band anchors, and the terminal Phase 2 preflight) are
intentional: each fragment is a standalone dispatched prompt. A change to a
shared rule must be made in both fragments and in every mirror.

## Editing protocol

1. Edit the marker body in the fragment's detail file. Keep the fragment's
   existing bounded slots; a new slot requires a slot-table and
   render-configuration change under step 3.
2. Update every inline mirror named in that detail file.
3. Re-pin the checker's SHA-256 in the same commit and run the checker; the
   byte-for-byte compare must pass. A fragment, slot-table, or splice-anchor
   change without the matching mirror updates and re-pin fails by design.

## Detail Files

- `reviewer_sprint_prompt_source-detail-phase1.md` — canonical `phase1`
  fragment: paper-blind inputs, Contract Paraphrase and Scoring Plan grammar,
  #684 binding commitment, hard prohibitions, terminal Phase 1 preflight.
  Open with `muse.read` when editing the shared Phase 1 prompt.
- `reviewer_sprint_prompt_source-detail-scoring-phase2.md` — canonical
  `scoring-phase2` fragment: paper-visible inputs, data-not-instructions
  rules, Dimension Scores and dissent grammar, pinned finding grammar, #684
  disclosure and constructive findings, Finding Contract, terminal Phase 2
  preflight. Open with `muse.read` when editing the scoring seats' Phase 2
  prompt or the methodology Phase 2 base.
- `reviewer_sprint_prompt_source-detail-methodology-receipt.md` — canonical
  `methodology-receipt` fragment: script-adapter dispatch rule, Arithmetic
  Receipts grammar, four bounded procedures, receipt linkage and preflight.
  Open with `muse.read` when editing the methodology seat's receipt rules.
- `reviewer_sprint_prompt_source-detail-methodology-extraction.md` —
  canonical `methodology-extraction` fragment: transcribe-only rule, Recompute
  Extraction grammar, per-procedure typed lines, extraction preflight. Open
  with `muse.read` when editing the methodology seat's Phase 2E extraction
  call.
- `reviewer_sprint_prompt_source-detail-da-phase2.md` — canonical `da-phase2`
  fragment: DA Dimension Scores, CRITICAL/MAJOR table grammar, unsupported-
  premise rule (#1098), #684 disclosure, Finding Contract, terminal Phase 2
  preflight. Open with `muse.read` when editing the devil's-advocate Phase 2
  prompt.
- `reviewer_sprint_prompt_source-detail-synth.md` — canonical `synth`
  fragment: criteria-binding verification, three-step mechanical synthesis,
  failure-condition vocabulary and quantifiers, decision emission, forbidden
  operations. Open with `muse.read` when editing the synthesizer protocol.
