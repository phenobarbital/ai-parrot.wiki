# parrot.outputs.a2ui.runtime.adapters

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/outputs/a2ui/runtime/adapters.py)

Concrete adapters over ``ToolManager``/``ConversationMemory`` (spec §3 Module 3).

``ToolManagerExecutor`` and ``ConversationMemorySurfaceStore`` are the real
implementations of the ``FunctionExecutor``/``SurfaceStateStore``/
``PendingCallRegistry`` ``Protocol``s declared in
:mod:`parrot.outputs.a2ui.runtime`. They live under ``runtime/`` but DO touch
``parrot.tools``/``parrot.memory`` — the G8 one-way import rule is preserved
by importing those modules **lazily, inside method bodies** (never at module
level). :data:`typing.TYPE_CHECKING` is used only for type-hint purposes,
which is erased at runtime.

## Class `ConversationMemorySurfaceStore`

``SurfaceStateStore`` + ``PendingCallRegistry`` over ``ConversationHistory.metadata``.

One class implements both Protocols because both pieces of state are
session-scoped and there is no dedicated metadata API on
``ConversationMemory`` — everything goes through
``get_history()``/``update_history()`` (read-modify-write).

Concurrency (spec §7 "Concurrencia en memoria"): ``RedisConversation``
exposes no atomic compare-and-set/pipeline primitive for a partial
metadata update (verified: no ``pipeline``/``WATCH``/transaction method
on ``parrot/memory/redis.py``). This adapter therefore serializes
read-modify-write with a per-``session_id`` ``asyncio.Lock``. This is a
**process-local** mitigation only — it does not protect a multi-worker
deployment where two processes race the same session concurrently. See
the completion note for the escalation.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `memory` | `ConversationMemory` |  | The conversation memory backend. |
| `user_id` | `str` |  | The user id — required to resolve a ``ConversationHistory`` (``ConversationMemory.get_history`` takes ``user_id`` positionally; the ``SurfaceStateStore``/``PendingCallRegistry`` Protocols only carry ``session_id``, so ``user_id`` is bound at construction time. Construct one instance per request/user.). |
| `chatbot_id` | `str \| None` | `None` | Optional chatbot id, passed through to ``get_history``. |

### Method `ConversationMemorySurfaceStore.get`

`get(session_id: str, surface_id: str) -> SurfaceState | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `surface_id` | `str` |  |  |

Returns: `SurfaceState | None`

### Method `ConversationMemorySurfaceStore.put`

`put(session_id: str, state: SurfaceState) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `state` | `SurfaceState` |  |  |

### Method `ConversationMemorySurfaceStore.delete`

`delete(session_id: str, surface_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `surface_id` | `str` |  |  |

### Method `ConversationMemorySurfaceStore.add`

`add(session_id: str, record: FunctionCallRecord) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `record` | `FunctionCallRecord` |  |  |

### Method `ConversationMemorySurfaceStore.resolve`

`resolve(session_id: str, function_call_id: str, value: Any, error: dict | None) -> FunctionCallRecord | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `function_call_id` | `str` |  |  |
| `value` | `Any` |  |  |
| `error` | `dict \| None` |  |  |

Returns: `FunctionCallRecord | None`

### Method `ConversationMemorySurfaceStore.list_undelivered`

Non-destructive peek: live pending calls not yet delivered to the renderer.

`list_undelivered(session_id: str) -> list[FunctionCallRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |

Returns: `list[FunctionCallRecord]`

### Method `ConversationMemorySurfaceStore.mark_delivered`

Mark a pending call as delivered, without resolving/removing it.

`mark_delivered(session_id: str, function_call_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `function_call_id` | `str` |  |  |

## Class `ToolManagerExecutor`

``FunctionExecutor`` over a ``ToolManager`` (spec G1/G7).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_manager` | `ToolManager` |  | The agent's tool registry. |

### Method `ToolManagerExecutor.call`

Execute ``name`` via ``ToolManager.execute_tool``, always passing ``permission_context``.

`call(name: str, args: dict[str, Any], ctx: A2UICallContext) -> ToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | The tool/function name to invoke. |
| `args` | `dict[str, Any]` |  | Arguments for the call. |
| `ctx` | `A2UICallContext` |  | The A2UI call context; ``ctx.permission_context`` is the *only* authorization barrier (spec G7 — every ToolManager tool is invocable, opt-out only via ``a2ui_hidden``). |

Returns: `ToolResult` — A normalized :class:`~parrot.tools.abstract.ToolResult` — even when ``ToolManager.execute_tool`` returned a raw, unwrapped value (the ``ToolDefinition``/``@tool`` path).

### Method `ToolManagerExecutor.list_functions`

Return catalog-shaped :class:`FunctionDefinition`\ s for every registered tool.

Mechanical derivation only — UAX #31 name sanitization, cross-source
collision detection, and the final ``export_functions()`` merge with
the Basic Catalog's own functions are TASK-2571's job
(``catalog/export.py``). ``a2ui_hidden``/``a2ui_requires_user_activation``
are read defensively via ``getattr`` (default ``False``) since
TASK-2571 is what actually adds those ``AbstractTool`` attributes —
until then this is a no-op, and no tool is ever excluded here.

Deliberately does NOT exclude the ``ToolDefinition`` (``@tool``)
path here — spec G7's resolved Open Question is "every
``ToolManager`` tool is invocable, no opt-in", proven end-to-end by
`test_e2e_http_call_agent_function` against a real ``@tool``
function. ``ToolManager.execute_tool()`` bypassing
``permission_context`` on that path is a known, logged, pre-existing
gap in ``ToolManager`` itself (see :meth:`call`), not something this
adapter can silently narrow without contradicting the spec's own
resolved design — see TASK-2570's completion note and this feature's
docs (§4 Security posture) for the escalation.

`list_functions() -> list[FunctionDefinition]`

Returns: `list[FunctionDefinition]`
