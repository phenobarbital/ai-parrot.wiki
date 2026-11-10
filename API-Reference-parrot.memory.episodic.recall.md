# parrot.memory.episodic.recall

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/memory/episodic/recall.py)

Pluggable recall strategy protocol and implementations for episodic memory.

Defines the RecallStrategy protocol and provides two implementations:
- SemanticOnlyStrategy: delegates directly to backend.search_similar() (default behavior)
- HybridBM25Strategy: fuses BM25 lexical scores with semantic similarity

## Alias `AbstractEpisodeBackend`

Re-exported from [`parrot.memory.episodic.backends.abstract.AbstractEpisodeBackend`](API-Reference-parrot.memory.episodic.backends.abstract).

## Alias `EpisodeSearchResult`

Re-exported from [`parrot.memory.episodic.models.EpisodeSearchResult`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodicMemory`

Re-exported from [`parrot.memory.episodic.models.EpisodicMemory`](API-Reference-parrot.memory.episodic.models).

## Class `HybridBM25Strategy`

Recall strategy that fuses BM25 lexical scores with semantic similarity.

Maintains per-namespace in-memory BM25 indexes built lazily on first search.
Fuses scores as: ``bm25_weight * bm25_score + semantic_weight * semantic_score``.
Both score types are normalized to [0.0, 1.0] before fusion.

The BM25 index is rebuilt from all episodes in the namespace via
``backend.get_recent()``. Stale indexes are rebuilt after ``max_index_age_seconds``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bm25_weight` | `float` | `0.4` | Weight for BM25 lexical score contribution. Default 0.4. |
| `semantic_weight` | `float` | `0.6` | Weight for semantic (vector) score contribution. Default 0.6. |
| `max_episodes_for_index` | `int` | `5000` | Maximum episodes to load for BM25 indexing. Default 5000. |
| `max_index_age_seconds` | `float` | `3600.0` | Rebuild index after this many seconds. Default 3600. |

### Method `HybridBM25Strategy.invalidate`

Invalidate the BM25 index for a given namespace.

Should be called after new episodes are stored in this namespace.

`invalidate(namespace_filter: dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace_filter` | `dict[str, Any]` |  | The namespace whose index to invalidate. |

### Method `HybridBM25Strategy.search`

Search using BM25 + semantic score fusion.

On first call for a namespace, builds a BM25 index from all episodes.
Subsequent calls reuse the cached index (rebuilt if stale).

Fused score = bm25_weight * bm25_score + semantic_weight * semantic_score.
Episodes below score_threshold (applied to semantic score) are excluded.

`search(query: str, query_embedding: list[float], backend: AbstractEpisodeBackend, namespace_filter: dict[str, Any], top_k: int = 5, score_threshold: float = 0.3, include_failures_only: bool = False) -> list[EpisodeSearchResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Natural language query string. |
| `query_embedding` | `list[float]` |  | Pre-computed embedding vector for the query. |
| `backend` | `AbstractEpisodeBackend` |  | The storage backend to search against. |
| `namespace_filter` | `dict[str, Any]` |  | Dict of field_name -> value for WHERE filtering. |
| `top_k` | `int` | `5` | Maximum number of results to return. |
| `score_threshold` | `float` | `0.3` | Minimum semantic similarity score (0-1). |
| `include_failures_only` | `bool` | `False` | If True, only return failure episodes. |

Returns: `list[EpisodeSearchResult]` — List of episodes ranked by fused BM25 + semantic score.

## Class `RecallStrategy`

Protocol for pluggable recall strategies.

Implementations define how to search for similar episodes given a query
and its embedding. The strategy can use vector similarity alone (default)
or fuse multiple signals (e.g., BM25 + semantic).

### Method `RecallStrategy.search`

Search for relevant episodes.

`search(query: str, query_embedding: list[float], backend: AbstractEpisodeBackend, namespace_filter: dict[str, Any], top_k: int = 5, score_threshold: float = 0.3, include_failures_only: bool = False) -> list[EpisodeSearchResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Natural language query string. |
| `query_embedding` | `list[float]` |  | Pre-computed embedding vector for the query. |
| `backend` | `AbstractEpisodeBackend` |  | The storage backend to search against. |
| `namespace_filter` | `dict[str, Any]` |  | Dict of field_name -> value for WHERE filtering. |
| `top_k` | `int` | `5` | Maximum number of results to return. |
| `score_threshold` | `float` | `0.3` | Minimum similarity score (0-1). |
| `include_failures_only` | `bool` | `False` | If True, only return failure episodes. |

Returns: `list[EpisodeSearchResult]` — List of episodes ranked by relevance score.

## Class `SemanticOnlyStrategy`

Recall strategy that delegates directly to backend.search_similar().

This is the default behavior — pure vector similarity search.
Produces identical results to calling backend.search_similar() directly.

### Method `SemanticOnlyStrategy.search`

Search using pure vector similarity via backend.search_similar().

`search(query: str, query_embedding: list[float], backend: AbstractEpisodeBackend, namespace_filter: dict[str, Any], top_k: int = 5, score_threshold: float = 0.3, include_failures_only: bool = False) -> list[EpisodeSearchResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Natural language query string (not used directly). |
| `query_embedding` | `list[float]` |  | Pre-computed embedding vector for the query. |
| `backend` | `AbstractEpisodeBackend` |  | The storage backend to search against. |
| `namespace_filter` | `dict[str, Any]` |  | Dict of field_name -> value for WHERE filtering. |
| `top_k` | `int` | `5` | Maximum number of results to return. |
| `score_threshold` | `float` | `0.3` | Minimum similarity score (0-1). |
| `include_failures_only` | `bool` | `False` | If True, only return failure episodes. |

Returns: `list[EpisodeSearchResult]` — List of episodes ranked by vector similarity.

## Alias `lazy_import`

Re-exported from [`parrot._imports.lazy_import`](API-Reference-parrot._imports).

## Attribute `logger`
