# parrot.knowledge.wiki.schema.graph_service

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/schema/graph_service.py)

Explicit graph catalog build and refresh orchestration.

## Alias `BigQueryGraphAdapter`

Re-exported from [`parrot.knowledge.wiki.schema.graph_adapters.BigQueryGraphAdapter`](API-Reference-parrot.knowledge.wiki.schema.graph_adapters).

## Alias `CatalogScan`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.CatalogScan`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `ConnectionSpec`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.ConnectionSpec`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Class `DatabaseGraphService`

Host-only graph administration; never exposed as an ``AbstractToolkit``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `SchemaStore` |  | Authoritative graph store. |
| `connections` | `tuple[ConnectionSpec, ...]` |  | Host-owned connection definitions. |
| `limits` | `GraphLimits` |  | Non-overridable catalog and execution limits. |
| `enricher` | `GraphEnricher` |  | Metadata enrichment boundary. |

### Method `DatabaseGraphService.build`

Build a graph explicitly and publish it with one CAS operation.

`build(connection_id: str, *, sample_policy: SamplePolicy, access: GraphAccess) -> RefreshReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `connection_id` | `str` |  |  |
| `sample_policy` | `SamplePolicy` |  |  |
| `access` | `GraphAccess` |  |  |

Returns: `RefreshReport`

### Method `DatabaseGraphService.refresh`

Refresh selected metadata while preserving unvisited and failed objects.

`refresh(connection_id: str, *, table_ids: tuple[str, ...] = (), sample_policy: SamplePolicy, access: GraphAccess) -> RefreshReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `connection_id` | `str` |  |  |
| `table_ids` | `tuple[str, ...]` | `()` |  |
| `sample_policy` | `SamplePolicy` |  |  |
| `access` | `GraphAccess` |  |  |

Returns: `RefreshReport`

### Method `DatabaseGraphService.annotate_table`

Publish one revision carrying a human description and/or category annotation.

Host-only. Validates that the table exists in the published snapshot, that every category id
exists in the snapshot categories or the taxonomy, that the author is 1–64 printable characters after
stripping, that the description is a non-empty single paragraph (no blank line) of at most
MAX_DESCRIPTION_CHARS, and that every support ref names a table or column of the same partition (default:
the table id plus all of its column ids). At least one of description/category_ids is required.

`annotate_table(connection_id: str, table_id: str, *, author: str, description: str | None = None, category_ids: tuple[str, ...] | None = None, support_refs: tuple[str, ...] | None = None) -> RefreshReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `connection_id` | `str` |  | Configured connection whose published graph is annotated. |
| `table_id` | `str` |  | Canonical table node id inside that partition. |
| `author` | `str` |  | Host-side author label (stripped, 1–64 printable characters) recorded in the human evidence detail. |
| `description` | `str \| None` | `None` | New human description, or None to leave the description unchanged. |
| `category_ids` | `tuple[str, ...] \| None` | `None` | Categories to mark as human-assigned, or None to leave categories unchanged. |
| `support_refs` | `tuple[str, ...] \| None` | `None` | Table/column ids the description depends on; defaults to the whole table. |

Returns: `RefreshReport` — The publication report of the new revision.

Raises:

- `GraphError` — ``invalid_request`` on invalid input, ``stale_context`` on a generation mismatch,
or the store's revision conflict when another publication won.

### Method `DatabaseGraphService.close`

Close only adapters owned by this service.

`close() -> None`

## Alias `Evidence`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.Evidence`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `GraphAccess`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphAccess`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `GraphEnricher`

Re-exported from [`parrot.knowledge.wiki.schema.graph_enrichment.GraphEnricher`](API-Reference-parrot.knowledge.wiki.schema.graph_enrichment).

## Alias `GraphError`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphError`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `GraphLimits`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphLimits`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `GraphSnapshot`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphSnapshot`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `MAX_DESCRIPTION_CHARS`

Re-exported from [`parrot.knowledge.wiki.schema.graph_enrichment.MAX_DESCRIPTION_CHARS`](API-Reference-parrot.knowledge.wiki.schema.graph_enrichment).

## Alias `PgGraphAdapter`

Re-exported from [`parrot.knowledge.wiki.schema.graph_adapters.PgGraphAdapter`](API-Reference-parrot.knowledge.wiki.schema.graph_adapters).

## Alias `RefreshReport`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.RefreshReport`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `RelationRecord`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.RelationRecord`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `SamplePolicy`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.SamplePolicy`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `SchemaStore`

Re-exported from [`parrot.knowledge.wiki.schema.store.SchemaStore`](API-Reference-parrot.knowledge.wiki.schema.store).

## Alias `TableNode`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.TableNode`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `decode_table_id`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.decode_table_id`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `encode_column_id`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.encode_column_id`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `snapshot_digest`

Re-exported from [`parrot.knowledge.wiki.schema.graph_enrichment.snapshot_digest`](API-Reference-parrot.knowledge.wiki.schema.graph_enrichment).

## Alias `snapshot_enrichment_current`

Re-exported from [`parrot.knowledge.wiki.schema.graph_enrichment.snapshot_enrichment_current`](API-Reference-parrot.knowledge.wiki.schema.graph_enrichment).
