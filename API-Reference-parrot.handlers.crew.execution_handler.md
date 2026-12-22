# parrot.handlers.crew.execution_handler

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/handlers/crew/execution_handler.py)

## Alias `AgentCrew`

Re-exported from [`parrot.bots.flows.crew.AgentCrew`](API-Reference-parrot.bots.flows.crew).

## Class `CrewExecutionHandler`

REST API Handler for running Crew execution and monitoring.

Responsibilities:
- Execute Crews (POST /api/v1/crews)
- Monitor Job Status (PATCH /api/v1/crews?job_id=...)
- List Active/Completed Jobs (GET /api/v1/crews?mode=...)
- Detailed Agent Status (GET /api/v1/crews/{job_id}/{crew_id})
- Interact with Running Crews (POST /api/v1/crews/{job_id}/{crew_id}/ask)

FEAT-446: every HTTP method requires an authenticated session
(mirrors ``tool_catalog.py:231`` / ``special_nodes.py:74``); tenant
identity for execution is resolved from the session via
``resolve_session_tenant`` (``handlers/crew/_tenancy.py``), never
trusted from the request body.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `path` | `str` |  |
| `app` | `WebApp` |  |
| `job_manager` | `JobManager` |  |
| `bot_manager` |  | Get bot manager. |

### Method `CrewExecutionHandler.configure_job_manager`

Configure and start job manager.

`configure_job_manager(app: WebApp)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `WebApp` |  |  |

### Method `CrewExecutionHandler.start_cleanup_task`

Start background cleanup for finished jobs/crews if needed.

`start_cleanup_task(app: WebApp)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `WebApp` |  |  |

### Method `CrewExecutionHandler.configure`

`configure(app: WebApp = None, path: str = None, **kwargs) -> WebApp`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `WebApp` | `None` |  |
| `path` | `str` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `WebApp`

### Method `CrewExecutionHandler.get`

Handle GET requests:
1. List active/completed jobs (query params: mode=active_jobs|completed_jobs)
2. Get specific job/crew/agent details (path params)

Requires an authenticated session (FEAT-446). Job/crew lookups
and listings are scoped to the caller's session-resolved tenant
(code-review fix — the original FEAT-446 pass only tenant-scoped
``execute_crew()``; job status/results/listing were left
reachable across tenants once anonymous access was closed).

`get()`

### Method `CrewExecutionHandler.patch`

Handle PATCH requests:
1. Get Job Status (Legacy/Generic endpoint) via query param `job_id`

Requires an authenticated session (FEAT-446). Job status is
scoped to the caller's session-resolved tenant (code-review fix
— see ``get()``'s docstring for the same note).

`patch()`

### Method `CrewExecutionHandler.put`

Handle PUT requests:
1. Ask/Summary (Path params)

Requires an authenticated session (FEAT-446). The interaction
target is scoped to the caller's session-resolved tenant
(code-review fix — see ``get()``'s docstring for the same note).

`put()`

### Method `CrewExecutionHandler.post`

Handle POST requests:
1. Execute Crew (Root path)

`post()`

### Method `CrewExecutionHandler.execute_crew`

Logic to initialize and run a crew execution job.

Requires an authenticated session (FEAT-446). Tenant is resolved
from the session via ``resolve_session_tenant`` — this supersedes
the former "tenant is required" 400: the session resolves the
tenant even when the body omits it (or rejects with 403 when
unresolvable in SaaS mode). A ``tenant`` in the body is only
honored if it matches the resolved tenant (otherwise 400).

`execute_crew(data: Dict[str, Any])`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

## Alias `CrewStorageConflict`

Re-exported from [`parrot.handlers.crew.definition_storage.CrewStorageConflict`](API-Reference-parrot.handlers.crew.definition_storage).

## Alias `CrewStorageUnavailable`

Re-exported from [`parrot.handlers.crew.definition_storage.CrewStorageUnavailable`](API-Reference-parrot.handlers.crew.definition_storage).

## Alias `ExecutionMode`

Re-exported from [`parrot.handlers.crew.models.ExecutionMode`](API-Reference-parrot.handlers.crew.models).

## Alias `JobManager`

Re-exported from [`parrot.handlers.jobs.JobManager`](API-Reference-parrot.handlers.jobs).

## Alias `JobStatus`

Re-exported from [`parrot.handlers.crew.models.JobStatus`](API-Reference-parrot.handlers.crew.models).

## Alias `resolve_session_tenant`

Re-exported from [`parrot.handlers.crew._tenancy.resolve_session_tenant`](API-Reference-parrot.handlers.crew._tenancy).

## Alias `with_request_caller`

Re-exported from [`parrot.handlers.caller_context.with_request_caller`](API-Reference-parrot.handlers.caller_context).
