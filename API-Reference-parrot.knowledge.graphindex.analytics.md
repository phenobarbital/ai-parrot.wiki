# parrot.knowledge.graphindex.analytics

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/graphindex/analytics.py)

Analytics + Report stage for GraphIndex.

Computes centrality metrics to identify "god-nodes", ranks cross-domain
``mentions`` edges by confidence to surface surprising connections, and
generates a deterministic ``GRAPH_REPORT.md`` for agent consumption.

v1 uses deterministic templates only.  The ``llm_polish`` flag is accepted
but is a no-op; LLM-polished reports are planned for v1.5.

## Class `AnalyticsResult`

Results from graph analytics computation.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `god_nodes` | `list[dict]` | `list()` | Top-K nodes by centrality.  Each dict contains ``node_id``, ``title``, ``kind``, ``betweenness``, ``eigenvector`` (actually PageRank; key kept for compat). |
| `surprising_connections` | `list[dict]` | `list()` | Cross-domain ``mentions`` edges ranked by confidence (descending).  Each dict contains ``source_id``, ``target_id``, ``confidence``, ``source_kind``, ``target_kind``. |
| `suggested_questions` | `list[str]` | `list()` | Generated question strings derived from templates. |
| `communities` | `CommunitiesResult \| None` | `None` | Optional FEAT-191/FEAT-401 community partition result (Leiden or Louvain). When set, ``generate_report`` renders an additional ``## Communities`` section. |
| `knowledge_gaps` | `KnowledgeGaps \| None` | `None` | Optional FEAT-215 knowledge gap detection result. When set, ``generate_report`` renders an additional ``## Knowledge Gaps`` section. |
| `dismissed` | `DismissedInsights \| None` | `None` |  |
| `inter_community` | `InterCommunityGraph \| None` | `None` | Optional FEAT-401 inter-community meta-graph (community-to-community relations). Populated by the builder after community detection — ``compute_analytics`` does not compute it itself since it needs the ``CommunitiesResult`` in addition to the graph. When set and non-empty, ``generate_report`` renders an additional ``## Inter-Community Relations`` section. |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `god_nodes` | `list[dict]` | `field(default_factory=list)` |  |
| `surprising_connections` | `list[dict]` | `field(default_factory=list)` |  |
| `suggested_questions` | `list[str]` | `field(default_factory=list)` |  |
| `communities` | `CommunitiesResult \| None` | `None` |  |
| `knowledge_gaps` | `KnowledgeGaps \| None` | `None` |  |
| `dismissed` | `DismissedInsights \| None` | `None` |  |
| `inter_community` | `InterCommunityGraph \| None` | `None` |  |

## Alias `CommunitiesResult`

Re-exported from [`parrot.knowledge.graphindex.communities.CommunitiesResult`](API-Reference-parrot.knowledge.graphindex.communities).

## Class `DismissedInsights`

Tracks dismissed insight IDs. Session-scoped (not persisted to DB).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `dismissed_ids` | `set[str]` |  | Set of insight IDs that have been marked as reviewed/dismissed by the user. |

### Method `DismissedInsights.serialize_dismissed_ids`

Serialize dismissed_ids as a sorted list for JSON compatibility.

`serialize_dismissed_ids(v: set[str]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` | `set[str]` |  |  |

Returns: `list[str]`

## Alias `EdgeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.EdgeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `InterCommunityGraph`

Re-exported from [`parrot.knowledge.graphindex.inter_community.InterCommunityGraph`](API-Reference-parrot.knowledge.graphindex.inter_community).

## Class `KnowledgeGaps`

Aggregated knowledge gap report.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `isolated_nodes` | `list[dict]` |  | Nodes with very few connections (degree <= threshold), indicating under-explored concepts. |
| `sparse_communities` | `list[dict]` |  | Communities with low internal cohesion, suggesting weakly-connected topic clusters. |
| `bridge_nodes` | `list[dict]` |  | Nodes connecting many distinct communities; high-value linking concepts. |

## Alias `NodeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.NodeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `Provenance`

Re-exported from [`parrot.knowledge.graphindex.schema.Provenance`](API-Reference-parrot.knowledge.graphindex.schema).

## Attribute `REPORT_FILENAME`

## Class `SurpriseFactors`

Decomposed explanation of why a connection is surprising.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `cross_community` | `bool` | `False` | True when source and target belong to different Louvain communities (+3 score). |
| `cross_type` | `bool` | `False` | True when source and target have different NodeKind values. |
| `type_distance` | `int` | `0` | Distance between node kinds: 1 = adjacent pair, 2 = distant pair. |
| `peripheral_hub` | `bool` | `False` | True when a low-degree peripheral node is connected to a high-degree hub (+2 score). |
| `weak_but_present` | `bool` | `False` | True when edge confidence is below 0.5 — surprising given low certainty (+1 score). |
| `high_confidence` | `bool` | `False` | True when edge confidence is >= 0.7 — a confident inferred cross-domain link (+1 score). |
| `composite_score` | `int` | `0` | Sum of all contributing signal scores; connections with score < 3 are filtered out. |

## Alias `UniversalEdge`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalEdge`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Function `compute_analytics`

Compute centrality metrics and rank cross-domain connections.

