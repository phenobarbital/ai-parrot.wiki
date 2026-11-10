# parrot.knowledge.manuals.graph_loader

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/manuals/graph_loader.py)

Publish the manual catalog into the tenant ontology graph (FEAT-601 M9).

Only manual-owned collections are reconciled. Technician collections are
never read, pruned or deleted here; tips are re-linked afterwards.

## Attribute `ENTITY_COLLECTIONS`

Type: `dict[str, str]`

## Attribute `ENTITY_KEYS`

Type: `dict[str, str]`

## Class `EdgeSpec`

One deterministic edge the projection intends to exist.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `collection` | `str` |  |  |
| `source_collection` | `str` |  |  |
| `source_key` | `str` |  |  |
| `target_collection` | `str` |  |  |
| `target_key` | `str` |  |  |
| `properties` | `dict[str, Any]` |  |  |
| `origin` | `Literal['manual']` | `'manual'` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `source_id` | `str` | Return the full collection/key identifier of the source. |
| `target_id` | `str` | Return the full collection/key identifier of the target. |

### Method `EdgeSpec.document`

Render the Arango edge document with its generic identity triple.

`document() -> dict[str, Any]`

Returns: `dict[str, Any]`

## Class `GraphPublicationReport`

What one publication attempt achieved; ``published`` only follows read-back.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `published` | `bool` | `False` |  |
| `nodes_upserted` | `dict[str, int]` |  |  |
| `edges_created` | `int` | `0` |  |
| `edges_removed` | `int` | `0` |  |
| `deactivated` | `dict[str, list[str]]` |  |  |
| `missing_nodes` | `list[str]` |  |  |
| `missing_edges` | `list[str]` |  |  |
| `errors` | `list[str]` |  |  |
| `tip_relink` | `Optional[RelinkReport]` | `None` |  |

### Method `GraphPublicationReport.complete`

Return false for publication errors, missing graph records, or failed relinking.

`complete() -> bool`

Returns: `bool`

## Attribute `LIST_PROPERTIES`

Type: `frozenset[str]`

## Alias `ManualCard`

Re-exported from [`parrot.knowledge.manuals.models.ManualCard`](API-Reference-parrot.knowledge.manuals.models).

## Alias `ManualCardDataSource`

Re-exported from [`parrot.knowledge.manuals.datasource.ManualCardDataSource`](API-Reference-parrot.knowledge.manuals.datasource).

## Alias `ManualCatalogStore`

Re-exported from [`parrot.knowledge.manuals.catalog.ManualCatalogStore`](API-Reference-parrot.knowledge.manuals.catalog).

## Class `ManualGraphLoader`

Reconcile manual-owned collections; never touches technician collections.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `catalog` | `ManualCatalogStore` |  |  |
| `graph_store` | `Any` |  |  |
| `tenant_manager` | `Any` | `None` |  |
| `datasource` | `Optional[ManualCardDataSource]` | `None` |  |
| `ontology_dir` | `str \| Path \| None` | `None` |  |
| `domain` | `str` | `PROCEDURES_DOMAIN` |  |

### Method `ManualGraphLoader.context`

Resolve and cache the procedures tenant context.

`context() -> TenantContext`

Returns: `TenantContext`

### Method `ManualGraphLoader.startup_check`

Fail fast when the procedures ontology domain is not loaded.

`startup_check() -> None`

### Method `ManualGraphLoader.desired_edges`

Build deterministic owned edges, collapsing duplicate endpoint pairs.

`desired_edges(snapshot: dict[str, list[dict[str, Any]]]) -> list[EdgeSpec]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `snapshot` | `dict[str, list[dict[str, Any]]]` |  |  |

Returns: `list[EdgeSpec]`

### Method `ManualGraphLoader.publish_all`

Snapshot, reconcile owned graph records, verify them, then relink revised manuals.

`publish_all() -> GraphPublicationReport`

Returns: `GraphPublicationReport`

### Method `ManualGraphLoader.publish`

Publish through full-catalog reconciliation so other manuals are retained.

`publish(card: ManualCard) -> GraphPublicationReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `ManualCard` |  |  |

Returns: `GraphPublicationReport`

### Method `ManualGraphLoader.retract`

Soft-delete a manual's projected owned vertices and their owned incident edges.

`retract(manual_id: str) -> GraphPublicationReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manual_id` | `str` |  |  |

Returns: `GraphPublicationReport`

## Alias `OWNED_EDGE_COLLECTIONS`

Re-exported from [`parrot.knowledge.manuals.domain.OWNED_EDGE_COLLECTIONS`](API-Reference-parrot.knowledge.manuals.domain).

## Alias `OWNED_VERTEX_COLLECTIONS`

Re-exported from [`parrot.knowledge.manuals.domain.OWNED_VERTEX_COLLECTIONS`](API-Reference-parrot.knowledge.manuals.domain).

## Alias `PROCEDURES_DOMAIN`

Re-exported from [`parrot.knowledge.manuals.domain.PROCEDURES_DOMAIN`](API-Reference-parrot.knowledge.manuals.domain).

## Alias `ProceduresDomainNotLoaded`

Re-exported from [`parrot.knowledge.manuals.domain.ProceduresDomainNotLoaded`](API-Reference-parrot.knowledge.manuals.domain).

## Attribute `RELATIONAL_FIELDS`

Type: `frozenset[str]`

## Alias `RelinkReport`

Re-exported from [`parrot.knowledge.manuals.tips.RelinkReport`](API-Reference-parrot.knowledge.manuals.tips).

## Attribute `SEED_ORDER`

Type: `tuple[str, ...]`

## Alias `TECHNICIAN_COLLECTIONS`

Re-exported from [`parrot.knowledge.manuals.domain.TECHNICIAN_COLLECTIONS`](API-Reference-parrot.knowledge.manuals.domain).

## Alias `TenantContext`

Re-exported from [`parrot.knowledge.ontology.schema.TenantContext`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `default_tenant_manager`

Re-exported from [`parrot.knowledge.manuals.domain.default_tenant_manager`](API-Reference-parrot.knowledge.manuals.domain).

## Attribute `logger`

## Alias `relink_tips`

Re-exported from [`parrot.knowledge.manuals.tips.relink_tips`](API-Reference-parrot.knowledge.manuals.tips).

## Alias `resolve_context`

Re-exported from [`parrot.knowledge.manuals.domain.resolve_context`](API-Reference-parrot.knowledge.manuals.domain).
