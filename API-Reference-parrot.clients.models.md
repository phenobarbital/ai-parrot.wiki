# parrot.clients.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/clients/models.py)

## Alias `AbstractClient`

Re-exported from [`parrot.clients.base.AbstractClient`](API-Reference-parrot.clients.base).

## Class `LLMConfig`

Resolved LLM configuration.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `Optional[str]` | `None` |  |
| `model` | `Optional[str]` | `None` |  |
| `temperature` | `float` | `0.1` |  |
| `top_k` | `int` | `41` |  |
| `top_p` | `float` | `0.9` |  |
| `max_tokens` | `Optional[int]` | `None` |  |
| `client_class` | `Optional[Type[AbstractClient]]` | `None` |  |
| `client_instance` | `Optional[AbstractClient]` | `None` |  |
| `extra` | `Dict[str, Any]` | `dict()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `Optional[str]` | `None` |  |
| `model` | `Optional[str]` | `None` |  |
| `temperature` | `float` | `0.1` |  |
| `top_k` | `int` | `41` |  |
| `top_p` | `float` | `0.9` |  |
| `max_tokens` | `Optional[int]` | `None` |  |
| `client_class` | `Optional[Type[AbstractClient]]` | `None` |  |
| `client_instance` | `Optional[AbstractClient]` | `None` |  |
| `extra` | `Dict[str, Any]` | `field(default_factory=dict)` |  |

## Class `LLMRetryPolicy`

Retry and exponential-backoff settings a client applies to its non-streaming wire call.

``max_attempts`` counts the first attempt. Wait before attempt n+1 is
``min(base_delay * backoff_factor ** (n - 1), max_delay)``, randomized to 50-100% when ``jitter``.
Field names match :class:`~parrot.clients.base.StreamingRetryConfig` so
``AbstractClient._wait_with_backoff`` serves both.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `max_attempts` | `int` |  |  |
| `base_delay` | `float` |  |  |
| `max_delay` | `float` |  |  |
| `backoff_factor` | `float` |  |  |
| `jitter` | `bool` | `True` |  |

## Class `ResiliencePolicy`

What a bot declares about timeout, retry and fallback of its LLM calls. All parts optional.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `timeout` | `Optional[float]` |  |  |
| `retry` | `Optional[LLMRetryPolicy]` | `None` |  |
| `fallback_model` | `Optional[str]` | `None` |  |
| `secondary_llm` | `Any` | `None` |  |
