# parrot.clients.zai.client

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-client-zai/src/parrot/clients/zai/client.py)

## Alias `AIMessage`

Re-exported from [`parrot.models.AIMessage`](API-Reference-parrot.models).

## Alias `CompletionUsage`

Re-exported from [`parrot.models.CompletionUsage`](API-Reference-parrot.models).

## Alias `HistoryMessage`

Re-exported from [`parrot.memory.render.HistoryMessage`](API-Reference-parrot.memory.render).

## Alias `HitlAuditUnavailable`

Re-exported from [`parrot.human.journal.HitlAuditUnavailable`](API-Reference-parrot.human.journal).

## Alias `InvokeError`

Re-exported from [`parrot.exceptions.InvokeError`](API-Reference-parrot.exceptions).

## Alias `InvokeResult`

Re-exported from [`parrot.models.responses.InvokeResult`](API-Reference-parrot.models.responses).

## Alias `OpenAIBaseClient`

Re-exported from [`parrot.clients.openai_base.OpenAIBaseClient`](API-Reference-parrot.clients.openai_base).

## Alias `OutputFormat`

Re-exported from [`parrot.models.OutputFormat`](API-Reference-parrot.models).

## Alias `StructuredOutputConfig`

Re-exported from [`parrot.models.StructuredOutputConfig`](API-Reference-parrot.models).

## Alias `THINKING_CAPABLE_ZAI_MODELS`

Re-exported from [`parrot.clients.zai.models.THINKING_CAPABLE_ZAI_MODELS`](API-Reference-parrot.clients.zai.models).

## Alias `ToolCall`

Re-exported from [`parrot.models.ToolCall`](API-Reference-parrot.models).

## Class `ZaiClient`

Client for Z.ai chat completions using the official ``zai-sdk`` package.

FEAT-438 (TASK-2304): rebased onto ``OpenAIBaseClient``. The inherited
``tool_format = ToolFormat.OPENAI`` is CORRECT and left undeclared here
— Z.ai's API takes the same ``{"type":"function","function":{...}}``
wrapper — but it is a non-issue either way: ``ask()``/``ask_stream()``/
``resume()``/``invoke()`` build tool payloads via this module's own
``_prepare_zai_tools()`` (kept, never calls the inherited
``_prepare_tools()``), which never emits ``"strict"`` — so the base's
OPENAI-gated strict-tools branch (base.py:1435) never applies to any
real Z.ai request regardless of the declared ``tool_format``.

Unlike Groq's ``AsyncGroq``, the official ``zai`` SDK is **synchronous**
— every wire call wraps ``client.chat.completions.create`` in
``asyncio.to_thread()`` (see ``_chat_completion`` below, adapted from
the pre-rebase ``_create_completion``/``_stream_completion`` seams into
the shared funnel signature from TASK-2298).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `api_key` | `Optional[str]` | `None` |  |
| `base_url` | `str` | `'https://api.z.ai/api/paas/v4/'` |  |
| `timeout` | `Optional[float]` | `None` |  |
| `max_retries` | `Optional[int]` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `client_type` | `str` |  |
| `client_name` | `str` |  |
| `provider_keys` | `tuple[str, ...]` |  |
| `models` | `type[Enum]` |  |
| `model` | `str` |  |

### Method `ZaiClient.get_client`

Create the official Z.ai SDK client for the current event loop.

`get_client() -> Any`

Returns: `Any`

### Method `ZaiClient.ask`

Send a non-streaming chat request to Z.ai.

