# parrot.clients.moonshot.client

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-client-moonshot/src/parrot/clients/moonshot/client.py)

Moonshot (Kimi) client for AI-Parrot.

Extends OpenAIBaseClient (FEAT-438) to route requests through Moonshot's
OpenAI-compatible API at https://api.moonshot.ai/v1.

Most completion, streaming, tool-calling, retry, and invoke logic is
inherited from OpenAIBaseClient unchanged. MoonshotClient overrides what
Moonshot requires:

- ``__init__`` resolves ``MOONSHOT_API_KEY`` and sets the Moonshot base URL.
- ``_chat_completion`` strips fixed sampling parameters for K-series models,
  injects thinking-mode ``extra_body`` (``reasoning_effort`` for K3,
  ``thinking`` dict for K2.6, always-on for K2.7-code), translates
  ``max_tokens`` to ``max_completion_tokens``, and injects
  ``prompt_cache_key`` when configured.
- ``ask`` / ``ask_stream`` accept ``thinking`` and ``reasoning_effort``
  keywords and propagate them to ``_chat_completion`` via a context
  variable (NvidiaClient pattern), and post-process the returned
  ``AIMessage``(s) to surface ``reasoning_content`` into
  ``metadata["reasoning_content"]`` (mirroring ``ZaiClient``'s pattern,
  since ``AIMessageFactory.from_openai`` does not extract it).

RESOLVED LIMITATION (FEAT-311 code review follow-up; fixed by FEAT-438
TASK-2298/2300): ``OpenAIClient.ask_stream()``'s Chat-Completions branch and
``OpenAIClient.invoke()`` used to call ``self.client.chat.completions.
create()`` directly, never routing through the overridden
``_chat_completion()`` — so the sanitize/thinking-injection/
``max_completion_tokens``/``prompt_cache_key`` logic never ran for
streaming or invoke, and K-series models (which reject a non-``null``
``temperature``) needed workarounds on both paths. FEAT-438's completion
funnel (``_chat_completion`` is now the single seam every call routes
through) closes this gap: both paths now go through this module's
``_chat_completion`` override, which already strips ``temperature`` (and
the other fixed sampling params) for K-series models — so the former
``ask_stream()`` temperature-neutralization hack and the former
``invoke()`` K-series guard/``ValueError`` are both gone; ``invoke()`` is
no longer overridden at all (inherited from ``OpenAIBaseClient`` unchanged)
and K-series models now work through it instead of raising.

## Alias `AIMessage`

Re-exported from [`parrot.models.AIMessage`](API-Reference-parrot.models).

## Alias `K_SERIES_MODELS`

Re-exported from [`parrot.clients.moonshot.models.K_SERIES_MODELS`](API-Reference-parrot.clients.moonshot.models).

## Class `MoonshotClient`

Client for Moonshot's (Kimi) OpenAI-compatible API.

Routes all requests through ``https://api.moonshot.ai/v1`` and resolves
the API key from the constructor argument or the ``MOONSHOT_API_KEY``
environment variable (via ``navconfig.config``).

