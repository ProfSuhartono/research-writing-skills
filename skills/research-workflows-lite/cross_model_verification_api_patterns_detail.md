# Cross-Model Verification — API Call Patterns Detail

Detail for `ars/shared/cross_model_verification.md`. Open when executing a cross-model call: the full Codex, OpenAI Responses, Gemini, and OpenAI-compatible request blocks, the grounding guards, reasoning-effort rules, and the model-detection script.

## API Call Patterns

Four patterns are documented below. The first is the citation-only Codex subscription adapter; the next two (OpenAI and Gemini) are first-party API routes and share the same contract: enable the provider's hosted web-search tool, and **gate the model's text on proof that a search actually happened** — no grounding evidence (an OpenAI `web_search_call` item / a Gemini `groundingMetadata` block) emits `NOT_SEARCHED` and the text is discarded, so this guard, not the prompt wording, is what prevents a from-memory guess being laundered into `VERIFIED`. Both first-party web-search tools are hosted/server-side: one request, no client-side tool-call round-trip. The fourth (OpenAI-compatible) is ungrounded by construction: it has no web-search tool, so the handler downgrades positive verdicts to `NOT_SEARCHED` and lets rejections through, and a compatible verdict never counts as a grounded agreement. `PROMPT` holds the single-reference verification prompt from Integrity step 3 (integrity detail file) for API routes; the Codex adapter instead accepts its closed request object.

### Codex app-server (ChatGPT subscription; citation integrity only)

When and only when `ARS_CROSS_MODEL_TRANSPORT=codex`, the Stage 2.5 / 4.5
integrity producer constructs one `ars-codex-citation-request/1.0` JSON object
(`codex_citation_request.schema.json`) per selected reference (`request_id`, exact `reference_text`, exact
`citation_context`) and invokes `scripts/cross_model_codex_verify.sh` on stdin.
It validates the one-line response against
`codex_citation_receipt.schema.json` before reading `verdict`, `searched`,
`reason_code`, or bound `sources[]`. Nonzero exit is a transport error; a valid
`NOT_SEARCHED` receipt is an ungrounded result and follows the existing separate
handling. No other agent or checkpoint may consume this adapter.

The runtime drives app-server v2 rather than `codex exec --json`: only the former
retains the structured standalone-search result objects needed for exact source
binding. The minimum-privilege, auth-attestation, event-grammar, and containment
contract is normative in
`docs/design/2026-08-11-630-codex-subscription-citation-transport-spec.md` and
machine-checked by the #630 test suite. The Bash entrypoints use syntax compatible
with macOS Bash 3.2.

### OpenAI (GPT-6.2 Astra / GPT-6 Astra / GPT-5.6 Sol / GPT-5.5 / GPT-5.5 Pro)

Use the **Responses API** (`/v1/responses`) — the hosted `web_search` tool lives there. (Chat Completions does not take `tools: [{type: "web_search"}]`; web search on that endpoint requires the separate `gpt-5-search-api` model, so this example targets Responses to stay model-agnostic across `gpt-6.2-astra` / `gpt-6-astra` / `gpt-5.6-sol` / `gpt-5.5` / `gpt-5.5-pro` / the legacy `gpt-5.4*` ids.)

```bash
# PROMPT holds the Integrity step-3 prompt (integrity detail file). One reference per call.
GUARD=scripts/cross_model_verification
# Per-model effort vocabulary (#823): reject an unsupported explicit value before
# any request leaves; unset stays the provider default.
. "$GUARD/openai_effort_guard.sh"
ars_openai_effort_check "$ARS_CROSS_MODEL" "${ARS_CROSS_MODEL_REASONING_EFFORT:-}" || exit 1

resp="$(curl -sS -w '\n%{http_code}' https://api.openai.com/v1/responses \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --arg model "$ARS_CROSS_MODEL" --arg prompt "$PROMPT" \
        --arg effort "${ARS_CROSS_MODEL_REASONING_EFFORT:-}" '{
    model: $model,
    instructions: "You are a citation-verification assistant. Search the web before every verdict; never answer from memory. If you could not search, respond NOT_SEARCHED.",
    input: $prompt,
    tools: [{type: "web_search"}]
  } + (if $effort == "" then {} else {reasoning: {effort: $effort}} end)')")"

http="${resp##*$'\n'}"; body="${resp%$'\n'*}"
# The grounding guard and source extraction are kept as canonical jq filters under
# scripts/cross_model_verification/ so they are behavior-tested in CI (a from-memory verdict, a
# malformed grounding index, etc.), and a regression in the cases they test fails CI. Reference them via
# `jq -f` rather than inlining, so the doc and the test share one definition ($GUARD above).
if [ "$http" -lt 200 ] || [ "$http" -ge 300 ]; then
  # Transport/API failure (401/429/5xx, or curl's 000 on a network error) — NOT the same as
  # "searched but found nothing". Surface as a transport error so the consumer falls back to
  # single-model (see Graceful Degradation in the main document); never relabel it NOT_SEARCHED, which would
  # hide the HTTP or network error.
  echo "CROSS-MODEL-ERROR: openai_http_$http"
elif ! jq -e -f "$GUARD/openai_has_completed_web_search.jq" <<<"$body" >/dev/null; then
  echo "NOT_SEARCHED: no_web_search_call"           # no completed search the guard can read — discard the text
else
  # A completed web_search_call proves *a* search ran, not that THIS reference's verdict
  # is supported by it. Emit the verdict text together with the url_citation annotations the
  # model attached; Integrity step 5 downgrades a VERIFIED with no citation to NOT_SEARCHED.
  text="$(jq -r -f "$GUARD/openai_text.jq" <<<"$body")"
  cites="$(jq -r -f "$GUARD/openai_sources.jq" <<<"$body")"
  printf '%s\nSOURCES: %s\n' "$text" "${cites:-(none)}"
fi
```

