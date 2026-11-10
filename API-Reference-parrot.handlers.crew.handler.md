# parrot.handlers.crew.handler

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-server/src/parrot/handlers/crew/handler.py)

REST API Handler for AgentCrew Management.

Provides endpoints for creating, managing, and deleting agent crews.

## Alias `AgentCrew`

Re-exported from [`parrot.bots.flows.crew.AgentCrew`](API-Reference-parrot.bots.flows.crew).

## Alias `CrewDefinition`

Re-exported from [`parrot.handlers.crew.models.CrewDefinition`](API-Reference-parrot.handlers.crew.models).

## Class `CrewHandler`

REST API Handler for AgentCrew CRUD operations.

This handler manages the lifecycle of crew definitions (Create, Read, Update, Delete).
Execution and runtime management are handled by CrewExecutionHandler.

FEAT-446: every HTTP method requires an authenticated session
(mirrors ``tool_catalog.py:231`` / ``special_nodes.py:74``); tenant
identity for reads/deletes is resolved from the session via
``resolve_session_tenant`` (``handlers/crew/_tenancy.py``), never
trusted from the query string. This is a per-view (class-level
decorator) enforcement mechanism — contrast with ``handlers/
stream.py``'s ``StreamHandler``, which instead relies on
navigator-auth's GLOBAL auth middleware (no exclude-list entry) plus
its own subprotocol pre-auth middleware for the WS route.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `path` | `str` |  |
| `app` | `WebApp` |  |
| `bot_manager` |  | Get bot manager. |

### Method `CrewHandler.configure`

configure.
Configure the CrewHandler in an aiohttp Web Application.
args:
    app (WebApp): aiohttp Web Application instance.
    path (str, optional): route path for Model.
    **kwargs: Additional keyword arguments.

`configure(app: WebApp = None, path: str = None, **kwargs) -> WebApp`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `WebApp` | `None` |  |
| `path` | `str` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `WebApp`

### Method `CrewHandler.upload`

Upload a crew definition from a JSON file.

This endpoint accepts multipart/form-data with a JSON file containing
the crew definition from the visual builder.

Requires an authenticated session (FEAT-446). Note: as of this
writing this method is not wired to any HTTP route (no ``post()``
handler dispatches to it) — the class-level ``@is_authenticated()``
decorator only wraps methods named after HTTP verbs
(``get``/``put``/``delete``/etc.), so it does not apply here; if a
route is added later, it must go through the class-level decorator
pattern (i.e. be named ``post``) rather than a bespoke wrapper.

`upload()`

### Method `CrewHandler.put`

Create a new AgentCrew or update an existing one.

Requires an authenticated session (FEAT-446). Tenant is resolved
from the session via ``resolve_session_tenant`` — a ``tenant``
field in the request body is only honored if it matches the
resolved tenant (otherwise 400); the crew is always created/
updated under the session-resolved tenant, never a client-
declared one (code-review fix: the original FEAT-446 pass
tenant-scoped ``get()``/``delete()`` but left ``put()`` trusting
``crew_def.tenant`` straight from the body, allowing a caller of
any tenant to create/overwrite/delete another tenant's crew by
setting `"tenant"` in the payload).

Request body should contain CrewDefinition:
{
    "name": "research_crew",
    "execution_mode": "sequential|parallel|flow",
    "agents": [...],
    ...
}

`put()`

### Method `CrewHandler.get`

Get crew information.

Requires an authenticated session (FEAT-446). Tenant is resolved
from the session via ``resolve_session_tenant`` — a ``tenant``
query parameter is only honored if it matches the resolved
tenant (otherwise 400).

`get()`

### Method `CrewHandler.delete`

Delete a crew.

Requires an authenticated session (FEAT-446). Tenant is resolved
from the session via ``resolve_session_tenant`` — a ``tenant``
query parameter is only honored if it matches the resolved
tenant (otherwise 400).

`delete()`

## Alias `CrewStorageConflict`

Re-exported from [`parrot.handlers.crew.definition_storage.CrewStorageConflict`](API-Reference-parrot.handlers.crew.definition_storage).

## Alias `CrewStorageUnavailable`

Re-exported from [`parrot.handlers.crew.definition_storage.CrewStorageUnavailable`](API-Reference-parrot.handlers.crew.definition_storage).

## Alias `ExecutionMode`

Re-exported from [`parrot.handlers.crew.models.ExecutionMode`](API-Reference-parrot.handlers.crew.models).

## Alias `apply_google_api_key`

Re-exported from [`parrot.bots.flows.crew.credentials.apply_google_api_key`](API-Reference-parrot.bots.flows.crew.credentials).

## Alias `get_crew_google_api_key`

Re-exported from [`parrot.bots.flows.crew.credentials.get_crew_google_api_key`](API-Reference-parrot.bots.flows.crew.credentials).

## Alias `resolve_session_tenant`

Re-exported from [`parrot.handlers.crew._tenancy.resolve_session_tenant`](API-Reference-parrot.handlers.crew._tenancy).