`ask(prompt: str, model: Union[str, ZaiModel, None] = None, max_tokens: Optional[int] = None, temperature: float = 0.7, top_p: float = 0.9, files: Optional[List[Union[str, Path]]] = None, system_prompt: Optional[Union[str, list]] = None, history: Optional[Sequence[HistoryMessage]] = None, structured_output: Union[type, StructuredOutputConfig, None] = None, tools: Optional[List[Dict[str, Any]]] = None, use_tools: Optional[bool] = None, thinking: Optional[Union[bool, str, Dict[str, Any]]] = None, deep_thinking: bool = False, **_: Any) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | The user input text. |
| `model` | `Union[str, ZaiModel, None]` | `None` | Z.ai model identifier; defaults to :attr:`_default_model`. |
| `max_tokens` | `Optional[int]` | `None` | Maximum completion tokens. |
| `temperature` | `float` | `0.7` | Sampling temperature. |
| `top_p` | `float` | `0.9` | Top-p nucleus sampling parameter. |
| `files` | `Optional[List[Union[str, Path]]]` | `None` | Optional file paths to include in the request. |
| `system_prompt` | `Optional[Union[str, list]]` | `None` | Optional system prompt string or list of CacheableSegments. |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` |  |
| `structured_output` | `Union[type, StructuredOutputConfig, None]` | `None` | Pydantic model or :class:`StructuredOutputConfig` for JSON-schema-constrained responses. |
| `tools` | `Optional[List[Dict[str, Any]]]` | `None` | Additional tool definitions to register for this call. |
| `use_tools` | `Optional[bool]` | `None` | Override the instance-level ``enable_tools`` flag. |
| `thinking` | `Optional[Union[bool, str, Dict[str, Any]]]` | `None` | Enable chain-of-thought for thinking-capable models. |
| `deep_thinking` | `bool` | `False` | Shorthand to enable thinking on capable models. |
| `**_` | `Any` | `{}` |  |

Returns: `AIMessage` — class:`AIMessage` with the final response and usage metadata.

Raises:

- `Exception` — Propagates provider errors after emitting a
``ClientCallFailedEvent``.

### Method `ZaiClient.ask_stream`

Stream a Z.ai response, yielding text chunks followed by an
:class:`AIMessage` sentinel.

`ask_stream(prompt: str, model: Union[str, ZaiModel, None] = None, max_tokens: Optional[int] = None, temperature: float = 0.7, top_p: float = 0.9, files: Optional[List[Union[str, Path]]] = None, system_prompt: Optional[Union[str, list]] = None, history: Optional[Sequence[HistoryMessage]] = None, tools: Optional[List[Dict[str, Any]]] = None, use_tools: Optional[bool] = None, thinking: Optional[Union[bool, str, Dict[str, Any]]] = None, deep_thinking: bool = False, stream_reasoning: bool = False, **_: Any) -> AsyncIterator[Union[str, AIMessage]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | The user input text. |
| `model` | `Union[str, ZaiModel, None]` | `None` | Z.ai model identifier; defaults to :attr:`_default_model`. |
| `max_tokens` | `Optional[int]` | `None` | Maximum completion tokens. |
| `temperature` | `float` | `0.7` | Sampling temperature. |
| `top_p` | `float` | `0.9` | Top-p nucleus sampling parameter. |
| `files` | `Optional[List[Union[str, Path]]]` | `None` | Optional file paths to include in the request. |
| `system_prompt` | `Optional[Union[str, list]]` | `None` | Optional system prompt string or list of CacheableSegments. |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` |  |
| `tools` | `Optional[List[Dict[str, Any]]]` | `None` | Additional tool definitions to register for this call. |
| `use_tools` | `Optional[bool]` | `None` | Override the instance-level ``enable_tools`` flag. |
| `thinking` | `Optional[Union[bool, str, Dict[str, Any]]]` | `None` | Enable chain-of-thought for thinking-capable models. |
| `deep_thinking` | `bool` | `False` | Shorthand to enable thinking on capable models. |
| `stream_reasoning` | `bool` | `False` | When ``True``, yield reasoning-content chunks as they arrive in addition to the final content. |
| `**_` | `Any` | `{}` |  |

Returns: `AsyncIterator[Union[str, AIMessage]]`

Raises:

- `Exception` — Propagates provider errors after emitting a
``ClientCallFailedEvent``.

### Method `ZaiClient.resume`

Resume a suspended ZaiClient execution after a HandoffTool / HITL pause.

