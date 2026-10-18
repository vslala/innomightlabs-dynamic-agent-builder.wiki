# LLM Model Fallback

| Field | Value |
| --- | --- |
| Status | ✅ Implemented |
| Owner | InnomightLabs Engineering |
| Last reviewed | 2026-10-15 |
| Code | [`api/src/llm/model_fallback.py`](https://github.com/vslala/innomightlabs-dynamic-agent-builder/blob/main/api/src/llm/model_fallback.py) |

## Problem

We store model names: on agents (`agent_model`), Dream settings, smart-suggestion settings, image-reading
settings, marketplace templates and blueprints. Vendors keep shipping models and retiring or gating old ones,
so a stored name can stop working with no change on our side.

On 2026-10-15 every A2A message to one agent failed because the Codex backend answered
`The 'gpt-5.5' model is not supported when using Codex with a ChatGPT account`. Which models work also
depends on the account, not only on deprecation.

## Decision

A stored model is the user's **preference**, not a promise. It is always tried first. When the vendor refuses
that model, the call is retried once on a substitute from the account's live model catalog. Stored data is
never rewritten.

- **What counts as a refusal** is one rule per vendor in `MODEL_REFUSALS`:
  - OpenAI (Codex) and OpenAI API: `model is not supported`, `model_not_found` or `does not exist` in a responses error.
  - Anthropic: `NotFoundError`.
  - Gemini: `ClientError` with code 404.
  - Ollama: `does not have model`.
  - Bedrock has no rule: `BedrockProvider.get_model_id` already maps a missing model onto the live catalog.
  - Any other failure (rate limits, auth, outages) is raised unchanged.
- **The substitute** is the first model in the account's catalog (catalogs come in the vendor's recommended
  order) that is not the refused one and has the required capabilities. Image reading requires
  `image_understanding`.
- **No model stored** means the provider's `default_model` was refused, so that default is skipped too.
- **Memory:** the swap is remembered per provider, account and stored model for an hour
  (`SUBSTITUTE_TTL_SECONDS`), so later calls skip the doomed attempt. After that the preference is tried again,
  which picks up a model the vendor restores.
- **No retry once output has started:** a refusal after any event has streamed is raised, because a retry would
  duplicate partial output.

```mermaid
sequenceDiagram
    participant Caller as Agent turn / Dream / suggestions / vision
    participant Fallback as ModelFallbackProvider
    participant Vendor as Vendor provider
    participant Catalog as Account model catalog
    Caller->>Fallback: stream_response(model = stored preference)
    Fallback->>Vendor: stream with the preference (or a remembered substitute)
    alt vendor accepts
        Vendor-->>Caller: events
    else vendor refuses the model, nothing streamed yet
        Fallback->>Catalog: load models for the account
        Catalog-->>Fallback: models in recommended order
        Fallback->>Fallback: pick the first suitable model, remember it for 1h
        Fallback->>Vendor: stream with the substitute
        Vendor-->>Caller: events
    end
```

## Where it applies

Each call site wraps the provider from `get_llm_provider` with the account's provider settings:

| Call site | File |
| --- | --- |
| Agent turns (chat, widget, A2A, automations) | `api/src/agents/provider_session.py` |
| Dream runs | `api/src/dream/service.py` |
| Smart suggestions | `api/src/smart_suggestions/service.py` |
| Image reading (substitute must read images) | `api/src/vision/analysis.py` |

## Not done yet

- The dashboard does not yet show that an agent is running on a substitute. The swap is logged as a warning:
  `<provider> refused model ... using ... instead`.
- Token usage records the stored model name, not the substitute.
- The hard-coded per-provider defaults remain as the first attempt when no model is stored.

## Adding a provider

Add a `ModelRefusal` entry for how the vendor says a model is unavailable, set `default_model` on the provider
class if it has one, and add cases to `api/tests/test_llm_model_fallback.py`.
