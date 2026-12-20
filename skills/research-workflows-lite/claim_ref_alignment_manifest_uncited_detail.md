# Claim Reference Alignment Audit — Manifest Diff and Uncited Detector Detail

Detail for `ars/academic-pipeline/agents/claim_ref_alignment_audit_agent.md`. Open when implementing or debugging the manifest set-diff (D6), sentence scoping, or the D4-c uncited-assertion detector. The main agent file states the routing and precedence rules.

## Sentence scope derivation (Step 13 R6)

The main file states the pinned/unpinned scope rule. Its basis: uncited sentences have no claim-level binding, so manifest-scoped MNCs reach them universally (spec §3.5 stream (d) semantics), and the schema's pattern constraint admits no MANIFEST-MISSING sentinel. Legacy callers may pass only `uncited_sentences` and the pipeline falls back to it as the constraint surface — narrower, backwards-compatible. Current callers pass the FULL set as `all_uncited_sentences` and the D4-c output as `uncited_sentences` (`scripts/claim_audit_pipeline.py`).

## Emitted set construction (D6)

The main file defines Intended / Emitted / Supported. Two enforcement facts sit behind those definitions:

- Building `Emitted` from the audited subset alone would mis-classify every unsampled-but-present manifest claim as `INTENDED_NOT_EMITTED` — sampling caps judge invocations, not the membership query.
- SET dedupe is enforced in `_emit_drift` per `scripts/test_claim_audit_pipeline.py::TP13EmittedNotIntendedDedupe` + `::TCO4SamplingPreservesEmittedSet`. `Supported` is sampling-scoped because un-judged citations have no verdict.

## Uncited-assertion detector pseudocode

Matches the production implementation at `scripts/uncited_assertion_detector.py`:

```
def detect_uncited(sentence):
  if any(p in sentence.lower() for p in DEFINITION_PHRASES): return (False, [])
  if RE_REF_MARKER.search(sentence): return (False, [])
  matches = []
  for m in RE_NUMERIC_QUANTIFIER.finditer(sentence):
    if is_bare_number(m) and is_year_or_version_or_section(sentence, m):
      continue
    matches.append((m.start(), m.group(0)))
  for m in WORD_TOKEN_RE.finditer(sentence):
    t = m.group(0).lower()
    if t in QUANTIFIERS_OR_VERBS: matches.append((m.start(), t))
  matches.sort(key=lambda p: p[0])
  trigger_tokens = list(dict.fromkeys(t for _, t in matches))  # doc order, deduped
  return (bool(trigger_tokens), trigger_tokens)
```

## Implementation divergences from the original pseudocode

The implementation diverges from the original 4-line pseudocode in four places, all pinned by `scripts/test_uncited_assertion.py`:

- (a) Bare-number matches go through a year/version/section guard before counting as quantifiers (the unguarded `\b\d+(?:\.\d+)?%?` shape produced false positives on `2026` / `v3.7.3` / `section 3.1.2`).
- (b) `RE_REF_MARKER` is a broad presence probe `<!--\s*ref:[^\s>][^>]*?-->` — it accepts any `<!--ref:...-->` shape whose slug payload begins with a non-whitespace non-`>` character (so hyphenated slugs like `smith-et-al-2026`, digit-leading slugs, and annotations like `<!--ref:slug ok-->` all short-circuit), and rejects HTML comments that use `ref:` as a label rather than a citation marker (e.g. `<!-- ref: $analysis -->`). The v3.7.3 strict validator in `scripts/check_v3_7_3_three_layer_citation.py` polices the precise slug shape; the detector's job here is presence detection, not validation.
- (c) Trigger tokens are returned in left-to-right document order.
- (d) The wrapper `detect_uncited_assertions` scans the optional `adjacent_text` field for a `<!--ref:slug-->` marker via the same condition-2 regex and suppresses the candidate when the surrounding clause carries the citation (Step 9 closure). Callers that do not supply `adjacent_text` keep the original single-sentence behavior. The Step 9 e2e wiring in `scripts/test_e2e_claim_audit.py` exercises both paths.

## Manifest membership vs the #260 experiment carve-out

The main file states both rules. The distinction to hold: "membership does not exempt" keys on *bare presence in `claims[]`*; the carve-out keys on a *different property* — `planned_experiment_ids[]`, i.e. whether the evidence is `experiment_provenance[]` rather than a missing literature citation. A dangling pointer is no better evidenced than an uncited claim: it flags normally, and the pointer also surfaces structurally at EP-INV-2. A flagged registered claim still links back via `manifest_claim_id` + `scoped_manifest_id` (U-INV-4) while its LOW-WARN advisory emits.