### Google Gemini (Gemini 4 Argon / Gemini 3.1 Pro)

The hosted grounding tool is `google_search` (REST uses snake_case; the JS SDK's `googleSearch` is the same tool). A grounded response carries `candidates[].groundingMetadata`. A 2xx response without it gives no evidence that a search ran, and the guard below treats it as `NOT_SEARCHED`.

```bash
# PROMPT holds the Integrity step-3 prompt (integrity detail file). One reference per call.
resp="$(curl -sS -w '\n%{http_code}' \
  "https://generativelanguage.googleapis.com/v1beta/models/${ARS_CROSS_MODEL}:generateContent?key=$GOOGLE_AI_API_KEY" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --arg prompt "$PROMPT" '{
    contents: [{parts: [{text: $prompt}]}],
    tools: [{google_search: {}}],
    generationConfig: {temperature: 0.1}
  }')")"

http="${resp##*$'\n'}"; body="${resp%$'\n'*}"
# Grounding guard + source extraction are canonical jq filters under scripts/cross_model_verification/
# (same rationale as the OpenAI block: behavior-tested, referenced via `jq -f`). The guard is
# rederived from the source extractor: it passes iff the SAME extraction the source filter performs
# yields at least one non-empty string uri (not trimmed, so a whitespace-only uri counts) AND the
# response reports a search (a non-empty webSearchQueries array; its elements are not checked). So
# guard-pass ⟹ a source is extractable. Only candidates[0] is read, so a source on another
# candidate never counts. Within it, each chunk index is checked on its own: an index that is
# negative, a string, out of range, or fractional, or whose chunk has no non-empty string uri,
# contributes no source, and a support with no indices contributes none. The source condition
# fails only when no index yields a source. See the .jq file headers for the full contract.
GUARD=scripts/cross_model_verification
if [ "$http" -lt 200 ] || [ "$http" -ge 300 ]; then
  # Transport/API failure (401/429/5xx, or curl's 000) — surface as a transport error so the
  # consumer falls back to single-model (see Graceful Degradation in the main document), not NOT_SEARCHED.
  echo "CROSS-MODEL-ERROR: gemini_http_$http"
elif ! jq -e -f "$GUARD/gemini_is_grounded.jq" <<<"$body" >/dev/null; then
  echo "NOT_SEARCHED: no_grounding_support"           # guard could not verify both a search and a linked source — discard
else
  text="$(jq -r '.candidates[0].content.parts[]?.text // empty' <<<"$body")"
  cites="$(jq -r -f "$GUARD/gemini_sources.jq" <<<"$body")"
  printf '%s\nSOURCES: %s\n' "$text" "${cites:-(none)}"
fi
```

> **Sampling parameters:** the OpenAI Responses request omits `temperature`, `top_p`, and `top_logprobs`; GPT-6 Astra does not support them, and OpenAI's GPT-6.2 migration guide says to omit them. Gemini and compatible-provider examples retain their provider-specific parameters; Gemini 4 Argon ignores `temperature`, `top_p` and `top_k` per its provider documentation, so the example's `temperature: 0.1` takes effect only on `gemini-3.1-pro-preview`. Grounding guards, rather than a sampling setting, decide whether a response's search evidence is accepted.

> **Reasoning effort (OpenAI only):** when `ARS_CROSS_MODEL_REASONING_EFFORT` is set, the payload passes it as `reasoning.effort`, making the effort a verification run uses visible and reproducible. When it is **unset, the field is omitted entirely and the provider's own default for the chosen model applies** — defaults differ across the lineup (GPT-5.6 documents `medium`; other ids carry their own), so forcing one value here would silently change behavior for existing setups. Citation lookup is search-bound, not reasoning-bound, so higher efforts mostly buy latency and cost; set the variable deliberately (never silently run at `xhigh`) if a run shows shallow search behavior. Ids without a row in the per-model effort table are passed through unvalidated (the API rejects unknown values): GPT-5.5 accepts up to `xhigh`, GPT-5.6 adds `max`. GPT-6 Astra's API values are `low|medium|high|xhigh|max` per the [official model guide](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6-astra) (`none`/`minimal`/`ultra` are not API values); GPT-6.2 Astra's values are the same five per the [model catalog](https://developers.openai.com/api/docs/models), and it shares that row; the per-model table lives in `scripts/cross_model_verification/openai_effort_guard.sh`, sourced by both the example above and the smoke entrypoint, so an unsupported explicit value fails before any request leaves. **Contained Codex citation transport (#824):** `ultra` is rejected with `REASONING_EFFORT_REQUIRES_DELEGATION` before detection, auth, temporary state, or launch — the codex-cli 0.153.4 schema defines it as the replacement for the deprecated `multiAgentMode` (proactive delegation), outside this single-reference transport's contract; rationale on `ACCEPTED_REASONING_EFFORTS` in `scripts/cross_model_codex_transport.py`. A general Codex research session may still use it.

### OpenAI-Compatible API (MiMo, DeepSeek, self-hosted) — ungrounded

When `CROSS_MODEL_AVAILABLE=openai_compatible`, use the **Chat Completions API** at
`ARS_OPENAI_COMPAT_BASE_URL`, authenticated with the dedicated `ARS_OPENAI_COMPAT_API_KEY`.
These providers expose no hosted web-search tool, so there is **no grounding guard**. The
handler therefore normalizes the verdict by invoking the canonical
`normalize_compat_verdict.py` unit, which emits a single-line JSON object
(`{"status","provider","context"}`): a positive `VERIFIED` is downgraded to `NOT_SEARCHED` (an
ungrounded confirmation can never count as a grounded agreement), while a genuine rejection
(`NOT_FOUND` / `MISMATCH`) passes through as a useful disagreement. The consumer reads `.status`
only; the raw model text is JSON-escaped into `.context` as human-readable context and is
**never** placed in a verdict slot the agreement counter parses — embedded newlines become
literal `\n` inside the string, so a model response cannot inject a second status line. `PROMPT`
holds the Integrity step-3 verification prompt (integrity detail file).

```bash
# ARS_OPENAI_COMPAT_BASE_URL is the API root INCLUDING /v1 (e.g. https://api.deepseek.com/v1).
# Trailing slash is normalized so the endpoint is built exactly once — no double /v1.
endpoint="${ARS_OPENAI_COMPAT_BASE_URL%/}/chat/completions"
GUARD=scripts/cross_model_verification

resp="$(curl -sS -w '\n%{http_code}' "$endpoint" \
  -H "Authorization: Bearer $ARS_OPENAI_COMPAT_API_KEY" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --arg model "$ARS_CROSS_MODEL" --arg prompt "$PROMPT" '{
    model: $model,
    messages: [
      {role: "system", content: "You are a citation-verification assistant. If you did not actually perform an external lookup, respond NOT_SEARCHED. Use NOT_FOUND only if you are confident no such record exists; MISMATCH if a field is wrong; VERIFIED only with a source URL/DOI."},
      {role: "user", content: $prompt}
    ],
    temperature: 0.1
  }')")"

http="${resp##*$'\n'}"; body="${resp%$'\n'*}"
if [ "$http" -lt 200 ] || [ "$http" -ge 300 ]; then
  # Transport/API failure (401/429/5xx, or curl's 000) — distinct from NOT_SEARCHED, so the
  # consumer falls back to single-model (see Graceful Degradation in the main document), never an ungrounded verdict.
  echo "CROSS-MODEL-ERROR: openai_compatible_http_$http"
else
  text="$(jq -r '.choices[0].message.content // empty' <<<"$body")"
  if [ -z "$text" ]; then
    echo "CROSS-MODEL-ERROR: openai_compatible_empty_response"
  else
    # Canonical normalization lives in scripts/cross_model_verification/normalize_compat_verdict.py
    # (behavior-tested in scripts/test_normalize_compat_verdict.py) and is INVOKED here rather than
    # re-implemented in bash — the same canonical-and-referenced pattern the first-party blocks use
    # with `jq -f`. It emits ONE line of JSON: {"status","provider","context"}. The consumer reads
    # .status only; raw model text is JSON-escaped in .context so it can never inject a second
    # status line (the producer/consumer anti-laundering contract holds at the output-format level).
    #   VERIFIED            -> status NOT_SEARCHED  (ungrounded positive can never agree)
    #   NOT_FOUND/MISMATCH  -> status passes through (useful disagreement)
    #   anything else/empty -> status NOT_SEARCHED  (fail closed)
    printf '%s' "$text" | python3 "$GUARD/normalize_compat_verdict.py"
  fi
fi
```

> **No grounding guard for compatible providers.** The grounding guard (an API-level
> `web_search_call` / `groundingMetadata` trace) exists only for first-party OpenAI and
> Gemini. A compatible provider cannot evidence a lookup, so its positive verdicts are
> downgraded to `NOT_SEARCHED` and never count as agreement. Its rejections survive as
> disagreements. The block emits a single-line JSON object (`{"status","provider","context"}`)
> from `normalize_compat_verdict.py`, and the grounded-agreement count is computed solely from
> its `.status` field — never from the raw text, which lives JSON-escaped in `.context`.
> For the OpenAI-compatible block, read the verdict from the JSON `.status` field only
> (e.g. `jq -r .status`); never grep the emitted line or `.context` for a verdict token — the
> raw model text is preserved JSON-escaped in `.context` precisely so it cannot be mistaken for
> a verdict.

### Detecting Available Models

Agents should check at the start of a verification/review session:

```bash
# Check which cross-model APIs are available
# The api transport requires jq: its request builders and grounding guards call
# jq and have no fallback. The codex transport parses JSON in python3 and does
# not need jq.
if [ "${ARS_CROSS_MODEL_TRANSPORT:-api}" = "api" ] && ! command -v jq &>/dev/null; then
  echo "WARNING: jq not installed. Cross-model API calls will fail until jq is installed."
fi

case "${ARS_CROSS_MODEL_TRANSPORT:-api}" in
  codex)
    # Citation-integrity availability only. This does not make any DA/reviewer/
    # judgment transport available. The detector shares auth/model/version logic
    # with the production verifier and honors a custom CODEX_HOME.
    python3 scripts/cross_model_codex_transport.py detect ;;
  api)
if [ -n "$ARS_CROSS_MODEL" ]; then
  # PRECEDENCE: a first-party model id ALWAYS takes the grounded route, even if
  # ARS_OPENAI_COMPAT_BASE_URL is set. This prevents a grounded->ungrounded downgrade. ANY gpt-*
  # id (not just today's gpt-5.5/gpt-5.4) and any gemini-* id route grounded, so a future
  # first-party release keeps the grounded path instead of silently falling through to the
  # ungrounded compatible branch. The compatible path is reachable only for a model id that
  # matches no first-party prefix, and only when its dedicated opt-in env vars are both present.
  # OPENAI_BASE_URL is never read.
  # ID STATUS is a separate axis from routing (#518): routing answers "which provider
  # endpoint", the allowlist answers "is this id known-good". An unlisted gpt-*/gemini-* id
  # still routes grounded (never falls through to the ungrounded compatible branch) but is
  # announced as unlisted so nobody trusts results from a typo'd or made-up id the API has
  # never accepted. Applies to first-party routes only — compatible-route ids are
  # user-declared and carry no allowlist.
  id_status() {
    case " gpt-5.5 gpt-5.5-pro gpt-5.4 gpt-5.4-pro gemini-3.1-pro-preview " in
      *" $1 "*) echo "validated"; return ;;
    esac
    # gpt-5.6-sol: validated for the codex subscription citation transport
    # (2026-08-19 bakeoff); provisional HERE because this allowlist gates the
    # first-party API route, which has no recorded bakeoff run.
    # gpt-6-astra: listed 2026-09-05; provisional on every transport (entry-gate
    # smoke only, no bakeoff run).
    # gpt-6.2-astra: listed 2026-11-18; provisional on every transport (entry-gate
    # smoke on the codex citation transport only, no bakeoff run).
    # gemini-4-argon: listed 2026-10-16; provisional (no smoke or bakeoff run;
    # the smoke script covers the OpenAI route only).
    case " gpt-5.6-sol gpt-6-astra gpt-6.2-astra gemini-4-argon " in
      *" $1 "*) echo "provisional"; return ;;
    esac
    echo "unlisted"
  }
  announce_id_status() {
    status="$(id_status "$ARS_CROSS_MODEL")"
    echo "CROSS_MODEL_ID_STATUS=$status"
    case "$status" in
      provisional)
        case "$ARS_CROSS_MODEL" in
          gemini*) echo "NOTE: $ARS_CROSS_MODEL is provisional — endpoint support confirmed, ARS-specific behavior unvalidated (see Supported Models). No Gemini smoke script ships; verify one known citation through the Gemini block before relying on it." ;;
          *)       echo "NOTE: $ARS_CROSS_MODEL is provisional — endpoint support confirmed, ARS-specific behavior unvalidated (see Supported Models). Run scripts/cross_model_smoke_test.sh before relying on it." ;;
        esac ;;
      unlisted)
        case "$ARS_CROSS_MODEL" in
          gemini*) echo "WARNING: $ARS_CROSS_MODEL matches a first-party prefix and routes grounded, but is NOT a known-good id — the API may reject it. Check the id, and verify one known citation through the Gemini block before trusting results (no Gemini smoke script ships)." ;;
          *)       echo "WARNING: $ARS_CROSS_MODEL matches a first-party prefix and routes grounded, but is NOT a known-good id — the API may reject it. Check the id, or run scripts/cross_model_smoke_test.sh before trusting results." ;;
        esac ;;
    esac
  }
  case "$ARS_CROSS_MODEL" in
    gpt-*)
      if [ -n "$OPENAI_API_KEY" ]; then
        echo "CROSS_MODEL_AVAILABLE=openai"; announce_id_status
      else
        echo "WARNING: ARS_CROSS_MODEL=$ARS_CROSS_MODEL but OPENAI_API_KEY is not set"
      fi ;;
    gemini*)
      if [ -n "$GOOGLE_AI_API_KEY" ]; then
        echo "CROSS_MODEL_AVAILABLE=google"; announce_id_status
      else
        echo "WARNING: ARS_CROSS_MODEL=$ARS_CROSS_MODEL but GOOGLE_AI_API_KEY is not set"
      fi ;;
    *)
      # Unrecognized id: only an explicit, credential-isolated opt-in enables the ungrounded
      # OpenAI-compatible path. Both the base URL AND the dedicated key are required; the
      # standard OPENAI_API_KEY is NEVER sent to a third-party endpoint (credential isolation:
      # Setup Guide in the main document).
      if [ -n "$ARS_OPENAI_COMPAT_BASE_URL" ] && [ -n "$ARS_OPENAI_COMPAT_API_KEY" ]; then
        echo "CROSS_MODEL_AVAILABLE=openai_compatible"
      elif [ -n "$ARS_OPENAI_COMPAT_BASE_URL" ]; then
        echo "WARNING: ARS_OPENAI_COMPAT_BASE_URL is set but ARS_OPENAI_COMPAT_API_KEY is not — refusing to send another provider's key. Set ARS_OPENAI_COMPAT_API_KEY."
        echo "CROSS_MODEL_AVAILABLE=none"
      else
        echo "WARNING: ARS_CROSS_MODEL=$ARS_CROSS_MODEL is not a recognized model. First-party grounded route: any gpt-* id (e.g. gpt-6.2-astra, gpt-6-astra, gpt-5.6-sol, gpt-5.5, gpt-5.5-pro, legacy gpt-5.4*) or gemini-* id (e.g. gemini-4-argon, gemini-3.1-pro-preview). For an OpenAI-compatible provider set ARS_OPENAI_COMPAT_BASE_URL + ARS_OPENAI_COMPAT_API_KEY and use that provider's model id (must not match a gpt-*/gemini-* prefix, or it takes the grounded first-party route instead)."
        echo "CROSS_MODEL_AVAILABLE=none"
      fi ;;
  esac
else
  echo "CROSS_MODEL_AVAILABLE=none"
fi
    ;;
  *)
    echo "CROSS-MODEL-ERROR: invalid ARS_CROSS_MODEL_TRANSPORT selector"
    echo "CROSS_MODEL_AVAILABLE=none"
    ;;
esac
```

If the API route is selected and `ARS_CROSS_MODEL` is set but the corresponding
API key is missing or the model name is unsupported, the agent should warn the
user and proceed with single-model verification. If the citation-only `codex`
route is selected, consume the detector's closed status instead; an invalid
transport selector is a visible configuration error and never falls through to
an API route.
