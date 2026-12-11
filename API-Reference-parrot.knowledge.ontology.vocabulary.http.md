# parrot.knowledge.ontology.vocabulary.http

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/ontology/vocabulary/http.py)

Read-only HTTP routes of the ontology vocabulary store (FEAT-824).

## Alias `OntologyNotFound`

Re-exported from [`parrot.knowledge.ontology.vocabulary.exceptions.OntologyNotFound`](API-Reference-parrot.knowledge.ontology.vocabulary.exceptions).

## Alias `OntologyVersionNotFound`

Re-exported from [`parrot.knowledge.ontology.vocabulary.exceptions.OntologyVersionNotFound`](API-Reference-parrot.knowledge.ontology.vocabulary.exceptions).

## Alias `build_snapshot`

Re-exported from [`parrot.knowledge.ontology.vocabulary.snapshot.build_snapshot`](API-Reference-parrot.knowledge.ontology.vocabulary.snapshot).

## Function `get_export`

GET {prefix}/vocabularies/{ontology_id}/export[?as_of=N&fmt=turtle|jsonld].

`get_export(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Function `get_snapshot`

GET {prefix}/vocabularies/{ontology_id}/snapshot[?version=N] → the SQLite file, built on demand and cached.

`get_snapshot(request: web.Request) -> web.StreamResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.StreamResponse`

## Function `get_version`

GET {prefix}/vocabularies/{ontology_id}/version → {"ontology_id", "version", "checksum"}.

`get_version(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Attribute `logger`

## Function `register_routes`

Register the three routes; handlers read request.app['ontology_store'].

`register_routes(app: web.Application, prefix: str = '/api/ontology') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  |  |
| `prefix` | `str` | `'/api/ontology'` |  |

## Alias `resolve_ontology_settings`

Re-exported from [`parrot.knowledge.ontology.vocabulary.settings.resolve_ontology_settings`](API-Reference-parrot.knowledge.ontology.vocabulary.settings).