``tools`` re-supplies the per-call tools of the suspended ``ask()``; they are not kept across the pause.

Injects *user_input* into the suspended message history (as a ``tool``
role message when ``state["tool_call_id"]`` is present, otherwise as a
``user`` message) and continues the tool-call loop until a final
response is produced.

`resume(session_id: str, user_input: str, state: Dict[str, Any], tools: list | None = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  | Session identifier propagated to any :class:`~parrot.core.exceptions.HumanInteractionInterrupt` raised inside the loop. |
| `user_input` | `str` |  | User reply to inject as the resumption value. |
| `state` | `Dict[str, Any]` |  | Suspended execution state.  Expected keys:  - ``messages`` (``list``): OpenAI-style message dicts. - ``tool_call_id`` (``str``, optional): ID of the paused tool   call.  When present *user_input* is injected as a ``tool``   result; otherwise it is injected as a ``user`` turn. - ``model`` / ``agent_name`` (``str``, optional): Model   override. - ``user_id`` (``str``, optional): Propagated to the returned   :class:`AIMessage`. |
| `tools` | `list \| None` | `None` |  |

Returns: `AIMessage` — class:`AIMessage` with the final assistant response and all tool calls executed during resumption.

Raises:

- `` — class:`~parrot.core.exceptions.HumanInteractionInterrupt`:
Re-raised with updated session context when a tool triggers
another human-interaction pause.

### Method `ZaiClient.invoke`

Lightweight stateless invocation for ZaiClient.

Makes a single ``chat.completions.create`` call without conversation
history, retries, or the full prompt-builder overhead.  Uses Z.ai's
native ``json_schema`` response format for structured output.

`invoke(prompt: str, *, output_type: Optional[type] = None, structured_output: Optional[StructuredOutputConfig] = None, model: Optional[str] = None, system_prompt: Optional[str] = None, max_tokens: Optional[int] = None, temperature: float = 0.0, use_tools: bool = False, tools: Optional[list] = None) -> InvokeResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | User prompt. |
| `output_type` | `Optional[type]` | `None` | Pydantic model or dataclass to parse the response into.  Mutually exclusive with *structured_output* (the latter wins). |
| `structured_output` | `Optional[StructuredOutputConfig]` | `None` | Full :class:`StructuredOutputConfig`.  Takes precedence over *output_type*. |
| `model` | `Optional[str]` | `None` | Model override.  Falls back to an explicitly selected :attr:`model`, then :attr:`_lightweight_model`. |
| `system_prompt` | `Optional[str]` | `None` | System prompt override.  Falls back to the default :attr:`BASIC_SYSTEM_PROMPT` template. |
| `max_tokens` | `Optional[int]` | `None` | Maximum completion tokens (default ``4096``). |
| `temperature` | `float` | `0.0` | Sampling temperature (default ``0.0`` for deterministic structured extraction). |
| `use_tools` | `bool` | `False` | If ``True``, inject registered tools into the request. |
| `tools` | `Optional[list]` | `None` | Additional tool definitions to register for this call. |

Returns: `InvokeResult` — class:`InvokeResult` with ``output``, ``model``, ``usage``, and ``raw_response``.

Raises:

- `` — class:`~parrot.exceptions.InvokeError`: On any provider error.

### Method `ZaiClient.embed`

Embeddings are not implemented by this chat client yet.

`embed(*args: Any, **kwargs: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `Any`

## Alias `ZaiModel`

Re-exported from [`parrot.clients.zai.models.ZaiModel`](API-Reference-parrot.clients.zai.models).

## Alias `current_session_id`

Re-exported from [`parrot.observability.context.current_session_id`](API-Reference-parrot.observability.context).

## Alias `current_user_id`

Re-exported from [`parrot.observability.context.current_user_id`](API-Reference-parrot.observability.context).

## Alias `request_scoped_tools`

Re-exported from [`parrot.clients.base.request_scoped_tools`](API-Reference-parrot.clients.base).
