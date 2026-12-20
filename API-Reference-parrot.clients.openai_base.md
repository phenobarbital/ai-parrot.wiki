# parrot.clients.openai_base

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/clients/openai_base.py)

OpenAI-compatible wire protocol base client.

``OpenAIBaseClient`` carries the OpenAI chat-completions wire protocol
(request/response shaping, tool-calling loop, streaming, structured output)
with **no** OpenAI-the-provider defaults. It declares no model attribute
values — ``_default_model``/``_fallback_model``/``_lightweight_model`` stay
``None`` (inherited from :class:`~parrot.clients.base.AbstractClient`) so the
invoke chain falls back to ``self.model`` instead of silently sending an
OpenAI-only model id to a non-OpenAI endpoint.

This module MUST NOT contain any OpenAI-specific model-id literal — that is
OpenAI-the-provider knowledge and belongs exclusively in
:mod:`parrot.clients.openai`.

See ``sdd/specs/openai-compatible-clients.spec.md`` (FEAT-438) §3 Module 1.

## Alias `AIMessage`

Re-exported from [`parrot.models.AIMessage`](API-Reference-parrot.models).

## Alias `AIMessageFactory`

Re-exported from [`parrot.models.AIMessageFactory`](API-Reference-parrot.models).

## Alias `AbstractClient`

Re-exported from [`parrot.clients.base.AbstractClient`](API-Reference-parrot.clients.base).

## Alias `BudgetAccountingError`

Re-exported from [`parrot.core.exceptions.BudgetAccountingError`](API-Reference-parrot.core.exceptions).

## Alias `BudgetError`

Re-exported from [`parrot.core.exceptions.BudgetError`](API-Reference-parrot.core.exceptions).

## Alias `BudgetExhausted`

Re-exported from [`parrot.core.exceptions.BudgetExhausted`](API-Reference-parrot.core.exceptions).

## Alias `CompletionUsage`

Re-exported from [`parrot.models.CompletionUsage`](API-Reference-parrot.models).

## Alias `HistoryMessage`

Re-exported from [`parrot.memory.render.HistoryMessage`](API-Reference-parrot.memory.render).

## Alias `InvokeError`

Re-exported from [`parrot.exceptions.InvokeError`](API-Reference-parrot.exceptions).

## Alias `InvokeResult`

Re-exported from [`parrot.models.responses.InvokeResult`](API-Reference-parrot.models.responses).

## Class `OpenAIBaseClient`

OpenAI-compatible wire protocol; carries NO OpenAI-provider defaults.

