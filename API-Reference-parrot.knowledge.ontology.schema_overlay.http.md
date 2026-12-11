# parrot.knowledge.ontology.schema_overlay.http

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/ontology/schema_overlay/http.py)

Schema Overlay HTTP Routes (FEAT-159 TASK-1097).

Provides REST API endpoints under ``/api/ontology/schema/*`` for schema overlay
operations.  All routes require the ``ontology_schema_admin`` role.

Error mapping:
- ``DryRunFailedError`` → 422 with ``dry_run_report`` in body.
- ``InvalidTransitionError`` → 422 Unprocessable Entity.
- ``KeyError`` → 404 Not Found.
- Other exceptions → 500 Internal Server Error.

## Alias `DryRunFailedError`

Re-exported from [`parrot.knowledge.ontology.exceptions.DryRunFailedError`](API-Reference-parrot.knowledge.ontology.exceptions).

## Alias `InvalidTransitionError`

Re-exported from [`parrot.knowledge.ontology.exceptions.InvalidTransitionError`](API-Reference-parrot.knowledge.ontology.exceptions).

## Alias `SchemaOverlayService`

Re-exported from [`parrot.knowledge.ontology.schema_overlay.service.SchemaOverlayService`](API-Reference-parrot.knowledge.ontology.schema_overlay.service).

## Function `dry_run_overlay_endpoint`

GET /api/ontology/schema/{id}/dry-run — run validation without approving.

`dry_run_overlay_endpoint(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Function `get_overlay`

GET /api/ontology/schema/{id}

`get_overlay(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Function `list_overlays`

GET /api/ontology/schema — list pending overlays for tenant.

`list_overlays(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Attribute `logger`

## Function `overlay_transition`

POST /api/ontology/schema/{id}/transitions/{action}

`overlay_transition(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Function `propose_overlay`

POST /api/ontology/schema — propose a new schema overlay.

`propose_overlay(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Function `register_routes`

Register all schema overlay routes on *app*.

`register_routes(app: web.Application, prefix: str = '/api/ontology') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | aiohttp Application instance. |
| `prefix` | `str` | `'/api/ontology'` | URL prefix (default ``/api/ontology``). |
