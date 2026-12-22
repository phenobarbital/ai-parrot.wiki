# parrot.clients.openrouter.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-client-openrouter/src/parrot/clients/openrouter/models.py)

OpenRouter data models for AI-Parrot.

Provides model enums, provider routing preferences, and usage tracking
models for the OpenRouter API integration.

## Class `OpenRouterModel`

Common OpenRouter model identifiers.

These are convenience constants for frequently used models.
Any valid OpenRouter model string can be used directly.

## Class `OpenRouterUsage`

Cost and usage information from OpenRouter generation responses.

Populated from OpenRouter's generation stats endpoint
(GET /api/v1/generation?id={generation_id}).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `generation_id` | `Optional[str]` | `None` | Unique identifier for the generation. |
| `model` | `Optional[str]` | `None` | Model used for the generation. |
| `total_cost` | `Optional[float]` | `None` | Total cost in USD for the generation. |
| `prompt_tokens` | `Optional[int]` | `None` | Number of prompt tokens used. |
| `completion_tokens` | `Optional[int]` | `None` | Number of completion tokens generated. |
| `native_tokens_prompt` | `Optional[int]` | `None` | Native token count for prompt (provider-specific). |
| `native_tokens_completion` | `Optional[int]` | `None` | Native token count for completion (provider-specific). |
| `provider_name` | `Optional[str]` | `None` | Name of the upstream provider that served the request. |

## Class `ProviderPreferences`

OpenRouter provider routing preferences.

Controls how OpenRouter selects upstream providers for model inference.
Serialized and sent as the 'provider' key in extra_body.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `allow_fallbacks` | `bool` | `True` | Allow OpenRouter to fall back to alternative providers. |
| `require_parameters` | `bool` | `False` | Only use providers that support all requested parameters. |
| `data_collection` | `Optional[str]` | `None` | Data collection preference: 'deny' or 'allow'. |
| `order` | `Optional[List[str]]` | `None` | Ordered list of preferred providers, e.g. ['DeepInfra', 'Together']. |
| `ignore` | `Optional[List[str]]` | `None` | List of providers to exclude from routing. |
| `quantizations` | `Optional[List[str]]` | `None` | Allowed quantization levels, e.g. ['bf16', 'fp8']. |
