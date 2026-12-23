# parrot.knowledge.wiki.schema.graph_enrichment

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/schema/graph_enrichment.py)

Metadata-first category enrichment, relation inference, and communities.

## Alias `AbstractClient`

Re-exported from [`parrot.clients.base.AbstractClient`](API-Reference-parrot.clients.base).

## Alias `CategoryRecord`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.CategoryRecord`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `ColumnFact`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.ColumnFact`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `ColumnRef`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.ColumnRef`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `CommunityRecord`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.CommunityRecord`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `Evidence`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.Evidence`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Class `GraphEnricher`

Enrich checked metadata without changing physical identity or access.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `taxonomy` | `Taxonomy` |  |  |
| `limits` | `GraphLimits` |  |  |
| `client` | `AbstractClient \| None` |  |  |
| `model` | `str \| None` |  |  |

### Method `GraphEnricher.enrich`

Enrich a snapshot using bounded metadata only and preserve human facts.

`enrich(candidate: GraphSnapshot, previous: GraphSnapshot | None, *, samples: dict[str, list[dict[str, Any]]] | None = None) -> GraphSnapshot`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate` | `GraphSnapshot` |  |  |
| `previous` | `GraphSnapshot \| None` |  |  |
| `samples` | `dict[str, list[dict[str, Any]]] \| None` | `None` |  |

Returns: `GraphSnapshot`

## Alias `GraphLimits`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphLimits`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `GraphSnapshot`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphSnapshot`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Attribute `MAX_DESCRIPTION_CHARS`

## Alias `NodeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.NodeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `RelationRecord`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.RelationRecord`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `TableNode`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.TableNode`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `Taxonomy`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.Taxonomy`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Function `build_communities`

Project eligible relations into deterministic Louvain communities.

`build_communities(snapshot: GraphSnapshot) -> tuple[CommunityRecord, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `snapshot` | `GraphSnapshot` |  |  |

Returns: `tuple[CommunityRecord, ...]`

## Alias `detect_communities`

Re-exported from [`parrot.knowledge.graphindex.communities.detect_communities`](API-Reference-parrot.knowledge.graphindex.communities).

## Alias `encode_column_id`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.encode_column_id`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Function `infer_relations`

Infer bounded typed key pairs with evidence and explicit ambiguity.

`infer_relations(tables: tuple[TableNode, ...], taxonomy: Taxonomy, limits: GraphLimits) -> tuple[RelationRecord, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tables` | `tuple[TableNode, ...]` |  |  |
| `taxonomy` | `Taxonomy` |  |  |
| `limits` | `GraphLimits` |  |  |

Returns: `tuple[RelationRecord, ...]`

## Function `snapshot_digest`

Produce a stable digest without storing raw samples or prompts.

`snapshot_digest(snapshot: GraphSnapshot, communities: tuple[CommunityRecord, ...]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `snapshot` | `GraphSnapshot` |  |  |
| `communities` | `tuple[CommunityRecord, ...]` |  |  |

Returns: `str`

## Function `snapshot_enrichment_current`

Whether a published snapshot's enrichment uses the current taxonomy, model, and prompt version.

`snapshot_enrichment_current(snapshot: GraphSnapshot, taxonomy: Taxonomy, model: str | None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `snapshot` | `GraphSnapshot` |  | The published graph snapshot. |
| `taxonomy` | `Taxonomy` |  | The configured taxonomy; only its ``version`` is read. |
| `model` | `str \| None` |  | The configured enrichment model. |

Returns: `bool` — False when the snapshot's taxonomy version differs, otherwise whether every table's LLM evidence names this model and the current prompt version.
