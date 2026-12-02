# parrot.handlers.crew.execution_history_handler

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-server/src/parrot/handlers/crew/execution_history_handler.py)

REST API Handler for AgentCrew Saved Execution History (FEAT-307).

Exposes list/detail/replay/schedule/delete operations over saved crew
executions, backed by ``SavedExecutionService``.

## Class `CrewExecutionHistoryHandler`

REST API Handler for saved crew execution history, replay, and scheduling.

Thin HTTP layer over ``SavedExecutionService`` — all orchestration logic
(storage reads, crew resolution, scheduler calls) lives in the service;
this handler only parses requests, calls the service, and maps
exceptions to HTTP responses.

FEAT-446: every HTTP method requires an authenticated session
(mirrors ``tool_catalog.py:231`` / ``special_nodes.py:74``); tenant
identity is resolved from the session via ``resolve_session_tenant``
(``handlers/crew/_tenancy.py``), the single source inside
``_get_tenant_user`` — never trusted from body/query directly.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `path` | `str` |  |
| `app` | `WebApp` |  |
| `service` | `SavedExecutionService` | Lazily build the ``SavedExecutionService`` from app-level dependencies. |

### Method `CrewExecutionHistoryHandler.configure`

`configure(app: WebApp = None, path: str = None, **kwargs) -> WebApp`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `WebApp` | `None` |  |
| `path` | `str` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `WebApp`

### Method `CrewExecutionHistoryHandler.get`

List executions, or return execution detail if `execution_id` is set.

`get()`

### Method `CrewExecutionHistoryHandler.post`

Replay or schedule a saved execution, per the `{action}` path segment.

`post()`

### Method `CrewExecutionHistoryHandler.delete`

Delete a saved execution.

`delete()`

## Alias `CrewNotFoundError`

Re-exported from [`parrot.handlers.crew.saved_execution_service.CrewNotFoundError`](API-Reference-parrot.handlers.crew.saved_execution_service).

## Alias `CrewStorageConflict`

Re-exported from [`parrot.handlers.crew.definition_storage.CrewStorageConflict`](API-Reference-parrot.handlers.crew.definition_storage).

## Alias `CrewStorageUnavailable`

Re-exported from [`parrot.handlers.crew.definition_storage.CrewStorageUnavailable`](API-Reference-parrot.handlers.crew.definition_storage).

## Alias `ExecutionFilter`

Re-exported from [`parrot.handlers.crew.models.ExecutionFilter`](API-Reference-parrot.handlers.crew.models).

## Alias `ExecutionNotFoundError`

Re-exported from [`parrot.handlers.crew.saved_execution_service.ExecutionNotFoundError`](API-Reference-parrot.handlers.crew.saved_execution_service).

## Alias `ReplayValidationError`

Re-exported from [`parrot.handlers.crew.saved_execution_service.ReplayValidationError`](API-Reference-parrot.handlers.crew.saved_execution_service).

## Alias `SavedExecutionService`

Re-exported from [`parrot.handlers.crew.saved_execution_service.SavedExecutionService`](API-Reference-parrot.handlers.crew.saved_execution_service).

## Alias `ScheduleRequest`

Re-exported from [`parrot.handlers.crew.models.ScheduleRequest`](API-Reference-parrot.handlers.crew.models).

## Alias `SchedulerUnavailableError`

Re-exported from [`parrot.handlers.crew.saved_execution_service.SchedulerUnavailableError`](API-Reference-parrot.handlers.crew.saved_execution_service).

## Alias `get_result_storage`

Re-exported from [`parrot.bots.flows.core.storage.backends.get_result_storage`](API-Reference-parrot.bots.flows.core.storage.backends).

## Alias `resolve_session_tenant`

Re-exported from [`parrot.handlers.crew._tenancy.resolve_session_tenant`](API-Reference-parrot.handlers.crew._tenancy).
