# Disclosure Mode Protocol

**Status**: v3.2 + #596 venue-intake extension (#108 anchor-specific renderer unchanged; shared intake-integrity gate extended to both tracks)
**Parent skill**: `academic-paper`
**Mode name**: `disclosure`
**Purpose**: Generate either (a) a venue-specific AI-usage disclosure bundle aligned to the policy snapshot recorded by ARS (v3.2 path, default), or (b) a policy-anchor-specific disclosure rendered from the 4-anchor matrix (PRISMA-trAIce / ICMJE / Nature / IEEE) when the author targets a policy anchor rather than a specific journal venue (#108 path). This mode renders AI-use disclosure; it does not certify that the complete submission package satisfies every reporting requirement of the venue.

Executable tables live in detail files (see `## Detail Files`). Open the named file at its phase; do not render from this summary where a detail file holds the operative table.

---

## Two parallel tracks (#108 + v3.2)

The `disclosure` mode dispatches on the author-supplied selector:

| Selector | Track | Lookup source | Output shape |
|---|---|---|---|
| `--venue=<v>` (v3.2, default) | Venue track | `venue_disclosure_policies.md` database (v2, 15 policy targets: ICLR / NeurIPS / Nature / Science / ACL / EMNLP + the #596 medical-publishing set — ICMJE / NEJM / The Lancet / JAMA / BMJ / PLOS / Frontiers / 中华护理杂志社 Chinese Nursing Journals Publishing House / 国际眼科杂志 International Eye Science) | Applicability/status bundle: `REQUIRED`, `ACTION_ONLY`, `NOT_REQUIRED`, or `UNKNOWN`, plus an explicit typed halt status when rendering cannot proceed |
| `--policy-anchor=<a>` (#108) | Anchor track | `policy_anchor_table.md` 4-anchor × 16-field matrix | 4-anchor-conditioned render per `policy_anchor_disclosure_protocol.md` |

The two tracks are **selector-mutually-exclusive by default** — one selector picks one track. Silent precedence between selectors is forbidden by §4.4 #7.

**Conflict resolution (concern #7) — exhaustive cases:**

- **Both supplied, consistent pair** (only currently defined case): `--venue=Nature` (any Nature Portfolio variant string) **and** `--policy-anchor=nature` → both target Nature substantive policy via the shared source `shared/policy_data/nature_policy.md` → **proceed**, routed to the anchor path (Phase 1, step 1c).
- **Both supplied, any other combination** (e.g., `--venue=Nature` + `--policy-anchor=ieee`; `--venue=ICLR` + `--policy-anchor=icmje`; or a Nature-venue spelling that does not match the canonical set with a non-nature anchor) → **reject** with an explicit error citing the policy conflict; require the user to drop one selector.
- **Only one selector** → run that track.
- **Neither selector**, and the pipeline orchestrator does not infer one from upstream context → prompt the user to specify which selector applies. The venue track remains the default for explicit journal submissions; the anchor track applies when targeting policy frameworks (e.g., compliance reporting to ICMJE-adopting journals collectively, or pre-submission alignment to IEEE author guidelines).

Detail: [policy_anchor_disclosure_protocol.md §5](policy_anchor_disclosure_protocol.md).

---

## Why this mode exists

`journal_submission_guide.md` ships two generic examples ("Minimal Disclosure", "Detailed Disclosure") for human adaptation outside this mode — **not a fallback inside it**. They are venue-agnostic: Nature requires Methods placement, ICLR requires paper-body placement acknowledging "LLMs were used as general-purpose writing tools", ACL requires Acknowledgements placement. A venue lookup failure halts (step 1b); for a known venue the protocol bundle supersedes the examples. The v3.2 track closes the venue gap; #108 closes the policy-framework gap (PRISMA-trAIce, ICMJE, Nature Portfolio, IEEE).

---

## Inputs

1. **Paper draft**: current manuscript text (the mode needs to know what the AI actually did in order to describe it accurately).

2. **Selector** (one of):
   - **Target venue/policy target (`--venue=<v>`)**: journal, conference, publisher-wide policy, or umbrella recommendation label (v3.2 path; the option name remains `--venue` for compatibility). If the target is in the database (the 15 targets above), use the cached policy. If not, refuse to guess (step 1b). The user may paste the target's current official policy as evidence for manual review/curation, but pasted prose does not create an executable session policy and the venue-aligned renderer remains halted until aliases, predicates, required facts, and placement channels are curated together. Canonicalize only explicit aliases in `disclosure_mode_protocol-detail-aliases-categories-records.md`; do not silently map a publisher or journal family to one member journal.
   - **Policy anchor (`--policy-anchor=<a>`)**: one of `prisma-trAIce, icmje, nature, ieee` (#108 path). Anchor lookup follows `policy_anchor_disclosure_protocol.md`.

3. **Pipeline signal** (#108 anchor path only): `slr_lineage=true|false` set by the upstream pipeline orchestrator. Required for `--policy-anchor=prisma-trAIce` per §4.3 G2 invariant. Cold-start invocation requires explicit `mode=<value>` parameter; silent fallback to general track is forbidden.

4. **What AI use occurred**: read the commit history / pipeline log (full `academic-pipeline`) and separately ask the author about AI use outside ARS. Intake is the union; a missing log entry never erases an external use. Require author-attested `external_use_inventory_confirmed` (`KNOWN(none)` or `KNOWN(list supplied)`); `UNKNOWN` halts before categorization is finalized even with logs (venue: `UNKNOWN/HALTED/UNRESOLVED_INPUT`; anchor: its intake-pending annotation). Collect the complete Phase 2 category table from `disclosure_mode_protocol-detail-aliases-categories-records.md`; no shorter intake enum. Without a log, confirm every category plus the external inventory.

5. **Venue-required facts** (#596 venue path only): the Phase 2b fields in `disclosure_mode_protocol-detail-venue-fact-ledger.md`, each `KNOWN` / `NOT_APPLICABLE` / `UNKNOWN` with a value/evidence pointer when `KNOWN`. Logs/metadata may prefill, but show each prefilled value to the author for confirmation; never infer a missing fact from prose or invent one. The anchor path keeps its separate contract in `policy_anchor_disclosure_protocol.md`.

---

## Venue-path result envelope

Record `disclosure_outcome` (`REQUIRED` / `ACTION_ONLY` / `NOT_REQUIRED` / `UNKNOWN` — applicability, not execution state), `execution_status` (`READY` / `HALTED`), and for a halt one `halt_reason`: `UNRESOLVED_INPUT`, `PROHIBITED_USE`, `INCOMPATIBLE_FACT`, `CONTRACT_GAP`, `UNCURATED_POLICY`, or `POLICY_SCOPE_GAP`. Unresolved applicability → `UNKNOWN/HALTED/UNRESOLVED_INPUT`. A known prohibited/incompatible fact retains the applicability so far; never relabel it `UNKNOWN`. `REQUIRED` produces blocks only with `READY`. The envelope does not replace the anchor contract; selector conflicts/missing selector are pre-track dispatch errors, not venue outcomes.

---

## Process

### Phase 1: Intake + lookup (selector-aware)

**Step 1a — selector dispatch:**

- Both selectors supplied → check compatibility (Two parallel tracks above). **Consistent pair** — currently only a Nature Portfolio venue + `--policy-anchor=nature`, where "Nature Portfolio venue" includes canonical labels {"Nature", "Nature Portfolio", "Nature (Nature Publishing Group)", "Nature Publishing Group"} and the journal-family prefix `"Nature "` (e.g. "Nature Medicine", "Nature Communications", "Nature Climate Change") → route to **step 1c (anchor path)** so the shared canonical source `shared/policy_data/nature_policy.md` drives rendering; step 1b's venue database (v2) does not need to contain every Nature Portfolio journal. **Conflicting pair** → reject with explicit error.
- `--venue=<v>` only → step 1b (venue path).
- `--policy-anchor=<a>` only → step 1c (anchor path).
- Neither supplied → prompt the user to specify selector.

**Step 1b — venue lookup (v3.2 + #596 venue path):**

- If venue is in the database (v2) → load policy from `venue_disclosure_policies.md`. Resolve the selector through the #596 alias table in `disclosure_mode_protocol-detail-aliases-categories-records.md` first.
- If venue is unknown → return `UNKNOWN/HALTED/UNCURATED_POLICY` and print: "I do not have a curated executable policy for {venue}. You may paste the venue's current official AI policy for manual review, but I cannot render a venue-aligned bundle until its selectors, predicates, required facts, and placement channels are curated together." Do NOT fabricate or infer an executable policy.
- A pasted policy remains session evidence only for human review or a future curated database update; it does **not** enter Phase 2a/2b, produce a checklist, or authorize disclosure rendering. Do NOT auto-persist it — policies drift, and the database needs curation.

**Step 1c — anchor lookup (#108 path):**

- Validate `--policy-anchor=<a>` ∈ `{prisma-trAIce, icmje, nature, ieee}`. Other values → reject with the closed-enum error.
- For `--policy-anchor=prisma-trAIce`: confirm `slr_lineage=true` (pipeline signal) or `mode=systematic-review` (cold-start input) per the G2 invariant track gate. Otherwise refuse with G2 invariant citation.
- Reuse only Phase 2's generic AI-usage category shape, then delegate the anchor-specific decision, input expansion, rendering, and placement contract to `policy_anchor_disclosure_protocol.md`. Do not run venue Phase 2a/2b or venue placement rules on the anchor track.

### Phase 2: Categorize AI usage

Produce a categorized list of how AI was used, marking each category `USED` / `NOT USED` / `UNCERTAIN`. Open `disclosure_mode_protocol-detail-aliases-categories-records.md` for the nine-category table, the #596 per-record contract (`tool × task/run/artifact` with closed `operations[]` / `affected_targets[]` sets), the operation-classification rule, and the `OTHER / UNCLASSIFIED` halt. Do not proceed to Phase 2a (venue) or anchor evaluation with an `UNCERTAIN` category or an unmapped `OTHER / UNCLASSIFIED` use; the anchor track keeps its per-anchor contract after that shared gate.

### Phase 2a: Decide whether the venue requires a disclosure (#596 venue path)

Populate the envelope from confirmed uses, resolving Phase 2a.1 for every triggered record before finalizing. Open `disclosure_mode_protocol-detail-applicability-and-discriminators.md` for the four outcomes, the exemption table, and every triggered discriminator — including the AI-authorship gate, the Frontiers/Chinese-target tool-scope gate, and the two non-blocking advisories (JAMA references; Chinese Nursing AI-labelled citations). A confirmed prohibited use halts with the finding; never render language making it acceptable.

#### Phase 2a.1: Resolve explicit prohibited-use discriminators

Resolve every triggered decision fact in that detail file before Phase 2b; `UNKNOWN` halts, and a known prohibited combination halts with the policy finding.

### Phase 2b: Build the venue-required fact ledger (#596 venue path)

Run only when Phase 2a returns `REQUIRED` + `READY`; a terminal halt never continues. Open `disclosure_mode_protocol-detail-venue-fact-ledger.md` and build the field-level ledger from the target row under rules 1–10; the ledger fails closed before Phase 3. Venue path only; anchor rules are unaffected.

### Phases 3–5: Match, generate, place

Open `disclosure_mode_protocol-detail-rendering-and-placement.md`. Phases 3–4 run only for `REQUIRED` + `READY`; `ACTION_ONLY` proceeds to Phase 5's checklist and `NOT_REQUIRED` emits decision + basis with zero blocks, as that file specifies. It also holds the Phase 3 contract-gap rule, Phase 4 generation rules (including JAMA scientific-study labelling), and Phase 5 placement with its ICMJE-alongside advisory, Frontiers checklist, Lancet caption, Elsevier cover-art checklist, and Chinese Nursing reminder.

---

## Failure cases this mode does NOT cover

- **Venues outside the database**: halt per step 1b; pasted official policy text is manual-review/curation evidence only. The mode does not guess or execute uncurated prose.
- **Policies that have changed since the database snapshot**: the mode records the access date in the placement instructions. Users should verify against the current venue page before submission.
- **Analysis assistance**: if the AI actually ran computations or generated analysis results (not just writing), the renderer evaluates the target's research-use and data-use conditions, then emits any additional location-tailored block the policy requires. It does not assume a Code Availability or Analysis location when the source names a different section or no section.
- **Co-authored AI**: handled by the Phase 2a.1 authorship gate in `disclosure_mode_protocol-detail-applicability-and-discriminators.md`, including the PLOS policy-scope limit recorded there.

---

## References

- `venue_disclosure_policies.md` — policy database (v2: the 6 ML/NLP venues plus 9 medical-publishing policy targets incl. the ICMJE umbrella and the database's first Chinese-language entries; see its Scope line)
- `policy_anchor_table.md` — #108 4-anchor × 16-field matrix (PRISMA-trAIce, ICMJE, Nature, IEEE) for the policy-anchor track
- `policy_anchor_disclosure_protocol.md` — #108 policy-anchor track render protocol (per-anchor flows, G10 7-row precedence table, auto-promotion forbiddance, §4.4 11 concerns resolved paths)
- `journal_submission_guide.md` — existing generic examples for manual adaptation outside disclosure mode (not a runtime fallback)
- `credit_authorship_guide.md` — CRediT authorship best practices
- Lu et al. (2026). Towards end-to-end automation of AI research. *Nature* 651, 914-919 — the ethics statement for Lu 2026 was drafted in compliance with Nature's policy; their methodology is a worked example of what this mode should produce.
- `docs/design/2026-05-14-ai-disclosure-schema-decision.md` — #108 Decision Doc (G1-G10 + §4.3 invariants + §4.4 11 open concerns)
- `docs/design/2026-05-14-ai-disclosure-impl-spec.md` — #108 implementation spec (resolved-paths table)
- ROADMAP_v3.2.md item 6 — design decisions (v1 venue set, unknown-venue halt, education/QA venues deferred to v2)

## Detail Files

- `disclosure_mode_protocol-detail-aliases-categories-records.md` — #596 venue selector alias table; Phase 2 nine-category table; #596 `tool × task/run/artifact` use-record contract with closed `operations[]` / `affected_targets[]` sets and the `OTHER_CONFIRMED` handling. Open with `muse.read` when resolving a `--venue` selector or categorizing AI use in Phase 2.
- `disclosure_mode_protocol-detail-applicability-and-discriminators.md` — Phase 2a applicability decision, the `NOT_REQUIRED` exemption table, and the full Phase 2a.1 prohibited-use discriminator table (Chinese Nursing Journals Publishing House, Frontiers, ICMJE, International Eye Science, JAMA, Nature incl. `NATURE_VENUE_IMAGE_CONTAINMENT`, NEJM, PLOS, The Lancet/Elsevier incl. visual classification), plus the JAMA reference advisory and Chinese Nursing citation advisory. Open with `muse.read` in Phase 2a/2a.1, before finalizing applicability.
- `disclosure_mode_protocol-detail-venue-fact-ledger.md` — Phase 2b per-venue required/conditional fact table (ACL through The Lancet, incl. JAMA scientific-study conditionals and the PLOS placement enum) and ledger rules 1–10. Open with `muse.read` only when Phase 2a returns `REQUIRED` with `execution_status=READY`.
- `disclosure_mode_protocol-detail-rendering-and-placement.md` — Phase 3 mapping/contract-gap rule, Phase 4 generation rules incl. JAMA scientific-study labelling, Phase 5 placement format, ICMJE-alongside advisory, Frontiers action matrix (`619-frontiers-action-matrix`), The Lancet graphical-abstract caption, Elsevier `ACTION_ONLY` cover-art checklist, and Chinese Nursing reminder. Open with `muse.read` for Phases 3–5.