All inherited OpenAI-wire machinery — ``ask``, ``ask_stream``,
``invoke``, tool calling, structured output, and retry — works with
minor Moonshot adjustments applied in ``_chat_completion``, which now
covers every one of those paths (FEAT-438's single completion funnel).

K-series models (``kimi-k3``, ``kimi-k2.7-code``,
``kimi-k2.7-code-highspeed``, ``kimi-k2.6``) have fixed sampling
parameters — ``temperature``, ``top_p``, ``n``, ``presence_penalty``,
and ``frequency_penalty`` are stripped from requests targeting them.

Thinking mode is tri-modal:

- ``kimi-k3``: ``reasoning_effort`` (via ``extra_body``).
- ``kimi-k2.6``: ``thinking`` dict (via ``extra_body``).
- ``kimi-k2.7-code`` / ``kimi-k2.7-code-highspeed``: always-on, no
  parameter needed.

Example::

    client = MoonshotClient(model=MoonshotModel.KIMI_K3)
    response = await client.ask(
        "Explain gradient descent.",
        reasoning_effort="max",
    )

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `api_key` | `Optional[str]` | `None` | Moonshot API key. Falls back to ``MOONSHOT_API_KEY`` env var (resolved via ``navconfig.config``). |
| `prompt_cache_key` | `Optional[str]` | `None` | Optional session-based cache key injected into every request body. |
| `**kwargs` |  | `{}` | Additional arguments passed to ``OpenAIBaseClient`` / ``AbstractClient``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `client_type` | `str` |  |
| `client_name` | `str` |  |
| `provider_keys` | `tuple[str, ...]` |  |
| `models` | `type[Enum]` |  |

### Method `MoonshotClient.ask`

Submit a prompt and return the full response.

Identical to ``OpenAIBaseClient.ask`` with additional ``thinking`` and
``reasoning_effort`` shortcuts that inject Moonshot's thinking-mode
parameters into ``extra_body`` for reasoning-capable models.

The flags are forwarded to ``_chat_completion`` via an async context
variable, so the parent's call signature is preserved.

`ask(prompt: str, *, thinking: Optional[Union[bool, Dict[str, Any]]] = None, reasoning_effort: Optional[str] = None, **kwargs) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | User message text. |
| `thinking` | `Optional[Union[bool, Dict[str, Any]]]` | `None` | For ``kimi-k2.6``. ``True``/``False`` shortcut for ``{"type": "enabled"/"disabled"}``, or an explicit dict. |
| `reasoning_effort` | `Optional[str]` | `None` | For ``kimi-k3``. Effort level string (e.g. ``"max"``). |
| `**kwargs` |  | `{}` | All other keyword arguments delegated to ``OpenAIBaseClient.ask`` (e.g. ``model``, ``temperature``, ``system_prompt``, ``session_id``). |

Returns: `AIMessage` — AIMessage with the model response. When the model returned ``reasoning_content``, it is captured in ``metadata["reasoning_content"]`` (see ``_capture_reasoning_content``).

### Method `MoonshotClient.ask_stream`

Submit a prompt and stream response chunks.

Identical to ``OpenAIBaseClient.ask_stream`` with the same
``thinking`` and ``reasoning_effort`` shortcuts as ``ask``.

FEAT-438 TASK-2300: the K-series temperature-neutralization
workaround this method used to carry (see the module-level
"RESOLVED LIMITATION" note) is gone — ``ask_stream()`` now routes
through ``_chat_completion`` (the completion funnel, TASK-2298),
so this module's own ``_chat_completion`` override already strips
``temperature`` for K-series models. The ``thinking``/
``reasoning_effort`` injection and ``max_completion_tokens``/
``prompt_cache_key`` handling in ``_chat_completion`` now apply to
streaming too — previously they did not.

`ask_stream(prompt: str, *, thinking: Optional[Union[bool, Dict[str, Any]]] = None, reasoning_effort: Optional[str] = None, **kwargs) -> AsyncIterator[Union[str, AIMessage]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | User message text. |
| `thinking` | `Optional[Union[bool, Dict[str, Any]]]` | `None` | For ``kimi-k2.6``. ``True``/``False`` shortcut for ``{"type": "enabled"/"disabled"}``, or an explicit dict. |
| `reasoning_effort` | `Optional[str]` | `None` | For ``kimi-k3``. Effort level string (e.g. ``"max"``). |
| `**kwargs` |  | `{}` | All other keyword arguments delegated to ``OpenAIBaseClient.ask_stream`` (e.g. ``model``, ``temperature``, ``system_prompt``, ``session_id``). |

Returns: `AsyncIterator[Union[str, AIMessage]]`

## Alias `MoonshotModel`

Re-exported from [`parrot.clients.moonshot.models.MoonshotModel`](API-Reference-parrot.clients.moonshot.models).

## Alias `OpenAIBaseClient`

Re-exported from [`parrot.clients.openai_base.OpenAIBaseClient`](API-Reference-parrot.clients.openai_base).

## Alias `REASONING_EFFORT_MODELS`

Re-exported from [`parrot.clients.moonshot.models.REASONING_EFFORT_MODELS`](API-Reference-parrot.clients.moonshot.models).

## Alias `THINKING_DICT_MODELS`

Re-exported from [`parrot.clients.moonshot.models.THINKING_DICT_MODELS`](API-Reference-parrot.clients.moonshot.models).
