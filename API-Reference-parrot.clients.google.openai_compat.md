# parrot.clients.google.openai_compat

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-client-google/src/parrot/clients/google/openai_compat.py)

Gemini via Google's OpenAI-compatible endpoint (FEAT-549, spec §3 M3).

Template: ``parrot.clients.amazon.nova.mantle.BedrockMantleClient``. Everything
(completions, tool calling, retry) is inherited from ``OpenAIBaseClient``; this
module resolves the endpoint, key, and Gemini default model.

## Attribute `GEMINI_OPENAI_BASE_URL`

## Class `GeminiOpenAICompatClient`

OpenAI-SDK-shaped client for Gemini models.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `api_key` | `str \| None` | `None` | Explicit key; falls back to ``GEMINI_API_KEY`` then ``GOOGLE_API_KEY`` (navconfig). |
| `base_url` | `str \| None` | `None` | Defaults to :data:`GEMINI_OPENAI_BASE_URL`. |
| `**kwargs` |  | `{}` | Forwarded to ``OpenAIBaseClient`` (``model``, ``temperature``, ``max_tokens`` …). |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `provider_keys` | `tuple[str, ...]` |  |

## Alias `GoogleModel`

Re-exported from [`parrot.clients.google.models.GoogleModel`](API-Reference-parrot.clients.google.models).

## Alias `OpenAIBaseClient`

Re-exported from [`parrot.clients.openai_base.OpenAIBaseClient`](API-Reference-parrot.clients.openai_base).

## Attribute `logger`

## Alias `resolve_model_alias`

Re-exported from [`parrot.clients.google.models.resolve_model_alias`](API-Reference-parrot.clients.google.models).
