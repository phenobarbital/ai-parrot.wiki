# parrot.knowledge.ontology.concept_catalog.http

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/ontology/concept_catalog/http.py)

Concept Catalog HTTP Routes (FEAT-159 TASK-1092).

Provides REST API endpoints under ``/api/ontology/concepts/*`` for concept
catalog operations.

Role enforcement (requires ``navigator-auth``):
- ``topic_curator`` (or higher): read and propose operations.
- ``topic_reviewer`` (or higher): approve and reject.
- ``topic_admin``: deprecate and restore.

All responses use JSON serialisation of Pydantic models.
Error mapping:
- ``SynonymConflictError`` → 409 Conflict
- ``CycleError``           → 422 Unprocessable Entity
- ``InvalidTransitionError`` → 422 Unprocessable Entity
- ``KeyError``              → 404 Not Found
- Other exceptions          → 500 Internal Server Error

## Alias `ConceptCatalogService`

Re-exported from [`parrot.knowledge.ontology.concept_catalog.service.ConceptCatalogService`](API-Reference-parrot.knowledge.ontology.concept_catalog.service).

## Alias `CycleError`

Re-exported from [`parrot.knowledge.ontology.exceptions.CycleError`](API-Reference-parrot.knowledge.ontology.exceptions).

## Alias `InvalidTransitionError`

Re-exported from [`parrot.knowledge.ontology.exceptions.InvalidTransitionError`](API-Reference-parrot.knowledge.ontology.exceptions).

## Alias `SynonymConflictError`

Re-exported from [`parrot.knowledge.ontology.exceptions.SynonymConflictError`](API-Reference-parrot.knowledge.ontology.exceptions).

## Function `approve_concept`

POST /api/ontology/concepts/{id}/transitions/approve — reviewer+ only.

`approve_concept(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Function `deprecate_concept`

POST /api/ontology/concepts/{id}/transitions/deprecate — admin only.

`deprecate_concept(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Function `get_concept`

GET /api/ontology/concepts/{id}

`get_concept(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Function `get_concept_history`

GET /api/ontology/concepts/{id}/history

`get_concept_history(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Function `get_concept_isa`

GET /api/ontology/concepts/{id}/isa — is_a subgraph.

`get_concept_isa(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Function `isa_edge_transition`

POST /api/ontology/concepts/isa/{id}/transitions/{action}

`isa_edge_transition(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Function `list_concepts`

GET /api/ontology/concepts — list concepts for a tenant.

Query params: ``tenant`` (required if not in session), ``state``, ``domain``,
``limit`` (default 50, max 200), ``offset`` (default 0).

`list_concepts(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Attribute `logger`

## Function `modify_concept`

PATCH /api/ontology/concepts/{id} — reviewer+ only.

`modify_concept(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Function `propose_concept`

POST /api/ontology/concepts — propose a new concept.

`propose_concept(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Function `propose_isa_edge`

POST /api/ontology/concepts/isa — propose is_a edge.

`propose_isa_edge(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Function `register_routes`

Register all concept catalog routes on *app*.

`register_routes(app: web.Application, prefix: str = '/api/ontology') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | aiohttp Application instance. |
| `prefix` | `str` | `'/api/ontology'` | URL prefix for the routes (default ``/api/ontology``). |

## Function `reject_concept`

POST /api/ontology/concepts/{id}/transitions/reject — reviewer+ only.

`reject_concept(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Function `restore_concept`

POST /api/ontology/concepts/{id}/transitions/restore — admin only.

`restore_concept(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Function `submit_concept`

POST /api/ontology/concepts/{id}/transitions/submit

`submit_concept(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`
