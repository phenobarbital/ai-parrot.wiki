# parrot.clients.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/clients/base.py)

## Alias `AIMessage`

Re-exported from [`parrot.models.AIMessage`](API-Reference-parrot.models).

## Class `AbstractClient`

Abstract base Class for LLM models.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `preset` | `Optional[str]` | `None` |  |
| `tools` | `Optional[List[Union[str, AbstractTool]]]` | `None` |  |
| `use_tools` | `bool` | `False` |  |
| `debug` | `bool` | `True` |  |
| `tool_manager` | `Optional[ToolManager]` | `None` |  |
| `tool_loop_guard` | `Optional[ToolLoopGuardConfig]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `base_headers` | `Dict[str, str]` |  |
| `client_name` | `str` |  |
| `credential_env` | `Optional[Tuple[str, ...]]` |  |
| `budget_supported_methods` | `FrozenSet[str]` |  |
| `supports_tool_loop` | `bool` |  |
| `supports_enforced_request_tools` | `bool` |  |
| `tool_format` | `Optional[ToolFormat]` |  |
| `retry_policy` | `Optional['LLMRetryPolicy']` |  |
| `BASIC_SYSTEM_PROMPT` | `str` |  |
| `model` | `str` |  |
| `session` | `Optional[aiohttp.ClientSession]` |  |
| `use_session` | `bool` |  |
| `invoke_max_tokens` | `Optional[int]` |  |
| `version` | `str` |  |
| `logger` | `logging.Logger` |  |
| `client_type` | `str` |  |
| `tools` | `Dict[str, Union[ToolDefinition, AbstractTool]]` |  |
| `enable_tools` | `bool` |  |
| `client` | `Optional[Any]` | Return the SDK client bound to the *current* event loop, or ``None``.  The cache key is ``id(asyncio.get_running_loop())``.  Returns ``None`` when called outside a running loop (e.g. in ``__init__`` or sync code). |
| `default_model` | `str` | Return the default model for the client. |
| `TRUNCATED_FINISH_REASONS` | `FrozenSet[str]` |  |

### Method `AbstractClient.has_server_credentials`

Whether the server itself holds a usable credential for this provider (any ``credential_env`` resolves).

`has_server_credentials() -> bool`

Returns: `bool`

### Method `AbstractClient.get_client`

Return the client instance.

`get_client() -> Any`

Returns: `Any`

### Method `AbstractClient.complete`

Send a prompt, return the model's textual reply as a plain string.

Thin convenience wrapper around ``ask()`` for single-shot,
tool-less text generation. Use cases:

- Interop with components that expect ``async complete(prompt) -> str``
  (e.g. ``parrot_tools.scraping.PlanGenerator``).
- Quick prompts where you don't need the full ``AIMessage``.

Handles two things ``ask()`` does NOT:

1. **Auto-enters the async context manager** if the client isn't
   already initialized, so callers don't need ``async with client:``
   before calling ``complete()``. If the client was already entered
   (e.g. inside a surrounding ``async with``), we reuse it and
   don't tear it down.
2. **Extracts plain text** from the response — ``ask()`` returns
   an ``AIMessage`` pydantic model (provider-specific clients) or
   a ``MessageResponse`` TypedDict with a content-block list.
   Both shapes collapse to a single string here.

`complete(prompt: str, *, model: Optional[str] = None, system_prompt: Optional[str] = None, max_tokens: Optional[int] = None, temperature: Optional[float] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | User prompt. |
| `model` | `Optional[str]` | `None` | Override the instance default model. |
| `system_prompt` | `Optional[str]` | `None` | Optional system prompt. |
| `max_tokens` | `Optional[int]` | `None` | Override default max tokens. |
| `temperature` | `Optional[float]` | `None` | Override default sampling temperature. |

Returns: `str` — The model's textual response.

Raises:

- `RuntimeError` — If the response has no extractable text.

### Method `AbstractClient.close`

Close all per-loop SDK clients.

Delegates to ``close_all()``.  Both ``close`` and ``close_all`` exist
so callers can be explicit about intent (spec §8 Q1).

`close() -> None`

### Method `AbstractClient.close_all`

Tear down every per-loop SDK client entry.

Safely handles dead / foreign loops: entries whose loop has been
garbage-collected or belongs to a different running context are dropped
without awaiting their ``close()`` coroutine.

After this call, ``_clients_by_loop`` and ``_locks_by_loop`` are empty.

`close_all() -> None`

### Method `AbstractClient.set_program`

Set the program slug for the client.

`set_program(program_slug: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `program_slug` | `str` |  |  |

### Method `AbstractClient.set_tools`

Set complete list of tools, replacing existing.

`set_tools(tools: List[Union[str, AbstractTool]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tools` | `List[Union[str, AbstractTool]]` |  |  |

### Method `AbstractClient.get_tool`

Get a tool by name from ToolManager or legacy tools.

`get_tool(name: str) -> Optional[AbstractTool]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `Optional[AbstractTool]`

### Method `AbstractClient.register_tool`

Register a Python function as a tool for LLM to call.

`register_tool(tool: Union[ToolDefinition, AbstractTool] = None, name: str = None, description: str = None, input_schema: Dict[str, Any] = None, function: Callable = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool` | `Union[ToolDefinition, AbstractTool]` | `None` |  |
| `name` | `str` | `None` |  |
| `description` | `str` | `None` |  |
| `input_schema` | `Dict[str, Any]` | `None` |  |
| `function` | `Callable` | `None` |  |

### Method `AbstractClient.register_tools`

Register multiple tools at once.

`register_tools(tools: List[Union[ToolDefinition, AbstractTool]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tools` | `List[Union[ToolDefinition, AbstractTool]]` |  |  |

### Method `AbstractClient.register_python_tool`

Register Python REPL tool with a ClaudeAPIClient.

`register_python_tool(report_dir: Optional[Path] = None) -> PythonREPLTool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `report_dir` | `Optional[Path]` | `None` | Directory for saving reports |

Returns: `PythonREPLTool` — The PythonREPLTool instance

### Method `AbstractClient.list_tools`

Get a list of all registered tool names.

`list_tools() -> List[str]`

Returns: `List[str]`

### Method `AbstractClient.remove_tool`

Remove a tool by name.

`remove_tool(name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Tool name to remove |

Returns: `bool` — True if tool was removed, False if not found

### Method `AbstractClient.clear_tools`

Clear all registered tools.

`clear_tools() -> None`

### Method `AbstractClient.bind_tool_loop_guard`

Bind ``guard`` for the current context and return the token that restores the previous one.

`bind_tool_loop_guard(guard: Optional[ToolLoopGuard]) -> 'Token'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `guard` | `Optional[ToolLoopGuard]` |  |  |

Returns: `'Token'`

### Method `AbstractClient.reset_tool_loop_guard`

Restore the guard that was bound before ``bind_tool_loop_guard``.

`reset_tool_loop_guard(token: 'Token') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `'Token'` |  |  |

### Method `AbstractClient.bind_request_tools`

Bind a fresh overlay for the current call and return its token.

`bind_request_tools(tools: Optional[Iterable[Any]]) -> 'Token'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tools` | `Optional[Iterable[Any]]` |  |  |

Returns: `'Token'`

### Method `AbstractClient.reset_request_tools`

Restore the overlay that was active before ``bind_request_tools``.

`reset_request_tools(token: 'Token') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `'Token'` |  |  |

### Method `AbstractClient.request_tools_scope`

Bind ``tools`` for a block, restoring the preceding overlay afterwards.

`request_tools_scope(tools: Optional[Iterable[Any]]) -> Iterator[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tools` | `Optional[Iterable[Any]]` |  |  |

Returns: `Iterator[Dict[str, Any]]`

### Method `AbstractClient.ask`

Send a prompt to the model and return the response.

`ask(prompt: str, model: str, max_tokens: Optional[int] = None, temperature: float = 0.7, files: Optional[List[Union[str, Path]]] = None, system_prompt: Optional[str] = None, history: Optional[Sequence[HistoryMessage]] = None, structured_output: Union[type, StructuredOutputConfig, None] = None, tools: Optional[List[Dict[str, Any]]] = None, use_tools: Optional[bool] = None, deep_research: bool = False, background: bool = False, lazy_loading: bool = False) -> MessageResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | The input prompt for the model |
| `model` | `str` |  | The model to use |
| `max_tokens` | `Optional[int]` | `None` | Maximum number of tokens in the response. ``None`` (the default) resolves via :meth:`_resolve_max_tokens` — the per-instance ``max_tokens``, then the client's :attr:`_default_max_tokens`. |
| `temperature` | `float` | `0.7` | Sampling temperature for response generation |
| `files` | `Optional[List[Union[str, Path]]]` | `None` | Optional files to include in the request |
| `system_prompt` | `Optional[str]` | `None` | Optional system prompt to guide the model |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` | Already-rendered conversation history from the owning bot (FEAT-524). The client only formats it for its provider — it never loads or persists history itself. |
| `structured_output` | `Union[type, StructuredOutputConfig, None]` | `None` | Optional structured output configuration |
| `tools` | `Optional[List[Dict[str, Any]]]` | `None` | Optional tools to register for this call |
| `use_tools` | `Optional[bool]` | `None` | Whether to use tools |
| `deep_research` | `bool` | `False` | If True, use deep research mode (provider-specific) |
| `background` | `bool` | `False` | If True, execute research in background (async mode) |
| `lazy_loading` | `bool` | `False` | If True, enabled dynamic tool searching |

Returns: `MessageResponse`

### Method `AbstractClient.ask_stream`

Stream the model's response.

Yields successive string chunks of the model response followed by a
single final :class:`~parrot.models.responses.AIMessage` carrying full
response metadata (token usage, stop reason, model, provider, turn_id,
etc.).

Implementors MUST yield at least one ``str`` chunk before the final
``AIMessage``.  Consumers can detect the end-of-stream sentinel via
``isinstance(chunk, AIMessage)``.

`ask_stream(prompt: str, model: str = None, max_tokens: Optional[int] = None, temperature: float = 0.7, files: Optional[List[Union[str, Path]]] = None, system_prompt: Optional[str] = None, history: Optional[Sequence[HistoryMessage]] = None, tools: Optional[List[Dict[str, Any]]] = None, deep_research: bool = False, agent_config: Optional[Dict[str, Any]] = None, lazy_loading: bool = False) -> AsyncIterator[Union[str, AIMessage]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `model` | `str` | `None` |  |
| `max_tokens` | `Optional[int]` | `None` |  |
| `temperature` | `float` | `0.7` |  |
| `files` | `Optional[List[Union[str, Path]]]` | `None` |  |
| `system_prompt` | `Optional[str]` | `None` |  |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` |  |
| `tools` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `deep_research` | `bool` | `False` |  |
| `agent_config` | `Optional[Dict[str, Any]]` | `None` |  |
| `lazy_loading` | `bool` | `False` |  |

Returns: `AsyncIterator[Union[str, AIMessage]]`

### Method `AbstractClient.resume`

Resume a suspended model execution.

`resume(session_id: str, user_input: str, state: Dict[str, Any]) -> MessageResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  | The session ID |
| `user_input` | `str` |  | The user's input to inject as tool result |
| `state` | `Dict[str, Any]` |  | The suspended state containing messages and tool_call_id |

Returns: `MessageResponse` — The response from the LLM

### Method `AbstractClient.batch_ask`

Process multiple requests in batch.

`batch_ask(requests: List[Any]) -> List[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `requests` | `List[Any]` |  |  |

Returns: `List[Any]`

### Method `AbstractClient.invoke`

Lightweight stateless invocation — no retry, no history, no prompt builder.

Each concrete client implements this method using provider-native structured
output. Use this instead of ``ask()`` when you need fast, stateless structured
extraction without conversation history overhead.

`invoke(prompt: str, *, output_type: Optional[type] = None, structured_output: Optional[StructuredOutputConfig] = None, model: Optional[str] = None, system_prompt: Optional[str] = None, max_tokens: Optional[int] = None, temperature: float = 0.0, use_tools: bool = False, tools: Optional[list] = None) -> InvokeResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | The user prompt to send. |
| `output_type` | `Optional[type]` | `None` | A Pydantic model or dataclass class to parse the response into. Mutually exclusive with ``structured_output`` (``structured_output`` wins). |
| `structured_output` | `Optional[StructuredOutputConfig]` | `None` | Full :class:`StructuredOutputConfig`, including optional ``custom_parser``. Takes precedence over ``output_type``. |
| `model` | `Optional[str]` | `None` | Override the model for this call. Falls back to an explicitly selected ``self.model``, then ``_lightweight_model``, then ``_default_model`` (see :meth:`_resolve_invoke_model`). |
| `system_prompt` | `Optional[str]` | `None` | Override the system prompt. Falls back to ``BASIC_SYSTEM_PROMPT`` rendered with instance attributes. |
| `max_tokens` | `Optional[int]` | `None` | Maximum completion tokens. ``None`` (the default) resolves via :meth:`_resolve_invoke_max_tokens` — per-instance ``invoke_max_tokens``, then ``max_tokens``, then the client's :attr:`_invoke_max_tokens` class default. Pass an explicit value only to cap a single call. |
| `temperature` | `float` | `0.0` | Sampling temperature (default 0.0 for deterministic output). |
| `use_tools` | `bool` | `False` | If ``True``, inject registered tools into the request. |
| `tools` | `Optional[list]` | `None` | Additional tool definitions to pass directly to the provider. |

Returns: `InvokeResult` — class:`InvokeResult` with the parsed ``output``, ``model``, ``usage``, and optional ``raw_response``.

Raises:

- `` — class:`InvokeError`: If the provider call fails for any reason.

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](API-Reference-parrot.tools.abstract).

## Alias `AfterClientCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AfterClientCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Class `BatchRequest`

Data structure for batch request.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `custom_id` | `str` |  |  |
| `params` | `Dict[str, Any]` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `custom_id` | `str` |  |  |
| `params` | `Dict[str, Any]` |  |  |

## Alias `BeforeClientCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.BeforeClientCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `BudgetDefaults`

Re-exported from [`parrot.clients.budget_scope.BudgetDefaults`](API-Reference-parrot.clients.budget_scope).

## Alias `BudgetRequest`

Re-exported from [`parrot.clients.budget_scope.BudgetRequest`](API-Reference-parrot.clients.budget_scope).

## Alias `BudgetUnsupported`

Re-exported from [`parrot.core.exceptions.BudgetUnsupported`](API-Reference-parrot.core.exceptions).

## Alias `ClientCallFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.ClientCallFailedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `ClientRoundEvent`

Re-exported from [`parrot.core.events.lifecycle.events.ClientRoundEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `CompletionUsage`

Re-exported from [`parrot.models.basic.CompletionUsage`](API-Reference-parrot.models.basic).

## Alias `ContextBoundAttribute`

Re-exported from [`parrot.tools.context_bound.ContextBoundAttribute`](API-Reference-parrot.tools.context_bound).

## Alias `EventEmitterMixin`

Re-exported from [`parrot.core.events.lifecycle.EventEmitterMixin`](API-Reference-parrot.core.events.lifecycle).

## Alias `HistoryMessage`

Re-exported from [`parrot.memory.render.HistoryMessage`](API-Reference-parrot.memory.render).

## Alias `HumanInteractionInterrupt`

Re-exported from [`parrot.core.exceptions.HumanInteractionInterrupt`](API-Reference-parrot.core.exceptions).

## Alias `InvokeError`

Re-exported from [`parrot.exceptions.InvokeError`](API-Reference-parrot.exceptions).

## Alias `InvokeResult`

Re-exported from [`parrot.models.responses.InvokeResult`](API-Reference-parrot.models.responses).

## Alias `LLMRetryPolicy`

Re-exported from [`parrot.clients.models.LLMRetryPolicy`](API-Reference-parrot.clients.models).

## Attribute `LLM_PRESETS`

## Class `MessageResponse`

Response structure for LLM messages.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `str` |  |
| `type` | `str` |  |
| `role` | `str` |  |
| `content` | `List[Dict[str, Any]]` |  |
| `model` | `str` |  |
| `stop_reason` | `Optional[str]` |  |
| `stop_sequence` | `Optional[str]` |  |
| `usage` | `Dict[str, int]` |  |

## Alias `OutputFormat`

Re-exported from [`parrot.models.OutputFormat`](API-Reference-parrot.models).

## Alias `PythonREPLTool`

Re-exported from [`parrot.tools.pythonrepl.PythonREPLTool`](API-Reference-parrot.tools.pythonrepl).

## Class `RetryConfig`

Configuration for MAX_TOKENS retry behavior.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_retries` | `int` | `1` |  |
| `token_increase_threshold` | `int` | `1024` |  |
| `new_token_limit` | `int` | `8192` |  |
| `error_patterns` | `List[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `max_retries` | `int` | `1` |  |
| `token_increase_threshold` | `int` | `1024` |  |
| `new_token_limit` | `int` | `8192` |  |
| `error_patterns` | `List[str]` | `None` |  |

## Class `StreamingRetryConfig`

Configuration for streaming retry behavior.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_retries` | `int` | `3` |  |
| `base_delay` | `float` | `1.0` |  |
| `max_delay` | `float` | `60.0` |  |
| `backoff_factor` | `float` | `2.0` |  |
| `jitter` | `bool` | `True` |  |
| `auto_retry_on_max_tokens` | `bool` | `True` |  |
| `token_increase_factor` | `float` | `1.5` |  |
| `retry_on_rate_limit` | `bool` | `True` |  |
| `retry_on_server_error` | `bool` | `True` |  |

## Alias `StructuredOutputConfig`

Re-exported from [`parrot.models.StructuredOutputConfig`](API-Reference-parrot.models).

## Class `TokenRetryMixin`

Mixin class to add token retry functionality to any LLM client.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

### Method `TokenRetryMixin.is_token_limit_error`

Check if the error is related to token limits.

`is_token_limit_error(error: Exception) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `error` | `Exception` |  |  |

Returns: `bool`

### Method `TokenRetryMixin.should_retry_with_more_tokens`

Determine if we should retry with increased tokens.

`should_retry_with_more_tokens(current_tokens: int, retry_count: int) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `current_tokens` | `int` |  |  |
| `retry_count` | `int` |  |  |

Returns: `bool`

### Method `TokenRetryMixin.get_increased_token_limit`

Calculate the new token limit for retry.

`get_increased_token_limit(current_tokens: int) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `current_tokens` | `int` |  |  |

Returns: `int`

## Alias `ToolDefinition`

Re-exported from [`parrot.tools.manager.ToolDefinition`](API-Reference-parrot.tools.manager).

## Alias `ToolFormat`

Re-exported from [`parrot.tools.manager.ToolFormat`](API-Reference-parrot.tools.manager).

## Alias `ToolLoopGuard`

Re-exported from [`parrot.clients.tool_loop_guard.ToolLoopGuard`](API-Reference-parrot.clients.tool_loop_guard).

## Alias `ToolLoopGuardConfig`

Re-exported from [`parrot.clients.tool_loop_guard.ToolLoopGuardConfig`](API-Reference-parrot.clients.tool_loop_guard).

## Alias `ToolManager`

Re-exported from [`parrot.tools.manager.ToolManager`](API-Reference-parrot.tools.manager).

## Alias `ToolResult`

Re-exported from [`parrot.tools.abstract.ToolResult`](API-Reference-parrot.tools.abstract).

## Alias `TraceContext`

Re-exported from [`parrot.core.events.lifecycle.TraceContext`](API-Reference-parrot.core.events.lifecycle).

## Alias `TruncatedResponseError`

Re-exported from [`parrot.exceptions.TruncatedResponseError`](API-Reference-parrot.exceptions).

## Alias `bind_active_guard`

Re-exported from [`parrot.clients.tool_loop_guard.bind_active_guard`](API-Reference-parrot.clients.tool_loop_guard).

## Alias `budget_entry`

Re-exported from [`parrot.clients.budget_scope.budget_entry`](API-Reference-parrot.clients.budget_scope).

## Alias `current_agent_name`

Re-exported from [`parrot.observability.context.current_agent_name`](API-Reference-parrot.observability.context).

## Alias `current_session_id`

Re-exported from [`parrot.observability.context.current_session_id`](API-Reference-parrot.observability.context).

## Alias `current_tenant`

Re-exported from [`parrot.observability.context.current_tenant`](API-Reference-parrot.observability.context).

## Alias `current_user_id`

Re-exported from [`parrot.observability.context.current_user_id`](API-Reference-parrot.observability.context).

## Alias `ensure_shared_cost_calculator`

Re-exported from [`parrot.observability.cost.ensure_shared_cost_calculator`](API-Reference-parrot.observability.cost).

## Alias `get_shared_cost_calculator`

Re-exported from [`parrot.observability.cost.get_shared_cost_calculator`](API-Reference-parrot.observability.cost).

## Alias `last_call_cost`

Re-exported from [`parrot.observability.cost.last_call_cost`](API-Reference-parrot.observability.cost).

## Alias `lazy_import`

Re-exported from [`parrot._imports.lazy_import`](API-Reference-parrot._imports).

## Function `register_python_tool`

Register Python REPL tool with a ClaudeAPIClient.

`register_python_tool(client, report_dir: Optional[Path] = None) -> PythonREPLTool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` |  |  | The ClaudeAPIClient instance |
| `report_dir` | `Optional[Path]` | `None` | Directory for saving reports |

Returns: `PythonREPLTool` — The PythonREPLTool instance

## Function `request_scoped_tools`

Bind a method's ``tools=`` argument as a request-only overlay for the duration of the call.

For ``ask()`` / ``ask_stream()`` / ``invoke()`` of a client that declares
``supports_enforced_request_tools``: the tools are listed and dispatched through the
overlay (see :meth:`AbstractClient.bind_request_tools`) and are never registered in the
``ToolManager``, which the client may share with an agent serving other callers.

`request_scoped_tools(method: Callable) -> Callable`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `method` | `Callable` |  |  |

Returns: `Callable`

## Alias `reset_active_guard`

Re-exported from [`parrot.clients.tool_loop_guard.reset_active_guard`](API-Reference-parrot.clients.tool_loop_guard).

## Alias `tool_loop_guard_entry`

Re-exported from [`parrot.clients.tool_loop_guard.tool_loop_guard_entry`](API-Reference-parrot.clients.tool_loop_guard).
