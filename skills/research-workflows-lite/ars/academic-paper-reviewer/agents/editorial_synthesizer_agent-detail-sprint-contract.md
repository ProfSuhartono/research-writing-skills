# Editorial Synthesizer — Sprint Contract Detail

Detail for `editorial_synthesizer_agent.md`. Open with `muse.read` when running under a v3.6.2 sprint contract (Step 2 expression evaluation), or when the phase-boundary enforcement layer matters.

## Enforcement detail (v3.9.2)

The phase boundary is a prompt-level fence plus an advisory verifier (`scripts/check_pipeline_integrity.py`). Since the #134 rescope (PR #294), a PreToolUse write-scope guard enforces the WRITE clause only when this role runs as a separately dispatched subagent of its own agent type in an install that wires the hook (the plugin install); when it runs inline in the main session (the default for most roles) or no hook runs, the fence in the main file is the enforcement layer.

Canonical inline-prompt source: `../references/reviewer_sprint_prompt_source.md`. This whole-file-dispatched protocol stays inline and is byte-sync-linted; the pointer is not a runtime include.

## Step 2 — failure-condition expression vocabulary

Parse each `failure_conditions[]` entry's `expression` against this closed vocabulary (including `AND` conjunctions):

1. `any <priority> dimension scores '<score>'`
2. `any dimension with priority=<priority> scores '<score>'`
3. `any <priority>-priority dimension scores '<score>'`
4. `two or more <priority> dimensions score '<score>' or worse`
5. `two or more dimensions with priority=<priority> score '<score>' or worse`
6. `every <priority> dimension scores '<score>'`
7. `<Dn> scores '<score>'`
8. `any <priority> dimension has a fatal block`
9. `<Dn> has a fatal block`
10. `any dimension scores '<score>' or worse`
11. `<Dn> scores '<score>' or worse`
12. `every dimension scores '<score>'`

Fatal scope is valid only for mandatory dimensions. An unrecognised expression → emit `[EXPRESSION-UNRECOGNISED: condition_id=<F>, expression=<...>]` and abort. Never guess a meaning outside this vocabulary.

## Step 2 — two-stage quantifier mechanics

For each dimension selected by an atom, apply `cross_reviewer_quantifier` to that dimension's assessed eligible seats:

- `any` means ≥1 seat satisfies the atom.
- `all` means every assessed eligible seat satisfies it.
- `majority` means `⌊n/2⌋+1` seats for n≥3, both seats for n=2, and the owner seat itself for n=1.

Then apply the expression's dimension quantifier (`any`, `two or more`, or `every`) to those per-dimension booleans. Patterns 1–5 use this two-stage meaning, not the retired v1 per-seat multi-dimension predicate.
