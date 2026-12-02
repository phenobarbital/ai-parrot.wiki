# parrot.bots.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/bots/base.py)

BaseBot - Concrete implementation of AbstractBot.

This module provides BaseBot, a concrete implementation of the AbstractBot
abstract base class. It implements all required abstract methods.

## Alias `AIMessage`

Re-exported from [`parrot.models.AIMessage`](API-Reference-parrot.models).

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Alias `AfterInvokeEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AfterInvokeEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `AgentStatus`

Re-exported from [`parrot.models.status.AgentStatus`](API-Reference-parrot.models.status).

## Class `BaseBot`

Base Bot implementation providing concrete implementations of
abstract methods defined in AbstractBot.

This is the recommended base class for creating custom bots. It provides
full implementations of ask, ask_stream, invoke, and conversation methods
with support for:
- Vector store context retrieval
- Knowledge base integration
- Conversation history management
- Tool usage (agentic mode)
- Multiple output formats
- Security and prompt injection detection

Subclasses can override these methods to customize behavior or use them
as-is for standard bot functionality.

### Method `BaseBot.conversation`

Conversation method with vector store and history integration.

.. deprecated::
    ``conversation()`` is deprecated and will be removed in a future
    release. Use :meth:`ask` instead — it provides the same retrieval
    pipeline plus tool support, prompt-injection sanitization, and
    long-term memory hooks.

`conversation(question: str, session_id: Optional[str] = None, user_id: Optional[str] = None, search_type: str = 'similarity', search_kwargs: dict = None, metric_type: Optional[str] = None, use_vector_context: bool = True, use_conversation_history: bool = True, return_sources: bool = True, return_context: bool = False, memory: Optional[Callable] = None, ensemble_config: dict = None, mode: str = 'adaptive', ctx: Optional[RequestContext] = None, output_mode: OutputMode = OutputMode.DEFAULT, format_kwargs: dict = None, system_prompt: Optional[str] = None, use_tools: Optional[bool] = None, trace_context=None, **kwargs) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  | The user's question |
| `session_id` | `Optional[str]` | `None` | Session identifier for conversation history |
| `user_id` | `Optional[str]` | `None` | User identifier |
| `search_type` | `str` | `'similarity'` | Type of search to perform ('similarity', 'mmr', 'ensemble') |
| `search_kwargs` | `dict` | `None` | Additional search parameters |
| `metric_type` | `Optional[str]` | `None` | Metric type for vector search (e.g., 'EUCLIDEAN_DISTANCE', 'EUCLIDEAN') |
| `use_vector_context` | `bool` | `True` | Whether to retrieve context from vector store |
| `use_conversation_history` | `bool` | `True` | Whether to use conversation history |
| `return_sources` | `bool` | `True` |  |
| `return_context` | `bool` | `False` |  |
| `memory` | `Optional[Callable]` | `None` |  |
| `ensemble_config` | `dict` | `None` |  |
| `mode` | `str` | `'adaptive'` |  |
| `ctx` | `Optional[RequestContext]` | `None` |  |
| `output_mode` | `OutputMode` | `OutputMode.DEFAULT` |  |
| `format_kwargs` | `dict` | `None` |  |
| `system_prompt` | `Optional[str]` | `None` |  |
| `use_tools` | `Optional[bool]` | `None` | Explicit tool switch for this call. ``None`` (default) lets ``mode`` decide; ``True``/``False`` overrides it, with the same contract as :meth:`ask` (``False`` sends no function declarations and drops the tool-dependent prompt layers). |
| `trace_context` |  | `None` |  |
| `**kwargs` |  | `{}` | Additional arguments for LLM |

Returns: `AIMessage` — The response from the LLM

### Method `BaseBot.chat`

Alias for conversation method for backward compatibility.