`compute_analytics(graph: rustworkx.PyDiGraph, nodes: list[UniversalNode], edges: list[UniversalEdge], top_k: int = 10) -> AnalyticsResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `graph` | `rustworkx.PyDiGraph` |  | The assembled ``rustworkx.PyDiGraph`` instance.  Node payloads must be dicts with at least ``node_id``, ``kind``, and ``title`` keys. |
| `nodes` | `list[UniversalNode]` |  | All ``UniversalNode`` objects in the graph (used for question generation). |
| `edges` | `list[UniversalEdge]` |  | All ``UniversalEdge`` objects (used to rank surprising connections from ``mentions`` edges). |
| `top_k` | `int` | `10` | Number of top results to return for god-nodes and surprising connections. |

Returns: `AnalyticsResult` — An ``AnalyticsResult`` with god-nodes, surprising connections, suggested questions, and knowledge gaps.

## Function `dismiss_insight`

Mark an insight as dismissed.

Creates a ``DismissedInsights`` container if one does not yet exist on
the analytics result, then adds ``insight_id`` to the dismissed set.

Insight IDs follow these conventions:
- Surprising connections: ``f"surprise:{conn['source_id']}:{conn['target_id']}"``
- Isolated nodes: ``f"isolated:{node['node_id']}"``
- Sparse communities: ``f"sparse:{community['community_id']}"``
- Bridge nodes: ``f"bridge:{node['node_id']}"``

`dismiss_insight(analytics: AnalyticsResult, insight_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `analytics` | `AnalyticsResult` |  | The ``AnalyticsResult`` to update in place. |
| `insight_id` | `str` |  | The stable ID of the insight to dismiss. |

## Function `find_bridge_nodes`

Find nodes that bridge multiple distinct communities.

A bridge node is one whose neighbors span at least ``min_communities``
distinct Louvain communities. These nodes are critical connectors
and represent important cross-domain knowledge links.

`find_bridge_nodes(graph: rustworkx.PyDiGraph, nodes: list[UniversalNode], communities_result: CommunitiesResult | None, min_communities: int = 3) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `graph` | `rustworkx.PyDiGraph` |  | The assembled PyDiGraph. |
| `nodes` | `list[UniversalNode]` |  | All ``UniversalNode`` objects in the graph. |
| `communities_result` | `CommunitiesResult \| None` |  | A ``CommunitiesResult`` from FEAT-191 Louvain community detection. |
| `min_communities` | `int` | `3` | Minimum number of distinct neighbor communities required to classify a node as a bridge. Defaults to 3. |

Returns: `list[dict]` — List of dicts, each containing ``node_id``, ``title``, ``kind``, ``community_count``, and ``neighbor_community_ids`` for bridge nodes.

## Function `find_isolated_nodes`

Find nodes with few connections (potential knowledge gaps).

Nodes with total degree (in + out) <= max_degree are considered
isolated. By default, DOCUMENT nodes are excluded because they are
structural root nodes expected to have low out-degree.

`find_isolated_nodes(graph: rustworkx.PyDiGraph, nodes: list[UniversalNode], max_degree: int = 1, exclude_kinds: set[NodeKind] | None = None) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `graph` | `rustworkx.PyDiGraph` |  | The assembled PyDiGraph. Node payloads must contain ``node_id``, ``kind``, and ``title`` keys. |
| `nodes` | `list[UniversalNode]` |  | All ``UniversalNode`` objects in the graph. |
| `max_degree` | `int` | `1` | Maximum total degree (in + out) for a node to be considered isolated. Defaults to 1. |
| `exclude_kinds` | `set[NodeKind] \| None` | `None` | Set of ``NodeKind`` values to skip. Defaults to ``{NodeKind.DOCUMENT}`` when not supplied. |

Returns: `list[dict]` — List of dicts, each containing ``node_id``, ``title``, ``kind``, and ``degree`` for isolated nodes.

## Function `find_sparse_communities`

Find communities with low internal cohesion (sparse communities).

A community is considered sparse when it has enough members to be
meaningful (>= min_size) but low internal cohesion (< max_cohesion).
These represent areas where knowledge is disconnected.

`find_sparse_communities(communities_result: CommunitiesResult | None, min_size: int = 3, max_cohesion: float = 0.15) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `communities_result` | `CommunitiesResult \| None` |  | A ``CommunitiesResult`` from FEAT-191 Louvain community detection. |
| `min_size` | `int` | `3` | Minimum number of members for a community to be considered. Communities smaller than this are skipped. |
| `max_cohesion` | `float` | `0.15` | Maximum cohesion threshold. Communities with cohesion >= this value are considered tight (not sparse). |

Returns: `list[dict]` — List of dicts, each containing ``community_id``, ``size``, ``cohesion``, and ``top_titles`` for sparse communities.

## Function `generate_report`

Generate ``GRAPH_REPORT.md`` from analytics results.

The report is deterministic: identical inputs produce identical output.
The ``llm_polish`` parameter is accepted but is a no-op in v1.

FEAT-239: The report now starts with OKF-compatible YAML frontmatter
prepended before the Markdown body.

`generate_report(analytics: AnalyticsResult, output_dir: Path, llm_polish: bool = False, tenant_id: str = 'default') -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `analytics` | `AnalyticsResult` |  | Pre-computed ``AnalyticsResult``. |
| `output_dir` | `Path` |  | Directory where ``GRAPH_REPORT.md`` will be written. |
| `llm_polish` | `bool` | `False` | Reserved for v1.5.  Currently ignored. |
| `tenant_id` | `str` | `'default'` | Tenant identifier used in the frontmatter resource URI. |

Returns: `Path` — Path to the written report file.

## Function `list_unreviewed_insights`

Return all insights not yet dismissed.

Aggregates surprising connections and knowledge gap entries (isolated
nodes, sparse communities, bridge nodes) into a flat list, assigns
each a stable ``id`` field, and filters out any IDs in
``analytics.dismissed.dismissed_ids``.

`list_unreviewed_insights(analytics: AnalyticsResult) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `analytics` | `AnalyticsResult` |  | The ``AnalyticsResult`` to inspect. |

Returns: `list[dict]` — List of insight dicts, each containing at minimum an ``id`` field (the stable insight ID) and the original insight data. The list is NOT sorted.

## Attribute `logger`
