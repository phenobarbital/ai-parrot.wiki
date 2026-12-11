# parrot.outputs.a2ui.runtime

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/outputs/a2ui/runtime/__init__.py)

A2UI Agent Functions runtime (FEAT-469) — pure protocol, no agent imports.

Receives already-deserialized R->A envelopes, dispatches them, and returns
A->R envelopes. Never imports ``parrot.bots``/``parrot.clients``/
``parrot.tools``/``parrot.memory`` at module level (G8): it receives a
``FunctionExecutor`` and a ``SurfaceStateStore``/``PendingCallRegistry`` by
injection instead. The concrete adapters over ``ToolManager``/
``ConversationMemory`` land in TASK-2570 (``runtime/adapters.py``).

## Alias `A2UICallContext`

Re-exported from [`parrot.outputs.a2ui.runtime.models.A2UICallContext`](API-Reference-parrot.outputs.a2ui.runtime.models).

## Alias `A2UIErrorCode`

Re-exported from [`parrot.outputs.a2ui.runtime.models.A2UIErrorCode`](API-Reference-parrot.outputs.a2ui.runtime.models).

## Alias `A2UIRuntime`

Re-exported from [`parrot.outputs.a2ui.runtime.dispatch.A2UIRuntime`](API-Reference-parrot.outputs.a2ui.runtime.dispatch).

## Alias `DispatchResult`

Re-exported from [`parrot.outputs.a2ui.runtime.models.DispatchResult`](API-Reference-parrot.outputs.a2ui.runtime.models).

## Alias `FunctionCallRecord`

Re-exported from [`parrot.outputs.a2ui.runtime.models.FunctionCallRecord`](API-Reference-parrot.outputs.a2ui.runtime.models).

## Class `FunctionExecutor`

Adapter over an agent's tool registry (production: ``ToolManagerExecutor``).

### Method `FunctionExecutor.call`

Execute a registered function by name and return its ``ToolResult``.

`call(name: str, args: dict[str, Any], ctx: A2UICallContext) -> ToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `args` | `dict[str, Any]` |  |  |
| `ctx` | `A2UICallContext` |  |  |

Returns: `ToolResult`

### Method `FunctionExecutor.list_functions`

Return the catalog-shaped definitions of every callable function.

`list_functions() -> list[FunctionDefinition]`

Returns: `list[FunctionDefinition]`

## Class `PendingCallRegistry`

Adapter tracking agent->renderer calls awaiting correlation.

### Method `PendingCallRegistry.add`

Register a pending call.

`add(session_id: str, record: FunctionCallRecord) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `record` | `FunctionCallRecord` |  |  |

### Method `PendingCallRegistry.resolve`

Resolve (and remove) a pending call. ``None`` if unknown/expired.

`resolve(session_id: str, function_call_id: str, value: Any, error: dict | None) -> FunctionCallRecord | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `function_call_id` | `str` |  |  |
| `value` | `Any` |  |  |
| `error` | `dict \| None` |  |  |

Returns: `FunctionCallRecord | None`

## Alias `SurfaceState`

Re-exported from [`parrot.outputs.a2ui.runtime.models.SurfaceState`](API-Reference-parrot.outputs.a2ui.runtime.models).

## Class `SurfaceStateStore`

Adapter storing the last known ``dataModel`` per surface.

### Method `SurfaceStateStore.get`

Return the stored :class:`SurfaceState`, if any.

`get(session_id: str, surface_id: str) -> SurfaceState | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `surface_id` | `str` |  |  |

Returns: `SurfaceState | None`

### Method `SurfaceStateStore.put`

Persist (overwrite) a surface's state.

`put(session_id: str, state: SurfaceState) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `state` | `SurfaceState` |  |  |

### Method `SurfaceStateStore.delete`

Remove a surface's stored state.

`delete(session_id: str, surface_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `surface_id` | `str` |  |  |

## Alias `error_envelope`

Re-exported from [`parrot.outputs.a2ui.runtime.models.error_envelope`](API-Reference-parrot.outputs.a2ui.runtime.models).
