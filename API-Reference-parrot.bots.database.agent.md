# parrot.bots.database.agent

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/database/agent.py)

DatabaseAgent — LLM-backed unified agent with structured output.

Inherits from BasicAgent, delegates all database operations to toolkits,
and uses QueryResponse structured output for every ask() call.

## Alias `AIMessage`

Re-exported from [`parrot.models.AIMessage`](API-Reference-parrot.models).

## Alias `AbstractStore`

Re-exported from [`parrot.stores.abstract.AbstractStore`](API-Reference-parrot.stores.abstract).

## Alias `BaseBot`

Re-exported from [`parrot.bots.base.BaseBot`](API-Reference-parrot.bots.base).

## Alias `BasicAgent`

Re-exported from [`parrot.bots.agent.BasicAgent`](API-Reference-parrot.bots.agent).

## Alias `CacheManager`

Re-exported from [`parrot.bots.database.cache.CacheManager`](API-Reference-parrot.bots.database.cache).

## Alias `CachePartitionConfig`

Re-exported from [`parrot.bots.database.cache.CachePartitionConfig`](API-Reference-parrot.bots.database.cache).

## Alias `CompletionUsage`

Re-exported from [`parrot.models.CompletionUsage`](API-Reference-parrot.models).

## Class `DatabaseAgent`

Unified database agent backed by BasicAgent + QueryResponse structured output.

Inherits composable prompt layers, LLM lifecycle, and tool management
from BasicAgent.  Database toolkits handle actual DB I/O; the internal
DatabaseAgentToolkit exposes formatting helpers as LLM tools.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `'DatabaseAgent'` | Agent display name. |
| `toolkits` | `Optional[List[DatabaseToolkit]]` | `None` | List of ``DatabaseToolkit`` instances. |
| `default_user_role` | `UserRole` | `UserRole.DATA_ANALYST` | Fallback role when none is provided/inferred. |
| `vector_store` | `Optional[AbstractStore]` | `None` | Optional vector store for cache similarity search. |
| `redis_url` | `Optional[str]` | `None` | Optional Redis URL for cache persistence. |
| `retry_config` | `Optional[QueryRetryConfig]` | `None` | Optional query retry configuration. |
| `cache_ttl_by_completeness` | `Optional[Dict[int, int]]` | `None` |  |
| `schema_plane` | `Any` | `None` | Optional schema plane service or directory path. |
| `graph_runtime` | `GraphQueryRuntime \| None` | `None` | Optional host-owned ``GraphQueryRuntime``. Selects graph mode, which is exclusive with ``toolkits`` and ``schema_plane``: only the five governed ``graphdb_*`` tools are registered, no legacy cache, router, retry or CRUD path runs, and the agent closes the runtime. ``user_role`` and ``context`` never grant authorization. |
| `**kwargs` | `Any` | `{}` | Forwarded to ``BasicAgent.__init__``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `max_tokens` | `int` |  |
| `toolkits` | `List[DatabaseToolkit]` |  |
| `cache_manager` | `Optional[CacheManager]` |  |
| `query_router` | `Optional[SchemaQueryRouter]` |  |

### Method `DatabaseAgent.configure`

Configure the agent: create cache partitions, start toolkits,
register tools with the router, and instantiate the internal toolkit.

Validation steps (FEAT-172) run after all toolkits are started but
before ``self._internal_toolkit`` is assigned:

1. **Prefix presence** — raises ``ValueError`` if any toolkit's
   ``tool_prefix`` is ``None`` or ``""``; every database toolkit
   must declare a non-empty prefix.
2. **Prefix shape** — raises ``ValueError`` if any toolkit's
   ``tool_prefix`` does not match ``^[A-Za-z][A-Za-z0-9_]*$``;
   a non-identifier-safe prefix would produce tool names rejected
   by LLM providers.
3. **Collision detection** — raises ``ValueError`` if two toolkits
   expose the same fully-qualified tool name (detected via
   ``list_tool_names()``); the error names both conflicting classes.

On any validation failure ``self._internal_toolkit`` remains ``None``.
Callers must construct a fresh ``DatabaseAgent`` instance after a
``ValueError`` — a failed agent must not be re-used.

