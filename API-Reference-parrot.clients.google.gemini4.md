# parrot.clients.google.gemini4

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-client-google/src/parrot/clients/google/gemini4.py)

Gemini 4 native asynchronous Interactions client.

## Alias `AIMessage`

Re-exported from [`parrot.models.AIMessage`](API-Reference-parrot.models).

## Alias `CompletionUsage`

Re-exported from [`parrot.models.CompletionUsage`](API-Reference-parrot.models).

## Alias `EnvironmentConfig`

Re-exported from [`parrot.clients.google.gemini4_io.EnvironmentConfig`](API-Reference-parrot.clients.google.gemini4_io).

## Alias `Gemini4AgentsMixin`

Re-exported from [`parrot.clients.google.gemini4_agents.Gemini4AgentsMixin`](API-Reference-parrot.clients.google.gemini4_agents).

## Alias `Gemini4Model`

Re-exported from [`parrot.clients.google.models.Gemini4Model`](API-Reference-parrot.clients.google.models).

## Alias `Gemini4RuntimeMixin`

Re-exported from [`parrot.clients.google.gemini4_runtime.Gemini4RuntimeMixin`](API-Reference-parrot.clients.google.gemini4_runtime).

## Class `GeminiClient`

Gemini 4 native asynchronous Interactions client.

Serves ``ask``, ``ask_stream``, ``invoke``, ``resume``, background interactions, Google Managed
Agents and their remote sandbox environments for the active Gemini 4 models only. Legacy
``generate_content`` features remain on :class:`GoogleGenAIClient`.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `Optional[Union[str, Gemini4Model]]` | `None` | Active Gemini 4 model, or ``None`` for Gemini 4 Neon. |
| `thinking_level` | `Optional[Union[str, Any]]` | `None` | Optional Gemini 4 reasoning depth. |
| `thinking_summaries` | `Optional[Literal['auto', 'none']]` | `None` | Optional provider thinking-summary setting. |
| `automatic_continuation` | `bool` | `True` | Default continuation behavior for requests. |
| `store` | `bool` | `True` | Default provider interaction persistence behavior. |
| `**kwargs` | `Any` | `{}` | Google client configuration. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `client_type` | `str` |  |
| `client_name` | `str` |  |
| `provider_keys` | `tuple[str, ...]` |  |
| `models` | `type[Gemini4Model]` |  |
| `supports_enforced_request_tools` | `bool` |  |

### Method `GeminiClient.ask`

Send a prompt through the native asynchronous Interactions API.

`ask(prompt: str, model: Optional[Union[str, Gemini4Model]] = None, max_tokens: Optional[int] = None, temperature: Optional[float] = None, files: Optional[List[Union[str, Path]]] = None, media: Optional[Sequence[MediaInput]] = None, system_prompt: Optional[str] = None, structured_output: Union[type, StructuredOutputConfig, None] = None, history: Optional[Sequence[HistoryMessage]] = None, tools: Optional[List[Dict[str, Any]]] = None, use_tools: Optional[bool] = None, use_thinking: Optional[bool] = None, thinking_level: Optional[Union[str, Any]] = None, previous_interaction_id: Optional[str] = None, environment: Optional[Union[str, EnvironmentConfig]] = None, background: bool = False, store: Optional[bool] = None, automatic_continuation: Optional[bool] = None, return_partial_on_interrupt: bool = False, google_search: bool = False, code_execution: bool = False, url_context: bool = False, file_search_store_names: Optional[List[str]] = None, mcp_servers: Optional[Sequence[Dict[str, Any]]] = None, max_iterations: int = 15, stop_tools: Optional[set] = None, timeout: Optional[float] = None, continuation_token: Optional[str] = None, continuation_steps: Optional[Sequence[Any]] = None, **kwargs: Any) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | User prompt for the first request. |
| `model` | `Optional[Union[str, Gemini4Model]]` | `None` | Active Gemini 4 override. |
| `max_tokens` | `Optional[int]` | `None` | Optional output-token ceiling. |
| `temperature` | `Optional[float]` | `None` | Accepted for interface compatibility; Gemini 4 does not send it. |
| `files` | `Optional[List[Union[str, Path]]]` | `None` | Local attachment paths. |
| `media` | `Optional[Sequence[MediaInput]]` | `None` | Typed multimodal attachments. |
| `system_prompt` | `Optional[str]` | `None` | Provider system instruction. |
| `structured_output` | `Union[type, StructuredOutputConfig, None]` | `None` | Optional structured output schema. |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` | Already-rendered conversation history. |
| `tools` | `Optional[List[Dict[str, Any]]]` | `None` | Tools scoped to this request, including an explicit empty list. |
| `use_tools` | `Optional[bool]` | `None` | Whether tools are available; ``None`` follows ``enable_tools`` or a non-empty ``tools``. |
| `use_thinking` | `Optional[bool]` | `None` | Retained for caller compatibility. |
| `thinking_level` | `Optional[Union[str, Any]]` | `None` | Per-call Gemini 4 thinking level. |
| `previous_interaction_id` | `Optional[str]` | `None` | Interaction to continue. |
| `environment` | `Optional[Union[str, EnvironmentConfig]]` | `None` | Native environment reference. |
| `background` | `bool` | `False` | Request server-managed background execution. |
| `store` | `Optional[bool]` | `None` | Override interaction persistence. |
| `automatic_continuation` | `Optional[bool]` | `None` | Override native continuation behavior. |
| `return_partial_on_interrupt` | `bool` | `False` | Return rather than re-raise a continuation interruption. |
| `google_search` | `bool` | `False` | Include the native Google Search tool. |
| `code_execution` | `bool` | `False` | Include the native code-execution tool. |
| `url_context` | `bool` | `False` | Include the native URL-context tool. |
| `file_search_store_names` | `Optional[List[str]]` | `None` | Optional file-search store names. |
| `mcp_servers` | `Optional[Sequence[Dict[str, Any]]]` | `None` | Optional native MCP server definitions. |
| `max_iterations` | `int` | `15` | Maximum function-call rounds. |
| `stop_tools` | `Optional[set]` | `None` | Tool names after which declarations are disabled. |
| `timeout` | `Optional[float]` | `None` | SDK request timeout. |
| `continuation_token` | `Optional[str]` | `None` | Token of a ``requires_continuation`` result to resume. A stored interaction also needs ``previous_interaction_id``; an unstored one needs the original input again. |
| `continuation_steps` | `Optional[Sequence[Any]]` | `None` | Earlier partial steps produced before ``continuation_token`` (for example, ``metadata['continuation_steps']``), preserved in stateless follow-up replays if the resumed turn triggers tool calls. |
| `**kwargs` | `Any` | `{}` | Additional supported native request fields. |