`chat(*args, **kwargs) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Returns: `AIMessage`

### Method `BaseBot.invoke`

Simplified conversation method with adaptive mode and conversation history.

`invoke(question: str, session_id: Optional[str] = None, user_id: Optional[str] = None, use_conversation_history: bool = True, memory: Optional[Callable] = None, ctx: Optional[RequestContext] = None, response_model: Optional[Type[BaseModel]] = None, **kwargs) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  | The user's question |
| `session_id` | `Optional[str]` | `None` | Session identifier for conversation history |
| `user_id` | `Optional[str]` | `None` | User identifier |
| `use_conversation_history` | `bool` | `True` | Whether to use conversation history |
| `memory` | `Optional[Callable]` | `None` | Optional memory callable override |
| `ctx` | `Optional[RequestContext]` | `None` |  |
| `response_model` | `Optional[Type[BaseModel]]` | `None` |  |
| `**kwargs` |  | `{}` | Additional arguments for LLM |

Returns: `AIMessage` — The response from the LLM

### Method `BaseBot.ask`

Ask method with tools always enabled and output formatting support.

`ask(question: str, session_id: Optional[str] = None, user_id: Optional[str] = None, search_type: str = 'similarity', search_kwargs: dict = None, metric_type: Optional[str] = None, use_vector_context: bool = True, use_conversation_history: bool = True, return_sources: bool = True, memory: Optional[Callable] = None, ensemble_config: dict = None, ctx: Optional[RequestContext] = None, permission_context: Optional[Any] = None, a2ui_surface_state: Optional[Any] = None, structured_output: Optional[Union[Type[BaseModel], StructuredOutputConfig]] = None, system_prompt: Optional[str] = None, output_mode: OutputMode = OutputMode.DEFAULT, format_kwargs: dict = None, use_tools: bool = True, trace_context=None, tenant: Optional[str] = None, **kwargs) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  | The user's question |
| `session_id` | `Optional[str]` | `None` | Session identifier for conversation history |
| `user_id` | `Optional[str]` | `None` | User identifier |
| `search_type` | `str` | `'similarity'` | Type of search to perform ('similarity', 'mmr', 'ensemble') |
| `search_kwargs` | `dict` | `None` | Additional search parameters |
| `metric_type` | `Optional[str]` | `None` | Metric type for vector search |
| `use_vector_context` | `bool` | `True` | Whether to retrieve context from vector store |
| `use_conversation_history` | `bool` | `True` | Whether to use conversation history |
| `return_sources` | `bool` | `True` | Whether to return sources in response |
| `memory` | `Optional[Callable]` | `None` | Optional memory handler |
| `ensemble_config` | `dict` | `None` | Configuration for ensemble search |
| `ctx` | `Optional[RequestContext]` | `None` | Request context |
| `permission_context` | `Optional[Any]` | `None` |  |
| `a2ui_surface_state` | `Optional[Any]` | `None` | Optional ``SurfaceState`` for the A2UI turn that produced ``question`` (FEAT-469 spec §3 Module 8, G3) — e.g. from ``DispatchResult.surface_state`` when the turn came from ``A2UIRuntime.dispatch``. Made available to tools during this call via a reserved ``_a2ui_surface_state`` kwarg (``AbstractTool.execute`` pops it); never sent to the LLM. |
| `structured_output` | `Optional[Union[Type[BaseModel], StructuredOutputConfig]]` | `None` | Structured output configuration or model |
| `system_prompt` | `Optional[str]` | `None` | System prompt to append to the generated system prompt |
| `output_mode` | `OutputMode` | `OutputMode.DEFAULT` | Output formatting mode ('default', 'terminal', 'html', 'json') |
| `format_kwargs` | `dict` | `None` | Additional kwargs for formatter (show_metadata, show_sources, etc.) |
| `use_tools` | `bool` | `True` |  |
| `trace_context` |  | `None` |  |
| `tenant` | `Optional[str]` | `None` | Per-tenant skill scope (FEAT-707); consumed here, never forwarded. Ignored by bots without SkillRegistryMixin. |
| `**kwargs` |  | `{}` | Additional arguments for LLM |

Returns: `AIMessage` — AIMessage or formatted output based on output_mode

### Method `BaseBot.ask_stream`

Stream responses using the same preparation logic as :meth:`ask`.

``use_tools`` follows the :meth:`ask` contract: ``False`` sends no
function declarations and drops the tool-dependent prompt layers.

`ask_stream(question: str, session_id: Optional[str] = None, user_id: Optional[str] = None, search_type: str = 'similarity', search_kwargs: dict = None, metric_type: Optional[str] = None, use_vector_context: bool = True, use_conversation_history: bool = True, return_sources: bool = True, memory: Optional[Callable] = None, ensemble_config: dict = None, ctx: Optional[RequestContext] = None, permission_context: Optional[Any] = None, structured_output: Optional[Union[Type[BaseModel], StructuredOutputConfig]] = None, output_mode: OutputMode = OutputMode.DEFAULT, system_prompt: Optional[str] = None, use_tools: bool = True, trace_context=None, tenant: Optional[str] = None, **kwargs) -> AsyncIterator[Union[str, AIMessage]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `session_id` | `Optional[str]` | `None` |  |
| `user_id` | `Optional[str]` | `None` |  |
| `search_type` | `str` | `'similarity'` |  |
| `search_kwargs` | `dict` | `None` |  |
| `metric_type` | `Optional[str]` | `None` |  |
| `use_vector_context` | `bool` | `True` |  |
| `use_conversation_history` | `bool` | `True` |  |
| `return_sources` | `bool` | `True` |  |
| `memory` | `Optional[Callable]` | `None` |  |
| `ensemble_config` | `dict` | `None` |  |
| `ctx` | `Optional[RequestContext]` | `None` |  |
| `permission_context` | `Optional[Any]` | `None` |  |
| `structured_output` | `Optional[Union[Type[BaseModel], StructuredOutputConfig]]` | `None` |  |
| `output_mode` | `OutputMode` | `OutputMode.DEFAULT` |  |
| `system_prompt` | `Optional[str]` | `None` |  |
| `use_tools` | `bool` | `True` |  |
| `trace_context` |  | `None` |  |
| `tenant` | `Optional[str]` | `None` | Per-tenant skill scope (FEAT-707); consumed here, never forwarded. Ignored by bots without SkillRegistryMixin. |
| `**kwargs` |  | `{}` |  |

Returns: `AsyncIterator[Union[str, AIMessage]]`

## Alias `BeforeInvokeEvent`

Re-exported from [`parrot.core.events.lifecycle.events.BeforeInvokeEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `BudgetExhausted`

Re-exported from [`parrot.core.exceptions.BudgetExhausted`](API-Reference-parrot.core.exceptions).

## Alias `CacheableSegment`

Re-exported from [`parrot.bots.prompts.segments.CacheableSegment`](API-Reference-parrot.bots.prompts.segments).

## Class `CallIdentityTokens`

Context tokens created while binding one bot call's identity.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `agent` | `Token` |  |
| `tenant` | `Optional[Token]` |  |

## Alias `CompletionUsage`

Re-exported from [`parrot.models.CompletionUsage`](API-Reference-parrot.models).

## Alias `ConversationTurn`

Re-exported from [`parrot.memory.ConversationTurn`](API-Reference-parrot.memory).

## Alias `InvokeFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.InvokeFailedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `MemoryEvent`

Re-exported from [`parrot.memory.agent_memory.models.MemoryEvent`](API-Reference-parrot.memory.agent_memory.models).

## Alias `MemoryRequestScope`

Re-exported from [`parrot.memory.agent_memory.models.MemoryRequestScope`](API-Reference-parrot.memory.agent_memory.models).

## Alias `OUTPUT_SYSTEM_PROMPT`

Re-exported from [`parrot.bots.prompts.OUTPUT_SYSTEM_PROMPT`](API-Reference-parrot.bots.prompts).

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Alias `RequestContext`

Re-exported from [`parrot.utils.helpers.RequestContext`](API-Reference-parrot.utils.helpers).

## Class `RequestToolPreparation`

Request-local tool/output options a bot decides before a streamed LLM call is built (FEAT-931).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `use_tools` | `bool` |  |  |
| `structured_output` | `Any` | `None` |  |
| `request_tools` | `Optional[List[Any]]` | `None` |  |
| `prompt_addition` | `Optional[str]` | `None` |  |
| `route` | `Optional[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `use_tools` | `bool` |  | Effective tool switch for this call (drives ``tools_enabled`` and the client kwarg). |
| `structured_output` | `Any` | `None` | Structured-output request to forward; the caller's value when unchanged. |
| `request_tools` | `Optional[List[Any]]` | `None` | Request-only tools sent as the client ``tools=`` overlay. ``None`` = send no overlay key. |
| `prompt_addition` | `Optional[str]` | `None` | Extra system-prompt text for this call (e.g. a dataset catalog line), or ``None``. |
| `route` | `Optional[str]` | `None` | Label of the decision (a ``str``, or a ``str`` Enum such as PandasAgent's ``DataToolRoute``), or ``None`` when no routing ran. The base ``ask_stream()`` does not read it; subclasses may branch on it. |

## Alias `StructuredOutputConfig`

Re-exported from [`parrot.models.StructuredOutputConfig`](API-Reference-parrot.models).

## Alias `TraceContext`

Re-exported from [`parrot.core.events.lifecycle.TraceContext`](API-Reference-parrot.core.events.lifecycle).

## Alias `bind_memory_exposure`

Re-exported from [`parrot.memory.agent_memory.runtime.bind_memory_exposure`](API-Reference-parrot.memory.agent_memory.runtime).

## Alias `bind_memory_scope`

Re-exported from [`parrot.memory.agent_memory.runtime.bind_memory_scope`](API-Reference-parrot.memory.agent_memory.runtime).

## Alias `bind_tool_event_capture`

Re-exported from [`parrot.memory.agent_memory.attribution.bind_tool_event_capture`](API-Reference-parrot.memory.agent_memory.attribution).

## Alias `current_agent_name`

Re-exported from [`parrot.observability.context.current_agent_name`](API-Reference-parrot.observability.context).

## Alias `current_memory_key_id`

Re-exported from [`parrot.observability.context.current_memory_key_id`](API-Reference-parrot.observability.context).

## Alias `current_session_id`

Re-exported from [`parrot.observability.context.current_session_id`](API-Reference-parrot.observability.context).

## Alias `current_tenant`

Re-exported from [`parrot.observability.context.current_tenant`](API-Reference-parrot.observability.context).

## Alias `current_user_id`

Re-exported from [`parrot.observability.context.current_user_id`](API-Reference-parrot.observability.context).

## Alias `finalize_a2ui_response`

Re-exported from [`parrot.outputs.a2ui.emission.finalize_a2ui_response`](API-Reference-parrot.outputs.a2ui.emission).

## Alias `flush_tool_events`

Re-exported from [`parrot.memory.agent_memory.attribution.flush_tool_events`](API-Reference-parrot.memory.agent_memory.attribution).

## Alias `note_memory_exposure`

Re-exported from [`parrot.memory.agent_memory.attribution.note_memory_exposure`](API-Reference-parrot.memory.agent_memory.attribution).

## Alias `reset_memory_exposure`

Re-exported from [`parrot.memory.agent_memory.runtime.reset_memory_exposure`](API-Reference-parrot.memory.agent_memory.runtime).

## Alias `reset_memory_scope`

Re-exported from [`parrot.memory.agent_memory.runtime.reset_memory_scope`](API-Reference-parrot.memory.agent_memory.runtime).

## Alias `reset_tool_event_capture`

Re-exported from [`parrot.memory.agent_memory.attribution.reset_tool_event_capture`](API-Reference-parrot.memory.agent_memory.attribution).

## Function `with_call_identity`

Bind agent and tenant identity around a coroutine entry point.

`with_call_identity(method: Callable[..., Any]) -> Callable[..., Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `method` | `Callable[..., Any]` |  |  |

Returns: `Callable[..., Any]`