In graph mode none of the above runs: only the five ``graphdb_*`` tools
are registered before delegating to the base configuration. A failed or
cancelled graph setup closes the runtime and re-raises.

`configure(app: Any = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` | `None` | Optional application context (unused, for API compatibility). |

Raises:

- `RuntimeError` — If graph mode is reconfigured after its runtime closed.
- `ValueError` — If a toolkit's ``tool_prefix`` is empty or ``None``.
- `ValueError` — If a toolkit's ``tool_prefix`` is not identifier-safe.
- `ValueError` — If two toolkits register the same fully-qualified tool
name.

### Method `DatabaseAgent.cleanup`

Stop all toolkits, close the cache manager, then run base cleanup.

The database-specific resources (toolkit asyncdb pools + the
``CacheManager``'s Redis pool and owned vector-store engine) are torn
down first, then ``super().cleanup()`` releases the resources owned by
the base agent — LLM client/session, ``self.store``, knowledge bases,
and MCP client sessions. Each phase is isolated so a failure in one
does not prevent the others from running (teardown must not raise).

In graph mode the graph runtime and the base resources are released
exactly once, however many times (or concurrently) this is called.

`cleanup() -> None`

### Method `DatabaseAgent.create_system_prompt`

Build the system prompt using the database-specific PromptBuilder layers.

Delegates to the parent's implementation when available; otherwise builds
the prompt directly from ``_prompt_builder`` (test-stub compatibility).

`create_system_prompt(**kwargs: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` | Template variables forwarded to the prompt builder (e.g., ``database``, ``intent``, ``schema_summary``). |

Returns: `str` — Rendered system prompt string.

### Method `DatabaseAgent.get_default_components`

Return default output components for a user role.

Delegates to the module-level helper so the result is identical.

`get_default_components(user_role: UserRole) -> OutputComponent`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_role` | `UserRole` |  | The role to look up. |

Returns: `OutputComponent` — ``OutputComponent`` flags appropriate for that role.

### Method `DatabaseAgent.ask`

Process a database query using registered toolkits and the LLM.

Role resolution (three-tier):
  1. Explicit ``user_role`` parameter
  2. Inferred from query intent by the router
  3. ``default_user_role`` fallback

In graph mode the request goes to the parent agent reasoning path with
only the governed tools: no router, retry loop or direct execution.
``user_role`` and ``output_components`` are ignored, and ``database`` and
``context`` are informational text that grants no authorization.

`ask(question: str, user_role: Optional[UserRole] = None, database: Optional[str] = None, context: Optional[str] = None, output_components: Optional[Union[str, OutputComponent]] = None, output_format: Optional[Any] = None, session_id: Optional[str] = None, user_id: Optional[str] = None, structured_output: Optional[Any] = None, output_mode: Optional[OutputMode] = None, **kwargs: Any) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  | Natural-language query or SQL. Named ``question`` to honor the universal ``AbstractBot.ask`` contract (the HTTP handler and every sibling bot call ``ask(question=...)``); aliased internally to ``query`` for the SQL-centric logic below. |
| `user_role` | `Optional[UserRole]` | `None` | Explicit role override (highest priority). |
| `database` | `Optional[str]` | `None` | Explicit toolkit identifier. |
| `context` | `Optional[str]` | `None` | Additional context string injected into the prompt. |
| `output_components` | `Optional[Union[str, OutputComponent]]` | `None` | Desired output components (flags or comma-separated string). |
| `output_format` | `Optional[Any]` | `None` | Unused; reserved for future formatting options. |
| `session_id` | `Optional[str]` | `None` | Session identifier for memory tracking. |
| `user_id` | `Optional[str]` | `None` | User identifier. |
| `structured_output` | `Optional[Any]` | `None` | Override the default ``QueryResponse`` structured output. |
| `output_mode` | `Optional[OutputMode]` | `None` | Override the default ``OutputMode.SQL_ANALYSIS`` envelope mode. Pass ``OutputMode.STRUCTURED_TABLE`` to route the ``QueryDataset`` and ``QueryResponse.explanation`` through ``StructuredTableRenderer`` instead of the SQL artifact card path. |
| `**kwargs` | `Any` | `{}` | Forwarded to the LLM client. |

Returns: `AIMessage` — ``AIMessage`` with the formatted response and unpacked ``QueryResponse``.

### Method `DatabaseAgent.conversation`

Conversation method — delegates to ``ask()``.

`conversation(question: str, **kwargs: Any) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `AIMessage`

### Method `DatabaseAgent.invoke`

Invoke method — delegates to ``ask()``, except for internal LLM calls.

`invoke(question: str, **kwargs: Any) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `AIMessage`

### Method `DatabaseAgent.ask_stream`

Streaming ask — yields single response (streaming not yet implemented).

`ask_stream(question: str, **kwargs: Any)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `**kwargs` | `Any` | `{}` |  |

## Alias `DatabaseAgentToolkit`

Re-exported from [`parrot.bots.database.toolkits.DatabaseAgentToolkit`](API-Reference-parrot.bots.database.toolkits).

## Alias `DatabaseToolkit`

Re-exported from [`parrot.bots.database.toolkits.base.DatabaseToolkit`](API-Reference-parrot.bots.database.toolkits.base).

## Alias `GraphQueryRuntime`

Re-exported from [`parrot.knowledge.wiki.schema.graph_runtime.GraphQueryRuntime`](API-Reference-parrot.knowledge.wiki.schema.graph_runtime).

## Alias `LayerPriority`

Re-exported from [`parrot.bots.prompts.layers.LayerPriority`](API-Reference-parrot.bots.prompts.layers).

## Alias `OutputComponent`

Re-exported from [`parrot.bots.database.models.OutputComponent`](API-Reference-parrot.bots.database.models).

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Alias `PromptBuilder`

Re-exported from [`parrot.bots.prompts.builder.PromptBuilder`](API-Reference-parrot.bots.prompts.builder).

## Alias `PromptLayer`

Re-exported from [`parrot.bots.prompts.layers.PromptLayer`](API-Reference-parrot.bots.prompts.layers).

## Alias `QueryResponse`

Re-exported from [`parrot.bots.database.models.QueryResponse`](API-Reference-parrot.bots.database.models).

## Alias `QueryRetryConfig`

Re-exported from [`parrot.bots.database.retries.QueryRetryConfig`](API-Reference-parrot.bots.database.retries).

## Alias `RenderPhase`

Re-exported from [`parrot.bots.prompts.layers.RenderPhase`](API-Reference-parrot.bots.prompts.layers).

## Alias `RetryContext`

Re-exported from [`parrot.bots.database.retries.RetryContext`](API-Reference-parrot.bots.database.retries).

## Alias `SchemaQueryRouter`

Re-exported from [`parrot.bots.database.router.SchemaQueryRouter`](API-Reference-parrot.bots.database.router).

## Alias `StructuredOutputConfig`

Re-exported from [`parrot.models.outputs.StructuredOutputConfig`](API-Reference-parrot.models.outputs).

## Alias `UserRole`

Re-exported from [`parrot.bots.database.models.UserRole`](API-Reference-parrot.bots.database.models).

## Alias `attach_structured_artifact`

Re-exported from [`parrot.outputs.a2ui.artifacts.attach_structured_artifact`](API-Reference-parrot.outputs.a2ui.artifacts).

## Alias `components_from_string`

Re-exported from [`parrot.bots.database.models.components_from_string`](API-Reference-parrot.bots.database.models).

## Alias `get_default_components`

Re-exported from [`parrot.bots.database.models.get_default_components`](API-Reference-parrot.bots.database.models).

## Alias `in_internal_llm_call`

Re-exported from [`parrot.bots.internal_call.in_internal_llm_call`](API-Reference-parrot.bots.internal_call).

## Alias `with_call_caller`

Re-exported from [`parrot.datacatalog.caller.with_call_caller`](API-Reference-parrot.datacatalog.caller).

## Alias `with_call_identity`

Re-exported from [`parrot.bots.base.with_call_identity`](API-Reference-parrot.bots.base).