Returns: `AIMessage`

Raises:

- `InvokeError` — If the interaction fails, is cancelled or exhausts the provider budget.
- `TruncatedResponseError` — If structured output was requested and the response is incomplete.

### Method `GeminiClient.ask_stream`

Stream text deltas and a terminal ``AIMessage``; arguments follow :meth:`ask`.

`ask_stream(prompt: str, model: Optional[Union[str, Gemini4Model]] = None, max_tokens: Optional[int] = None, temperature: Optional[float] = None, files: Optional[List[Union[str, Path]]] = None, media: Optional[Sequence[MediaInput]] = None, system_prompt: Optional[str] = None, structured_output: Union[type, StructuredOutputConfig, None] = None, history: Optional[Sequence[HistoryMessage]] = None, tools: Optional[List[Dict[str, Any]]] = None, use_tools: Optional[bool] = None, use_thinking: Optional[bool] = None, thinking_level: Optional[Union[str, Any]] = None, previous_interaction_id: Optional[str] = None, environment: Optional[Union[str, EnvironmentConfig]] = None, store: Optional[bool] = None, automatic_continuation: Optional[bool] = None, google_search: bool = False, code_execution: bool = False, url_context: bool = False, file_search_store_names: Optional[List[str]] = None, mcp_servers: Optional[Sequence[Dict[str, Any]]] = None, max_iterations: int = 15, timeout: Optional[float] = None, continuation_token: Optional[str] = None, continuation_steps: Optional[Sequence[Any]] = None, **kwargs: Any) -> AsyncIterator[Union[str, AIMessage]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `model` | `Optional[Union[str, Gemini4Model]]` | `None` |  |
| `max_tokens` | `Optional[int]` | `None` |  |
| `temperature` | `Optional[float]` | `None` |  |
| `files` | `Optional[List[Union[str, Path]]]` | `None` |  |
| `media` | `Optional[Sequence[MediaInput]]` | `None` |  |
| `system_prompt` | `Optional[str]` | `None` |  |
| `structured_output` | `Union[type, StructuredOutputConfig, None]` | `None` |  |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` |  |
| `tools` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `use_tools` | `Optional[bool]` | `None` |  |
| `use_thinking` | `Optional[bool]` | `None` |  |
| `thinking_level` | `Optional[Union[str, Any]]` | `None` |  |
| `previous_interaction_id` | `Optional[str]` | `None` |  |
| `environment` | `Optional[Union[str, EnvironmentConfig]]` | `None` |  |
| `store` | `Optional[bool]` | `None` |  |
| `automatic_continuation` | `Optional[bool]` | `None` |  |
| `google_search` | `bool` | `False` |  |
| `code_execution` | `bool` | `False` |  |
| `url_context` | `bool` | `False` |  |
| `file_search_store_names` | `Optional[List[str]]` | `None` |  |
| `mcp_servers` | `Optional[Sequence[Dict[str, Any]]]` | `None` |  |
| `max_iterations` | `int` | `15` |  |
| `timeout` | `Optional[float]` | `None` |  |
| `continuation_token` | `Optional[str]` | `None` |  |
| `continuation_steps` | `Optional[Sequence[Any]]` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `AsyncIterator[Union[str, AIMessage]]`

