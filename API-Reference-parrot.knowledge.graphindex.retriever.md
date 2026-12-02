# parrot.knowledge.graphindex.retriever

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/graphindex/retriever.py)

Graph-Expanded Retrieval Pipeline.

Orchestrates a 4-phase retrieval pipeline over the assembled GraphIndex:

  Phase 1 — Seed Search:
    Selects initial candidate nodes via HybridPageIndexSearch (PageIndex path)
    or GraphIndexEmbedder.search_similar() (FAISS path). Scores normalised to
    ``[0, 1]``.

  Phase 2 — Graph Expansion:
    Starting from seed nodes, traverses the graph N hops outward using
    ``relevance_neighborhood()``.  Scores decay exponentially per hop:
    ``combined = parent_score * decay_base^hop * signal.combined``.  Nodes are
    deduplicated by ``node_id``, keeping the highest combined score.

  Phase 3 — Community Context:
    Annotates each expanded node with ``community_id`` and ``community_cohesion``
    from an optional ``CommunitiesResult``.  When ``CommunitiesResult`` is ``None``
    this phase is a no-op.

  Phase 4 — Result Assembly:
    Sorts nodes by ``combined_score`` (descending), applies a token budget, and
    returns a ``GraphRetrievalResult`` with decomposed scores and metadata.

## Class `BudgetConfig`

Token budget for Phase 4 result assembly.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `max_tokens` | `int` | `8000` |  |
| `tokens_per_node_estimate` | `int` | `200` |  |

## Alias `CommunitiesResult`

Re-exported from [`parrot.knowledge.graphindex.communities.CommunitiesResult`](API-Reference-parrot.knowledge.graphindex.communities).

## Alias `Embedder`

Re-exported from [`parrot.knowledge.graphindex.protocols.Embedder`](API-Reference-parrot.knowledge.graphindex.protocols).

## Class `ExpansionConfig`

Configuration for the graph expansion phase (Phase 2).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `max_hops` | `int` | `2` |  |
| `decay_base` | `float` | `0.7` |  |
| `min_signal_threshold` | `float` | `0.1` |  |
| `max_expanded_nodes` | `int` | `50` |  |
| `include_community_centroids` | `bool` | `False` |  |
| `allowed_edge_kinds` | `Optional[list[str]]` | `None` |  |

## Class `GraphExpandedRetriever`

4-phase graph-expanded retrieval pipeline.

Composes existing search, signal-relevance, and community-detection
components — never subclasses them.  At least one of ``hybrid_search``
or ``embedder`` must be provided; both ``None`` raises ``ValueError``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `graph` | `rustworkx.PyDiGraph` |  | Assembled ``rustworkx.PyDiGraph`` with node payloads. |
| `nodes` | `list['UniversalNode']` |  | Full list of ``UniversalNode`` instances mirroring graph. |
| `embedder` | `Optional['Embedder']` | `None` | Optional ``GraphIndexEmbedder`` for FAISS seed search. |
| `hybrid_search` | `Optional['HybridPageIndexSearch']` | `None` | Optional ``HybridPageIndexSearch`` for PageIndex seed search.  Preferred over ``embedder`` when both are provided. |
| `signal_config` | `Optional['SignalRelevanceConfig']` | `None` | Optional ``SignalRelevanceConfig`` forwarded to ``relevance_neighborhood()``. |
| `communities` | `Optional['CommunitiesResult']` | `None` | Optional ``CommunitiesResult`` for Phase 3 annotation. |

### Method `GraphExpandedRetriever.search`

Run the full 4-phase retrieval pipeline.

`search(query: str, seed_top_k: int = 10, expansion: Optional[ExpansionConfig] = None, budget: Optional[BudgetConfig] = None) -> GraphRetrievalResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Natural language query string. |
| `seed_top_k` | `int` | `10` | Number of seed nodes to select in Phase 1. |
| `expansion` | `Optional[ExpansionConfig]` | `None` | Expansion configuration; defaults to ``ExpansionConfig()`` when not provided. |
| `budget` | `Optional[BudgetConfig]` | `None` | Token budget; defaults to ``BudgetConfig()`` when not provided. |

Returns: `GraphRetrievalResult` — ``GraphRetrievalResult`` with ranked, annotated nodes.

## Class `GraphRetrievalResult`

Complete result of a graph-expanded retrieval query.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `nodes` | `list[ScoredNode]` |  |  |
| `total_candidates` | `int` | `0` |  |
| `nodes_expanded` | `int` | `0` |  |
| `communities_touched` | `int` | `0` |  |
| `budget_used` | `int` | `0` |  |
| `budget_limit` | `int` | `0` |  |
| `truncated` | `bool` | `False` |  |

## Alias `HybridPageIndexSearch`

Re-exported from [`parrot.knowledge.pageindex.hybrid_search.HybridPageIndexSearch`](API-Reference-parrot.knowledge.pageindex.hybrid_search).

## Class `ScoredNode`

A retrieval candidate with decomposed scores.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  |  |
| `title` | `str` |  |  |
| `kind` | `str` |  |  |
| `search_score` | `float` | `0.0` |  |
| `signal_score` | `float` | `0.0` |  |
| `decay_factor` | `float` | `1.0` |  |
| `combined_score` | `float` | `0.0` |  |
| `hop_distance` | `int` | `0` |  |
| `community_id` | `Optional[str]` | `None` |  |
| `community_cohesion` | `Optional[float]` | `None` |  |
| `is_seed` | `bool` | `False` |  |
| `source_uri` | `Optional[str]` | `None` |  |
| `summary` | `Optional[str]` | `None` |  |

## Alias `SignalRelevanceConfig`

Re-exported from [`parrot.knowledge.graphindex.signals.SignalRelevanceConfig`](API-Reference-parrot.knowledge.graphindex.signals).

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `relevance_neighborhood`

Re-exported from [`parrot.knowledge.graphindex.signals.relevance_neighborhood`](API-Reference-parrot.knowledge.graphindex.signals).
