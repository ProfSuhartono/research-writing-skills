# Cross-Model Verification — Models and Setup Detail

Detail for `ars/shared/cross_model_verification.md`. Open when choosing a verifier id, checking a model's validation status or provider-documented call facts, or setting up keys, environment variables, or the Codex citation transport.

## Model status notes

> **GPT-6.2 Astra is provisional (listed 2026-11-18, one day after its 2026-11-17 release).** OpenAI's [model page](https://developers.openai.com/api/docs/models/gpt-6.2-astra) lists Responses API support and the hosted `web_search` tool, so the OpenAI call pattern in the main document is unchanged; the [migration guide](https://developers.openai.com/api/docs/guides/latest-model) says to omit `temperature`, `top_p`, and `top_logprobs`, which the Responses request already omits. OpenAI's [model catalog](https://developers.openai.com/api/docs/models) lists its reasoning effort as `low|medium|high|xhigh|max`, the same set as GPT-6 Astra, and the [reasoning guide](https://developers.openai.com/api/docs/guides/reasoning) states that it rejects `none`; the effort guard applies the GPT-6 Astra row to it. On the ChatGPT-subscription citation transport it passed the entry-gate smoke (`scripts/cross_model_smoke_test_codex.sh`, 2026-11-18, codex-cli 0.170.0: `VERIFIED` with a bound source on the Vaswani et al. fixture), the precondition for a Promotion Bakeoff, not a bakeoff. No API-route smoke is recorded; run `scripts/cross_model_smoke_test.sh` against your key before relying on it there. The recommendation moves to it under the recommendation policy recorded in the GPT-5.6 Sol note below (#783), a lifecycle decision with no measurement claim. ARS has not yet audited the GPT-6.2 system card; the monitoring and evaluation-awareness notes in the main document cite the GPT-6 Astra card. The #1002 part-one held-out audit used `gpt-6-astra` as a judge, and its result does not carry over to `gpt-6.2-astra`; the internal audit scripts that pin `gpt-6-astra` keep it.

> **GPT-6 Astra is provisional (listed 2026-09-05, two days after its 2026-09-03 release; superseded by GPT-6.2 Astra on 2026-11-17).** Its ARS-specific behavior on the first-party API route — the five Promotion Bakeoff measures in the main document — is unvalidated, while its API effort vocabulary is documented (see Reasoning effort in the API-patterns detail file; API support is separate from ARS bakeoff validation). On the ChatGPT-subscription citation transport it passed the entry-gate smoke (`scripts/cross_model_smoke_test_codex.sh`, 2026-09-05, codex-cli 0.153.4: `VERIFIED` with a bound source on the Vaswani et al. fixture) — the precondition for a Promotion Bakeoff, not a bakeoff. Under the recommendation policy recorded in the GPT-5.6 Sol note below (#783) the recommendation moves to the current generation on lifecycle grounds; `validated` still requires the sealed bakeoff, on each transport separately. Two vendor-reported facts shape how ARS treats this verifier (GPT-6 Astra system card, 2026-09-03): provider-side misalignment and misuse monitoring can pause, end, or block a call (see Provider-side monitoring in the main document — never a verdict), and its verbalized evaluation awareness is high (§8.6, §8.8.1 — see the Promotion Bakeoff caveat in the main document).

> **Gemini 4 Argon is provisional (listed 2026-10-16, three days after its 2026-10-13 release).** Google released `gemini-4-argon` on 2026-10-13 ([API changelog](https://ai.google.dev/gemini-api/docs/changelog)) and lists it as a Stable Gemini API model ([model page](https://ai.google.dev/gemini-api/docs/models/gemini-4-argon)); its ARS-specific behavior — the five Promotion Bakeoff measures in the main document — is unvalidated, and no smoke run is recorded (`scripts/cross_model_smoke_test.sh` covers the OpenAI route only). Under the recommendation policy recorded in the GPT-5.6 Sol note below (#783) the Google recommendation moves to the current generation on lifecycle grounds; `gemini-3.1-pro-preview` keeps its validated status and has no announced shutdown date. Provider-documented facts that touch the Gemini call pattern in the main document ([guide](https://ai.google.dev/gemini-api/docs/latest-model)): Search grounding is supported, so the `google_search` tool and the grounding guards are unchanged; `temperature`, `top_p` and `top_k` are ignored; `thinking_level` accepts `low|medium|high` and defaults to `medium`, and ARS does not set it, so the provider default applies; `max_output_tokens` is a hard limit that includes thinking, and the example does not set it; explicit context caching is not supported, and ARS does not use it.

> **GPT-5.6 Sol status (listed 2026-07-11, three days after release; superseded by GPT-6 Astra on 2026-09-03).** Its endpoint support (Responses API), hosted `web_search` tool, and reasoning-effort values are confirmed against OpenAI's model documentation, but its ARS-specific behavior — grounded-search completion rate, citation-mismatch recall, false-disagreement rate, response-shape stability against the jq grounding guards, p95 latency — is unvalidated. **Recommendation policy (2026-08-19):** GPT-5.5 was superseded by the GPT-5.6 family on 2026-07-09, so the recommendation names the current generation rather than a superseded id — a lifecycle decision, not a measurement claim. `validated` is earned only there — and on 2026-08-19 a codex-transport bakeoff run earned it for the **ChatGPT-subscription citation transport**, with a measured superiority case from the counterbalanced gate fleet (fabrication recall 0.90 vs 0.80, p95 latency 25.0 s vs 49.6 s nearest-rank, grounded completion tied, no inferiority on any measure; recall and latency led in all five paired fleets — `audits/bakeoff-gpt-5-6-sol-codex-2026-08-19.md`). On the **first-party API route** `gpt-5.6-sol` stays **provisional** — that run did not exercise the API route's jq grounding guards, and no parity or superiority is claimed there. For the API route, run `scripts/cross_model_smoke_test.sh` against your key before adopting it; users who prefer an API-route-validated id can stay on `gpt-5.5` or `gemini-3.1-pro-preview` (validated = the id-status allowlist in the main document; the API route has no recorded bakeoff run). Two facts that differ from the GPT-5.5 lineup: GPT-5.6 ships **no `-pro` model ID** — premium operation is standard `gpt-5.6-sol` plus `reasoning: {mode: "pro"}` in the request, billed at standard token rates with more model work per request (the old fixed ~6× unit-price split does not carry over); and its reasoning effort accepts `none|low|medium|high|xhigh|max` (GPT-5.5 tops out at `xhigh`), defaulting to `medium` in both standard and pro modes.

### OpenAI-compatible providers (Chat Completions API — UNGROUNDED, opt-in)

| Provider | Example API ID(s) | Endpoint (`ARS_OPENAI_COMPAT_BASE_URL`) | Notes |
|----------|-------------------|------------------------------------------|-------|
| Xiaomi MiMo | `mimo-v2.5-pro` | `https://token-plan-cn.xiaomimimo.com/v1` | Set `ARS_OPENAI_COMPAT_API_KEY` + `ARS_CROSS_MODEL`. Ungrounded: positive verdicts never count as citation agreement. |
| DeepSeek | `deepseek-v4-pro` | `https://api.deepseek.com/v1` | Set `ARS_OPENAI_COMPAT_API_KEY` + `ARS_CROSS_MODEL`. Ungrounded. |
| Any OpenAI-compatible | any non-`gpt-*`/`gemini-*` id | any `/v1/chat/completions` endpoint | Routing is governed solely by `ARS_OPENAI_COMPAT_BASE_URL`; the model id must NOT match a first-party prefix or it takes the grounded first-party route instead. |

> **Compatible providers are ungrounded.** They expose no hosted web-search tool, so there is no grounding evidence behind a verdict. A positive `VERIFIED` is downgraded to `NOT_SEARCHED` and never counts as agreement in citation verification; a `NOT_FOUND`/`MISMATCH` survives as a disagreement. They ARE first-class for Devil's Advocate critique (which needs no grounding) — but a DA finding from any provider is an adversarial hypothesis, not standalone evidence, unless independently sourced.

**Recommended cross-verification pair:** the inherited Claude session model (primary) + a current-generation second-family verifier — Gemini 4 Argon (provisional) or GPT-6.2 Astra (provisional); see the model status notes above. Users who want an allowlist-validated Google id can stay on Gemini 3.1 Pro. Users who want a validated OpenAI id can stay on GPT-5.6 Sol for the ChatGPT-subscription citation transport (validated there by a measured run) or on GPT-5.5 for the API route (validated by the allowlist; no API-route bakeoff is recorded).

> The primary row deliberately names no version: the primary is always the session model, so the row cannot go stale on the next Anthropic release. Verifier IDs stay concrete because they are literal API strings the user must export. (`gpt-5.4` / `gpt-5.4-pro` remain accepted for existing setups.)

Using two non-Anthropic models as primary+verifier is possible but not tested with ARS prompts.


## Setup Guide

### Prerequisites

You need API keys from at least one additional provider. ARS itself runs inside Claude Code, so Claude is always available as the primary model.

### Step 1: Get API Keys

**OpenAI (GPT-6.2 Astra / GPT-6 Astra / GPT-5.6 Sol / GPT-5.5):**
1. Go to [platform.openai.com/api-keys](https://platform.openai.com/api-keys)
2. Create a new API key
3. Copy the key (starts with `sk-`)

**Google (Gemini 4 Argon / Gemini 3.1 Pro):**
1. Go to [aistudio.google.com/apikey](https://aistudio.google.com/apikey)
2. Create a new API key
3. Copy the key (starts with `AIza`)

**OpenAI-compatible providers (MiMo / DeepSeek / self-hosted):**
1. Get an API key from your provider (e.g. [platform.deepseek.com](https://platform.deepseek.com) or the Xiaomi MiMo platform)
2. Note the provider's API root including `/v1` (e.g. `https://api.deepseek.com/v1`)
3. The key goes in `ARS_OPENAI_COMPAT_API_KEY` and the endpoint in `ARS_OPENAI_COMPAT_BASE_URL` — NOT in `OPENAI_API_KEY`/`OPENAI_BASE_URL` (your real OpenAI key is never sent to a third-party endpoint)
4. The compatible model id (`ARS_CROSS_MODEL`) must NOT begin with a `gpt-` or `gemini-` prefix. Any such id is claimed by the first-party grounded route, so a self-hosted compatible model named that way would be routed to the (unavailable) first-party path instead of your compatible endpoint.

### Step 2: Set Environment Variables

Add to your shell profile (`~/.zshrc` or `~/.bashrc`):

```bash
# Cross-model verification for ARS — pick exactly ONE provider tuple.

# --- Option A: OpenAI (first-party, grounded) ---
export OPENAI_API_KEY="<your-openai-api-key>"
# Current OpenAI flagship — provisional pending ARS validation (see Supported Models in the main document;
# run scripts/cross_model_smoke_test.sh against your key before relying on it):
export ARS_CROSS_MODEL="gpt-6.2-astra"
# Previous generation — provisional on every transport:
# export ARS_CROSS_MODEL="gpt-6-astra"
# Previous generation — validated on the ChatGPT-subscription citation transport,
# provisional on this API route:
# export ARS_CROSS_MODEL="gpt-5.6-sol"
# Previous generation, validated (designated API-route bakeoff baseline):
# export ARS_CROSS_MODEL="gpt-5.5"
# Optional: reasoning effort for OpenAI verifier calls (unset = the provider's own
# default for the chosen model). GPT-5.6 accepts none|low|medium|high|xhigh|max;
# GPT-5.5 tops out at xhigh; GPT-6 Astra and GPT-6.2 Astra accept
# low|medium|high|xhigh|max (the contained Codex citation transport rejects
# ultra: it requests delegation).
# export ARS_CROSS_MODEL_REASONING_EFFORT="medium"

# --- Option B: Google Gemini (first-party, grounded) ---
export GOOGLE_AI_API_KEY="<your-google-ai-api-key>"
# Current Google flagship — provisional pending ARS validation (see Supported Models in the main document):
export ARS_CROSS_MODEL="gemini-4-argon"
# Previous generation, validated:
# export ARS_CROSS_MODEL="gemini-3.1-pro-preview"

# --- Option C: OpenAI-compatible provider (MiMo / DeepSeek / self-hosted) — UNGROUNDED ---
# Uses a DEDICATED key; your real OPENAI_API_KEY is never sent to a third-party endpoint.
export ARS_OPENAI_COMPAT_BASE_URL="https://api.deepseek.com/v1"   # API root incl. /v1
export ARS_OPENAI_COMPAT_API_KEY="<your-provider-api-key>"
export ARS_CROSS_MODEL="deepseek-v4-pro"                          # provider id, NOT gpt-*/gemini-*
```

Then reload: `source ~/.zshrc`

### ChatGPT subscription option — citation integrity only

Users already authenticated to Codex with a ChatGPT subscription may select the
contained citation adapter without supplying `OPENAI_API_KEY`. This is not a
general API-key replacement and does not activate any non-citation cross-model
surface. Codex CLI 0.147.0 or newer is required; `codex login status` must return
exactly `Logged in using ChatGPT`. A custom `CODEX_HOME` is honored consistently
by detection and execution.

```bash
# Citation-integrity calls only. General DA/reviewer/judgment calls remain on API transport.
export ARS_CROSS_MODEL_TRANSPORT="codex"
# gpt-6.2-astra: current OpenAI flagship — provisional on this transport (entry-gate
# smoke PASS 2026-11-18 on codex-cli 0.170.0; no bakeoff run yet).
export ARS_CROSS_MODEL="gpt-6.2-astra"
# gpt-6-astra: previous generation — provisional on this transport (entry-gate
# smoke PASS 2026-09-05 on codex-cli 0.153.4; no bakeoff run yet):
# export ARS_CROSS_MODEL="gpt-6-astra"
# gpt-5.6-sol is validated for THIS transport (2026-08-19 codex-transport bakeoff,
# superiority on recall + latency — audits/bakeoff-gpt-5-6-sol-codex-2026-08-19.md):
# export ARS_CROSS_MODEL="gpt-5.6-sol"

python3 scripts/cross_model_codex_transport.py detect
# The producer sends one closed ars-codex-citation-request/1.0 object on stdin:
printf '%s' "$CITATION_REQUEST_JSON" | scripts/cross_model_codex_verify.sh
```

The adapter launches an ephemeral app-server thread from an empty working root,
copies only `auth.json` into a private temporary `CODEX_HOME`, strips credential
environment variables, sets read-only sandboxing with approvals disabled, exposes
no dynamic tools or workspace roots, and disables local execution/file/app/plugin/
skill/browser/agent capabilities. It accepts only the closed request schema and
emits only the closed receipt schema under `shared/contracts/cross_model/`; it
never accepts a path or caller-authored prompt. Authentication detection reports
the mode only—credentials never enter the receipt or diagnostic output.

Grounding authority is the app-server `webSearch.results[]` event, not the model's
text and not a URL echoed from the request. Every positive source receipt binds an
exact canonical HTTPS URL to the search item id, result index, and canonical result
digest. A reference-bound search with no matching work may yield `NOT_FOUND`; a
missing/malformed search, unrelated query, unbound source, multiple final answer,
forbidden tool event, or wrong event shape fails closed to `NOT_SEARCHED`. The
ordinary `codex exec --json` projection is intentionally not used because it does
not preserve the structured standalone-search results needed for that binding.

`scripts/cross_model_smoke_test_codex.sh` is a manual live smoke using public
Vaswani et al. citation metadata. It consumes subscription/model/network capacity,
so CI never invokes it; run it only after consenting to that live call. CI uses a
fake Codex app-server and checked-in event fixtures exclusively.

### Step 3: Verify Setup

In Claude Code, you can test by asking:
```
Check if cross-model verification is available for ARS
```

The system will check for the environment variables and report which models are available.

### Step 4: Enable Per-Session (Optional)

If you don't want cross-model verification running all the time, you can enable it per session:

```bash
# Enable for this session only
export ARS_CROSS_MODEL="gpt-6.2-astra"

# Disable for this session
unset ARS_CROSS_MODEL
```