### Method `GeminiClient.invoke`

Stateless Gemini 4 invocation via ``client.aio.interactions.create(store=False)``.

`invoke(prompt: str, *, output_type: Optional[type] = None, structured_output: Optional[StructuredOutputConfig] = None, model: Optional[Union[str, Gemini4Model]] = None, system_prompt: Optional[str] = None, max_tokens: Optional[int] = None, temperature: Optional[float] = None, files: Optional[List[Union[str, Path]]] = None, media: Optional[Sequence[MediaInput]] = None, use_tools: bool = False, tools: Optional[list] = None, thinking_level: Optional[Union[str, Any]] = None, timeout: Optional[float] = None) -> InvokeResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `output_type` | `Optional[type]` | `None` |  |
| `structured_output` | `Optional[StructuredOutputConfig]` | `None` |  |
| `model` | `Optional[Union[str, Gemini4Model]]` | `None` |  |
| `system_prompt` | `Optional[str]` | `None` |  |
| `max_tokens` | `Optional[int]` | `None` |  |
| `temperature` | `Optional[float]` | `None` |  |
| `files` | `Optional[List[Union[str, Path]]]` | `None` |  |
| `media` | `Optional[Sequence[MediaInput]]` | `None` |  |
| `use_tools` | `bool` | `False` |  |
| `tools` | `Optional[list]` | `None` |  |
| `thinking_level` | `Optional[Union[str, Any]]` | `None` |  |
| `timeout` | `Optional[float]` | `None` |  |

Returns: `InvokeResult`

Raises:

- `TruncatedResponseError` — If the provider did not finish the response.
- `InvokeError` — For any other provider or tool-loop failure.

### Method `GeminiClient.resume`

Answer the suspended function call and finish the interrupted tool round.

States written by this client restore the original request configuration, the results of the
calls that had already run and the calls still pending. Request-scoped tool objects cannot be
serialized, so a pending call to one that is not registered on the client returns a tool error.

`resume(session_id: str, user_input: str, state: Dict[str, Any]) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `user_input` | `str` |  |  |
| `state` | `Dict[str, Any]` |  |  |

Returns: `AIMessage`

### Method `GeminiClient.get_interaction`

Fetch current status/output of an interaction via ``client.aio.interactions.get``.

`get_interaction(interaction_id: str, *, include_input: bool = False) -> InteractionHandle`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `str` |  |  |
| `include_input` | `bool` | `False` |  |

Returns: `InteractionHandle`

### Method `GeminiClient.wait_for_interaction`

Poll a background interaction asynchronously until terminal status or timeout.

`wait_for_interaction(interaction_id: str, *, poll_interval: float = 2.0, timeout: float = 600.0) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `str` |  |  |
| `poll_interval` | `float` | `2.0` |  |
| `timeout` | `float` | `600.0` |  |

Returns: `AIMessage`

### Method `GeminiClient.cancel_interaction`

Cancel an in-progress interaction via ``client.aio.interactions.cancel``.

`cancel_interaction(interaction_id: str) -> InteractionHandle`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `str` |  |  |

Returns: `InteractionHandle`

### Method `GeminiClient.delete_interaction`

Delete a stored interaction via ``client.aio.interactions.delete``.

`delete_interaction(interaction_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `str` |  |  |

## Alias `GoogleGenAIClient`

Re-exported from [`parrot.clients.google.client.GoogleGenAIClient`](API-Reference-parrot.clients.google.client).

## Alias `HistoryMessage`

Re-exported from [`parrot.memory.render.HistoryMessage`](API-Reference-parrot.memory.render).

## Alias `HumanInteractionInterrupt`

Re-exported from [`parrot.core.exceptions.HumanInteractionInterrupt`](API-Reference-parrot.core.exceptions).

## Alias `InteractionHandle`

Re-exported from [`parrot.clients.google.gemini4_io.InteractionHandle`](API-Reference-parrot.clients.google.gemini4_io).

## Alias `InvokeError`

Re-exported from [`parrot.exceptions.InvokeError`](API-Reference-parrot.exceptions).

## Alias `InvokeResult`

Re-exported from [`parrot.models.responses.InvokeResult`](API-Reference-parrot.models.responses).

## Alias `MediaInput`

Re-exported from [`parrot.clients.google.gemini4_io.MediaInput`](API-Reference-parrot.clients.google.gemini4_io).

## Alias `StructuredOutputConfig`

Re-exported from [`parrot.models.StructuredOutputConfig`](API-Reference-parrot.models).

## Alias `ToolCall`

Re-exported from [`parrot.models.ToolCall`](API-Reference-parrot.models).

## Alias `TruncatedResponseError`

Re-exported from [`parrot.exceptions.TruncatedResponseError`](API-Reference-parrot.exceptions).

## Alias `gemini4_io`

Re-exported from [`parrot.clients.google.gemini4_io`](API-Reference-parrot.clients.google).
