# parrot.knowledge.ontology.pages

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/ontology/pages.py)

Hydrate graph documents from wiki, procedure and schema plane pages (FEAT-1008, spec Module 4).

## Class `HydrationResult`

Hydrated rows and their availability outcome, consumed by both callers.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `rows` | `list[dict[str, Any]]` |  |  |
| `degraded` | `bool` | `False` |  |

## Alias `MergedOntology`

Re-exported from [`parrot.knowledge.ontology.schema.MergedOntology`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `PlaneDef`

Re-exported from [`parrot.knowledge.ontology.schema.PlaneDef`](API-Reference-parrot.knowledge.ontology.schema).

## Class `PlanePageResolver`

Fill documents whose entity declares a ``plane_ref`` property from page planes.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ontology` | `MergedOntology` |  |  |
| `base_dir` | `Path` |  |  |

### Method `PlanePageResolver.hydrate`

Return copied rows with plane content and an explicit degradation flag.

A row is considered when its `_id` ('<collection>/<key>') belongs to a collection
with a `plane_ref` property, that property holds a str, and `body` is absent or
empty. The value is split with split_namespaced_id (verified: wiki/context.py:55);
a value with no plane part is an error.

kind 'wiki': open once with open_namespace_store(..., read_only=True)
  (verified: wiki/federation.py:368).
kind 'schema': open once with SchemaPlaneService.from_dir(path, read_only=True)
  (verified: wiki/schema/service.py:72) and use its PUBLIC .store (:85).

Both kinds use one get_page(ref, include_body=True) path (wiki/store.py:940).
Canonical schema page ids need no lookup or rendering. If get_page does not find
a schema shorthand, call service.lookup(ref) solely to resolve its page_id, then
get_page(page_id). An ambiguous list or missing page is an error. LookupResult
has page_id but no title/body (schema/models.py:60); do not render it. The stored
schema page already contains DDL, columns and relations (schema/render.py:142-160).
Read title/body with row.get(); use summary when body is empty. Schema, procedure
and ordinary wiki pages share this field projection and non-overwrite policy.

Sets title and body, and source = the reference; never overwrites a non-empty
field. Unknown plane name, missing page, or a failing required plane →
PlaneUnavailableError. FileNotFoundError and StalePlaneError from the opener count
as a failing plane. A failing optional plane leaves its content fields unchanged,
adds page_unavailable=True and sets HydrationResult.degraded=True for the batch.
A successful batch returns degraded=False. No input row is mutated.

`hydrate(rows: list[dict[str, Any]]) -> HydrationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rows` | `list[dict[str, Any]]` |  |  |

Returns: `HydrationResult`

### Method `PlanePageResolver.close`

Close each opened backing store exactly once, including schema service.store.

`close() -> None`

## Alias `PlaneUnavailableError`

Re-exported from [`parrot.knowledge.ontology.federated_store.PlaneUnavailableError`](API-Reference-parrot.knowledge.ontology.federated_store).
