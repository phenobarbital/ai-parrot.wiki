# parrot.memory.episodic.recall

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/memory/episodic/recall.py)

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

Invalidate every BM25 index that a mutation in this namespace can affect.

Should be called after new episodes are stored in this namespace. An index built for a
wider filter of the same tenant and agent (one user across sessions, or the agent level)
also holds the namespace's episodes, so every index of that tenant and agent is dropped,
not only the one built for this exact filter.

`invalidate(namespace_filter: dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace_filter` | `dict[str, Any]` |  | The namespace that was mutated. |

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

## Alias `MemoryNamespace`

Re-exported from [`parrot.memory.episodic.models.MemoryNamespace`](API-Reference-parrot.memory.episodic.models).

## Alias `MemoryState`

Re-exported from [`parrot.memory.dynamics.models.MemoryState`](API-Reference-parrot.memory.dynamics.models).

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

## Function `episode_state_ref`

Return the durable dynamics-state key of one write-once episode.

A review is admitted only for an episode whose own namespace equals the
reviewing namespace, so the key a review commits its state under is the
canonical key of the episode's own scope and ``v1`` content version.

`episode_state_ref(episode: EpisodicMemory) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `episode` | `EpisodicMemory` |  | Stored episode. |

Returns: `str` — The ``MemoryRef.canonical_key`` under which the episode's earned state is persisted.

## Alias `lazy_import`

Re-exported from [`parrot._imports.lazy_import`](API-Reference-parrot._imports).

## Attribute `logger`

## Function `rank_episodes`

Apply the shared experiential ranking policy to episodic retrieval.

The caller resolves earned dynamics state from a backend that can read it
and passes it keyed by :func:`episode_state_ref`.  An episode without a
resolved state, or whose state was earned under other parameters, receives
the neutral retrievability defined by :func:`rank_candidates`.  Equal
scores order newest first.  This adapter keeps the existing raw similarity
on ``EpisodeSearchResult`` while exposing its separate ``ranking_score``
and, for a reviewed episode, its retrievability, stability and review count.

`rank_episodes(episodes: list[EpisodicMemory | EpisodeSearchResult], *, namespace: MemoryNamespace, now: datetime | None = None, states: Mapping[str, MemoryState] | None = None) -> list[EpisodicMemory | EpisodeSearchResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `episodes` | `list[EpisodicMemory \| EpisodeSearchResult]` |  | Retrieved episodes, optionally with raw similarity scores. |
| `namespace` | `MemoryNamespace` |  | Exact retrieval namespace. |
| `now` | `datetime \| None` | `None` | Optional aware UTC ranking time for deterministic callers. |
| `states` | `Mapping[str, MemoryState] \| None` | `None` | Earned dynamics states keyed by :func:`episode_state_ref`; ``None`` ranks every episode neutrally. |

Returns: `list[EpisodicMemory | EpisodeSearchResult]` — Episodes ordered by the shared ranking policy.
