# parrot.clients.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/clients/models.py)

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
