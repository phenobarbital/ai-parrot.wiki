# parrot.clients.openrouter.client

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-client-openrouter/src/parrot/clients/openrouter/client.py)

OpenRouter client for AI-Parrot.

Extends OpenAIClient to route requests through OpenRouter's multi-model
API gateway, providing access to 200+ LLM models via a single endpoint.

## Alias `OpenAIBaseClient`

Re-exported from [`parrot.clients.openai_base.OpenAIBaseClient`](API-Reference-parrot.clients.openai_base).

## Class `OpenRouterClient`

Client for OpenRouter's multi-model API gateway.

Extends OpenAIBaseClient (FEAT-438) — the OpenAI-compatible wire
protocol with none of OpenAI-the-provider's defaults — with
OpenRouter-specific features:
- Custom headers (HTTP-Referer, X-Title) for app identification
- Provider routing preferences (fallback, ordering, filtering)
- Cost/usage tracking via generation stats endpoint
- Model listing from OpenRouter's catalog

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `api_key` | `Optional[str]` | `None` | OpenRouter API key. Falls back to OPENROUTER_API_KEY env var. |
| `app_name` | `Optional[str]` | `None` | Application name sent as X-Title header. |
| `site_url` | `Optional[str]` | `None` | Site URL sent as HTTP-Referer header. |
| `provider_preferences` | `Optional[ProviderPreferences]` | `None` | Routing preferences for provider selection. |
| `**kwargs` |  | `{}` | Additional arguments passed to OpenAIClient/AbstractClient. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `client_type` | `str` |  |
| `client_name` | `str` |  |
| `provider_keys` | `tuple[str, ...]` |  |
| `models` | `type[Enum]` |  |

### Method `OpenRouterClient.get_client`

Initialize AsyncOpenAI with OpenRouter base_url and custom headers.

`get_client() -> 'AsyncOpenAI'`

Returns: `'AsyncOpenAI'` — AsyncOpenAI client configured for OpenRouter.

### Method `OpenRouterClient.get_generation_stats`

Fetch cost/usage stats for a specific generation.

Calls OpenRouter's generation endpoint to retrieve token counts,
cost, and provider information for a completed generation.

`get_generation_stats(generation_id: str) -> OpenRouterUsage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `generation_id` | `str` |  | The generation ID returned by OpenRouter. |

Returns: `OpenRouterUsage` — OpenRouterUsage with cost and token information.

Raises:

- `aiohttp.ClientError` — If the HTTP request fails.

### Method `OpenRouterClient.list_models`

List all available models from OpenRouter.

Fetches the model catalog from OpenRouter's API endpoint.

`list_models() -> List[Dict[str, Any]]`

Returns: `List[Dict[str, Any]]` — List of model dicts with id, name, pricing, context_length, etc.

Raises:

- `aiohttp.ClientError` — If the HTTP request fails.

## Alias `OpenRouterModel`

Re-exported from [`parrot.clients.openrouter.models.OpenRouterModel`](API-Reference-parrot.clients.openrouter.models).

## Alias `OpenRouterUsage`

Re-exported from [`parrot.clients.openrouter.models.OpenRouterUsage`](API-Reference-parrot.clients.openrouter.models).

## Alias `ProviderPreferences`

Re-exported from [`parrot.clients.openrouter.models.ProviderPreferences`](API-Reference-parrot.clients.openrouter.models).

## Attribute `logger`
