# parrot.knowledge.wiki.schema.graph_retrieval

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/schema/graph_retrieval.py)

Authorized retrieval and bounded join-path discovery for schema graphs.

## Alias `CategoryRecord`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.CategoryRecord`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `ColumnFact`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.ColumnFact`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `ColumnGrant`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.ColumnGrant`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `ColumnRef`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.ColumnRef`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `CommunityRecord`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.CommunityRecord`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `Evidence`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.Evidence`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `FacetStatus`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.FacetStatus`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `GraphAccess`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphAccess`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `GraphContext`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphContext`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `GraphError`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphError`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `GraphLimits`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphLimits`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Class `GraphRetriever`

Filter before ranking/context construction and preserve one snapshot.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `SchemaStore` |  |  |
| `limits` | `GraphLimits` |  |  |

### Method `GraphRetriever.retrieve`

Return one authorized context or a sanitized clarification result.

`retrieve(request: RetrievalRequest, access: GraphAccess) -> GraphContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `RetrievalRequest` |  |  |
| `access` | `GraphAccess` |  |  |

Returns: `GraphContext`

### Method `GraphRetriever.describe`

Return filtered metadata while making unknown and forbidden IDs indistinguishable.

`describe(table_id: str, access: GraphAccess) -> TableNode`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `table_id` | `str` |  |  |
| `access` | `GraphAccess` |  |  |

Returns: `TableNode`

## Alias `GraphSnapshot`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphSnapshot`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `RelationRecord`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.RelationRecord`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `RetrievalRequest`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.RetrievalRequest`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `SchemaStore`

Re-exported from [`parrot.knowledge.wiki.schema.store.SchemaStore`](API-Reference-parrot.knowledge.wiki.schema.store).

## Alias `TableNode`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.TableNode`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `TableRef`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.TableRef`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `decode_table_id`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.decode_table_id`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `encode_column_id`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.encode_column_id`](API-Reference-parrot.knowledge.wiki.schema.graph_models).