Subclasses that speak the OpenAI chat-completions wire protocol under a
provider-specific label (Bedrock Mantle, OpenRouter, Moonshot, Nvidia,
LocalLLM/vLLM, and — in Phase 2 — Groq/Zai via their native SDKs) should
inherit from this class instead of :class:`~parrot.clients.openai.OpenAIClient`
directly, so they never inherit OpenAI-the-provider defaults (OpenAI-only
model ids, Responses-API routing, Sora, etc.).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `api_key` | `str \| None` | `None` | Bearer token for the target endpoint. Providers supply their own environment-variable default in their own ``__init__`` — this base does not read any env var. |
| `base_url` | `str \| None` | `None` | Base URL of the OpenAI-compatible endpoint. Providers supply their own default in their own ``__init__``. |
| `**kwargs` |  | `{}` | Forwarded to :class:`~parrot.clients.base.AbstractClient`. May include ``model`` (normalized via :meth:`_normalize_model` before being forwarded) and ``timeout`` (SDK request timeout, defaulting to this class's :attr:`_default_timeout`, which subclasses raise for slower endpoints). ``max_iterations`` overrides the subclass default when it is not ``None``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `supports_enforced_request_tools` | `bool` |  |
| `max_iterations` | `int \| None` |  |
| `tool_format` | `ToolFormat` |  |
| `budget_adapter_factory` | `Callable[[], Any] \| None` |  |

### Method `OpenAIBaseClient.get_client`

Build the default OpenAI-SDK-shaped async client.

Lazily imports ``openai.AsyncOpenAI`` so the SDK is only required
when an OpenAI-compatible client is actually instantiated. Subclasses
that wrap a native SDK (Groq, Zai) override this hook.

`get_client() -> Any`

Returns: `Any` — An ``AsyncOpenAI`` instance configured with this client's ``api_key``/``base_url``/timeout.

Raises:

- `ImportError` — If the ``openai`` package is not installed.

### Method `OpenAIBaseClient.ask`

Ask the OpenAI-compatible endpoint a question with optional conversation memory.

Generic chat-completions implementation shared by every
``OpenAIBaseClient`` subclass that speaks the plain OpenAI wire
protocol. Subclasses needing Responses-API routing, deep-research
dispatch, or other OpenAI-provider-only behavior override this
method (currently only :class:`~parrot.clients.openai.OpenAIClient`,
which reuses :meth:`_chat_completion`/:meth:`_run_tool_call_loop`
from this base while keeping its own richer ``ask()``).

`ask(prompt: str, model: Any | None = None, max_tokens: int | None = None, temperature: float | None = None, files: list[str | Path] | None = None, system_prompt: str | None = None, history: Sequence[HistoryMessage] | None = None, structured_output: type | StructuredOutputConfig | None = None, tools: list[dict[str, Any]] | None = None, use_tools: bool | None = None, lazy_loading: bool = False, max_iterations: int | None = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | The prompt to send to the model. |
| `model` | `Any \| None` | `None` | The model to use, or ``None`` to use the configured one. |
| `max_tokens` | `int \| None` | `None` | Maximum tokens for the response. |
| `temperature` | `float \| None` | `None` | Sampling temperature. |
| `files` | `list[str \| Path] \| None` | `None` | Files to upload before the call. |
| `system_prompt` | `str \| None` | `None` | System prompt to prepend. |
| `history` | `Sequence[HistoryMessage] \| None` | `None` |  |
| `structured_output` | `type \| StructuredOutputConfig \| None` | `None` | Structured output definition (Pydantic model, dataclass, or explicit ``StructuredOutputConfig``). |
| `tools` | `list[dict[str, Any]] \| None` | `None` | Tools to register for this call. |
| `use_tools` | `bool \| None` | `None` | Whether to use tools; defaults to ``self.enable_tools``. |
| `lazy_loading` | `bool` | `False` | If ``True``, enable dynamic tool searching. |
| `max_iterations` | `int \| None` | `None` | Per-call tool-round limit, or ``None`` to use the client default. |

Returns: `AIMessage` — The response from the model.

Raises:

- `ValueError` — If the resolved tool-round limit is invalid.
- `NotImplementedError` — If the resolved model requires Responses-API
routing (:meth:`_is_responses_model`) and this class does not
override ``ask()`` to handle it.

### Method `OpenAIBaseClient.resume`

Resume a suspended model execution using the client tool-round limit.

``tools`` re-supplies the per-call tools of the suspended ``ask()``; they are not kept across the pause.

`resume(session_id: str, user_input: str, state: dict[str, Any], tools: list | None = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  | The session ID. |
| `user_input` | `str` |  | The user's input to inject as a tool result. |
| `state` | `dict[str, Any]` |  | The suspended state containing messages and tool_call_id. |
| `tools` | `list \| None` | `None` |  |

Returns: `AIMessage` — The response from the model.

Raises:

- `ValueError` — If the client tool-round limit is invalid.

### Method `OpenAIBaseClient.batch_ask`

Process multiple ``ask()`` requests sequentially.

No native batch API exists for the OpenAI wire protocol; requests
are processed one at a time via :meth:`ask`.

`batch_ask(requests: list[dict[str, Any]]) -> list[AIMessage]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `requests` | `list[dict[str, Any]]` |  | A list of kwargs dicts, each forwarded to :meth:`ask`. |

Returns: `list[AIMessage]` — The list of :class:`AIMessage` responses, in request order.

### Method `OpenAIBaseClient.ask_stream`

Stream a response with tool-use support and conversation memory.

Generic chat-completions streaming implementation shared by every
``OpenAIBaseClient`` subclass. Subclasses needing Responses-API
routing or other OpenAI-provider-only streaming behavior override
this method (currently only :class:`~parrot.clients.openai.OpenAIClient`).
Routes through :meth:`_chat_completion` with ``stream=True``
(FEAT-438 G3 — the single completion funnel) instead of calling the
SDK directly, so a subclass's funnel override applies to streaming
too.

When the model requests tool calls during streaming, the tool-call
chunks are accumulated, the tools executed between rounds, and a new
streaming request is issued with the tool results — mirroring the
``_run_tool_call_loop()`` used by :meth:`ask`.

Yields successive string chunks followed by a final
:class:`~parrot.models.responses.AIMessage`.

`ask_stream(prompt: str, model: Any | None = None, max_tokens: int | None = None, temperature: float | None = None, files: list[str | Path] | None = None, system_prompt: str | None = None, history: Sequence[HistoryMessage] | None = None, tools: list[dict[str, Any]] | None = None, use_tools: bool = True, structured_output: type | StructuredOutputConfig | None = None, lazy_loading: bool = False, **kwargs) -> AsyncIterator[str | AIMessage]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `model` | `Any \| None` | `None` |  |
| `max_tokens` | `int \| None` | `None` |  |
| `temperature` | `float \| None` | `None` |  |
| `files` | `list[str \| Path] \| None` | `None` |  |
| `system_prompt` | `str \| None` | `None` |  |
| `history` | `Sequence[HistoryMessage] \| None` | `None` |  |
| `tools` | `list[dict[str, Any]] \| None` | `None` |  |
| `use_tools` | `bool` | `True` | Whether to include tool definitions and run the streaming tool-call loop.  Defaults to ``True``. |
| `structured_output` | `type \| StructuredOutputConfig \| None` | `None` |  |
| `lazy_loading` | `bool` | `False` |  |
| `**kwargs` |  | `{}` |  |

Returns: `AsyncIterator[str | AIMessage]`

Raises:

- `NotImplementedError` — If the resolved model requires Responses-API
routing and this class does not override ``ask_stream()``.

### Method `OpenAIBaseClient.invoke`

Lightweight stateless invocation routed through the completion funnel.

Generic implementation shared by every ``OpenAIBaseClient``
subclass. A single call is made through :meth:`_chat_completion`
(FEAT-438 G3 — previously this bypassed the funnel entirely and
called the SDK directly) — no conversation history, no prompt
builder; ``use_tools=True`` is passed to the funnel so it always
uses ``.create()`` (matching the pre-FEAT-438 behavior of never
using ``.parse()`` here).

`invoke(prompt: str, *, output_type: type | None = None, structured_output: StructuredOutputConfig | None = None, model: str | None = None, system_prompt: str | None = None, max_tokens: int | None = None, temperature: float = 0.0, use_tools: bool = False, tools: list | None = None) -> InvokeResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | User prompt. |
| `output_type` | `type \| None` | `None` | Pydantic model or dataclass to parse the response into. |
| `structured_output` | `StructuredOutputConfig \| None` | `None` | Full ``StructuredOutputConfig``; takes precedence over ``output_type``. |
| `model` | `str \| None` | `None` | Model override. Falls back to an explicitly selected ``self.model``, then ``_lightweight_model``, then ``_default_model``. |
| `system_prompt` | `str \| None` | `None` | System prompt override. |
| `max_tokens` | `int \| None` | `None` | Maximum completion tokens. |
| `temperature` | `float` | `0.0` | Sampling temperature. |
| `use_tools` | `bool` | `False` | Whether to inject registered tools. |
| `tools` | `list \| None` | `None` | Additional tool definitions (unused — kept for interface parity with :class:`~parrot.clients.openai.OpenAIClient`). |

Returns: `InvokeResult` — class:`InvokeResult` with parsed output.

Raises:

- `InvokeError` — On provider errors, or if the client is not
initialized.

## Attribute `ROUND_LIMIT_INSTRUCTION`

Type: `str`

## Alias `StructuredOutputConfig`

Re-exported from [`parrot.models.StructuredOutputConfig`](API-Reference-parrot.models).

## Alias `TOKEN_BUDGET_STATE_KEY`

Re-exported from [`parrot.clients.budget_scope.TOKEN_BUDGET_STATE_KEY`](API-Reference-parrot.clients.budget_scope).

## Alias `ToolCall`

Re-exported from [`parrot.models.ToolCall`](API-Reference-parrot.models).

## Alias `ToolFormat`

Re-exported from [`parrot.tools.manager.ToolFormat`](API-Reference-parrot.tools.manager).

## Alias `current_budget_scope`

Re-exported from [`parrot.clients.budget_scope.current_budget_scope`](API-Reference-parrot.clients.budget_scope).

## Alias `current_session_id`

Re-exported from [`parrot.observability.context.current_session_id`](API-Reference-parrot.observability.context).

## Alias `current_user_id`

Re-exported from [`parrot.observability.context.current_user_id`](API-Reference-parrot.observability.context).

## Alias `quiet_http_loggers`

Re-exported from [`parrot.utils.http_logging.quiet_http_loggers`](API-Reference-parrot.utils.http_logging).

## Alias `request_scoped_tools`

Re-exported from [`parrot.clients.base.request_scoped_tools`](API-Reference-parrot.clients.base).
