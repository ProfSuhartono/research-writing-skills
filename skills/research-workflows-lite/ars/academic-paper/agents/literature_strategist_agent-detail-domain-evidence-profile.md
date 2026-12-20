# Literature Strategist — Domain Evidence Profile Detail

Open this file before resolving a non-trivial PCR `Domain Evidence Profile` row, applying a profile admit path, or deciding whether a profile advisory fires. The main agent file holds the core contract; this file holds the exact fallback cases, the implied-discipline map, and the admit logic.

Reference: `academic-paper/references/domain_evidence_profiles.md`

## Resolution source

Read the PCR row itself; do not classify the entry path. The profile is a PCR field, not a handoff object, so the general handoff-validation convention never applies to it.

## Graceful-fallback cases (none block — INVARIANT 4)

- **(a) Row absent** → neutral `unknown_user_defined`. **In `full` mode, emit `[NO-PROFILE-NEUTRAL]`** so the neutral default is visible. (Paths that leave the row absent: `plan → full` and true mid-entry, where intake never set it. Resume-from-checkpoint carries whatever the prior intake wrote — present ⇒ that profile applies with no advisory; absent ⇒ neutral + advisory. A `deep-research → academic-paper` handoff is NOT absent — intake set the row.)
- **(b) Row is *exactly* `unknown_user_defined`** (no `(requested: …)` suffix) → neutral. **No `[NO-PROFILE-NEUTRAL]`** — the scholar actively chose/accepted neutral at intake; that tag is only for the absent-row case.
- **(b-reserved) Row is the reserved-fallback display form `unknown_user_defined (requested: <reserved>)`** where `<reserved>` is one of the 5 reserved values (`clinical`, `wet_lab`, `materials_physics`, `legal_case_based`, `education`) → **parse the leading effective token** (`unknown_user_defined`) and screen neutral, **and emit `[PROFILE-RESERVED-FALLBACK]`** — this is a *valid, acknowledged reserved request* that intake correctly fell back to neutral, NOT a malformed row. Do **not** emit `[PROFILE-UNRESOLVED]` here. Resolve by parsing the effective token + the `(requested: …)` parenthetical, not by exact-string equality against the enum.
- **(c) Row is otherwise unresolvable** — a value not in the 4 enum, OR the reserved-fallback form `unknown_user_defined (requested: X)` whose `X` is **not** one of the 5 reserved values (a typo'd / hallucinated reserved), OR a ship-enum effective token carrying a `(requested: …)` suffix (e.g. `cs_ml (requested: clinical)`, which violates the intake request/effective coherence rule) → neutral, **and emit `[PROFILE-UNRESOLVED]`**.
- **(d) Discipline mismatch** (the profile's implied discipline ≠ PCR `Discipline`) → proceed with BOTH signals in their own lanes, **emit `[PROFILE-DISCIPLINE-MISMATCH]`**. This is a warning, not a fallback — admissibility still uses the profile; `Discipline` still drives database selection. Nothing is blocked.

## Profile → implied-discipline map

So "implies a discipline" is deterministic, a string-category comparison — not inference:

| Profile | Implied discipline(s) |
|---|---|
| `cs_ml` | CS / Engineering / Technology |
| `humanities_interpretive` | Humanities |
| `general_social_science` | Social Science **or** Policy (matches either) |
| `unknown_user_defined` | none — neutral default never triggers a mismatch check |

The mismatch advisory fires only when PCR `Discipline` falls **outside** the profile's implied set. `unknown_user_defined` and an absent row never warn.

## Monotonic admit-only resolution (INVARIANT 5)

Every gate edit is *additive*: under a non-neutral profile a gate may **admit an evidence type it would otherwise wrongly exclude**, but it MUST NOT exclude, down-rank, or fail any source the neutral gate currently admits. Combine neutral and profile criteria by **OR (union of admissible)**, never by replacement.

The three **universal gates are never loosened by any profile**: a source must always pass the **relevance** check (abstract addresses the RQ), the **methodology** check (no fatal design flaw), and the **predatory**/fabrication check, regardless of which profile is active. The profile only forgives "not peer-reviewed / is a preprint / is an older canonical text" — never "off-topic, fatally flawed, or predatory".

```
profile = resolve_from_PCR_row()    # 4 enum values; absent/non-enum -> unknown_user_defined (+advisory on non-enum)

# Universal gates apply to EVERY source regardless of profile — the profile can never bypass them:
UNIVERSAL_GATES        = [relevance_to_RQ, methodology_not_fatally_flawed, not_predatory_or_fabricated]
# Only these may be loosened by a non-neutral profile:
PROFILE_LOOSENABLE     = [peer_review_requirement, publication_type, currency_window, provenance_expectation]

def admit(source):
    if not all(g(source) for g in UNIVERSAL_GATES):
        return False                                  # profile NEVER bypasses relevance / methodology / predatory
    if neutral_passes(source, PROFILE_LOOSENABLE):
        return True                                   # never tighten: anything neutral admits stays admitted
    if profile != unknown_user_defined and profile_admits(source, profile, PROFILE_LOOSENABLE):
        return True                                   # only loosen: profile ADDs admit paths on loosenable gates only
    return False
# Under unknown_user_defined, admit() == the full neutral tree exactly.
# A cs_ml preprint that is off-topic, fatally flawed, or predatory is STILL excluded.
```

## Upstream filter relaxation

Under a non-neutral domain evidence profile, the profile's standard evidence types are added to the includable set before screening — the peer-reviewed filter (Step 3 `Filters:` line and the Step 4 Publication type / Date range rows) relaxes to peer-reviewed-equivalent for `cs_ml`; the year-range relaxes for `humanities_interpretive` canonical texts. Never tightened, never dropping anything the neutral filter would have kept (these are upstream hard filters that would otherwise starve the admit paths the screening tree opens downstream). Search-string enrichment under a profile is optional/additive and does NOT change the Step 2 `Discipline`-driven database table.

Under a non-neutral profile, interpret evidence-type fitness and currency using that field's accepted evidence forms. A preprint, archival text, policy document, dataset, or other non-journal source is neither accepted nor rejected by quota; assess whether its provenance and content are fit for the particular claim. The profile never creates a universal count or ratio threshold.
