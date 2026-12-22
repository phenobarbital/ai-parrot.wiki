# parrot.memory.episodic.backends.redis_vector

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/memory/episodic/backends/redis_vector.py)

Redis Stack (RediSearch) vector backend for episodic memory.

Implements AbstractEpisodeBackend using Redis Stack with HNSW vector index
and RediSearch FT.SEARCH for namespace-filtered vector similarity search.

Requires Redis Stack with the RediSearch module installed.

## Alias `EpisodeCategory`

Re-exported from [`parrot.memory.episodic.models.EpisodeCategory`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodeOutcome`

Re-exported from [`parrot.memory.episodic.models.EpisodeOutcome`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodeSearchResult`

Re-exported from [`parrot.memory.episodic.models.EpisodeSearchResult`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodicMemory`

Re-exported from [`parrot.memory.episodic.models.EpisodicMemory`](API-Reference-parrot.memory.episodic.models).

## Class `RedisVectorBackend`

Redis Stack (RediSearch) backend for episodic memory vector search.

Stores episodes as Redis HASHes with a RediSearch index for
vector similarity (HNSW) and tag-based namespace filtering.

Requires Redis Stack with the RediSearch module enabled.
Use ``configure()`` to create the index before performing any operations.

Graceful degradation: all methods return empty results (or None) on
connection failure, logging a warning rather than raising.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis_url` | `str` | `'redis://localhost:6379'` | Redis connection URL (e.g., ``redis://localhost:6379``). |
| `index_name` | `str` | `_DEFAULT_INDEX` | RediSearch index name. Default ``idx:episodes``. |
| `embedding_dim` | `int` | `384` | Dimension of the embedding vectors. Default 384. |
| `hnsw_m` | `int` | `16` | HNSW graph connectivity parameter. Default 16. |
| `hnsw_ef_construction` | `int` | `200` | HNSW build-time search depth. Default 200. |

### Method `RedisVectorBackend.configure`

Connect to Redis and create (or migrate) the RediSearch index.

Creates the index with ``INDEXEMPTY`` on the optional namespace dimensions when it does not exist. An
existing index without it is migrated once, when the server's RediSearch is >= 2.10: ``FT.DROPINDEX``
(documents kept) and ``FT.CREATE`` again; RediSearch re-indexes the existing ``ep:`` hashes in the
background, so queries may return partial results until that finishes. Older servers keep the legacy
schema, and a ``None`` filter value then returns no rows, as before. Raises a RuntimeError if
Redis Stack / RediSearch is not available.

`configure() -> None`

Raises:

- `RuntimeError` — If RediSearch module is not loaded on the server.
- `ImportError` — If the redis package is not installed.

### Method `RedisVectorBackend.cleanup`

Close the Redis connection pool.

Safe to call even if configure() was not called.

`cleanup() -> None`

### Method `RedisVectorBackend.store`

Store an episode as a Redis HASH, atomically and write-once.

`store(episode: EpisodicMemory) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `episode` | `EpisodicMemory` |  | The episode to store. |

Returns: `str` — The episode_id of the stored episode, or the episode_id on failure.

### Method `RedisVectorBackend.search_similar`

Search episodes by KNN vector similarity with namespace pre-filtering.

Builds a RediSearch FT.SEARCH query with TAG pre-filters and KNN
vector search on the embedding field.

`search_similar(embedding: list[float], namespace_filter: dict[str, Any], top_k: int = 5, score_threshold: float = 0.3, include_failures_only: bool = False) -> list[EpisodeSearchResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `embedding` | `list[float]` |  | Query embedding vector (must match embedding_dim). |
| `namespace_filter` | `dict[str, Any]` |  | Dict of field_name -> value for TAG pre-filtering. |
| `top_k` | `int` | `5` | Maximum results to return. |
| `score_threshold` | `float` | `0.3` | Minimum cosine similarity score (0-1). |
| `include_failures_only` | `bool` | `False` | If True, only return is_failure=1 episodes. |

Returns: `list[EpisodeSearchResult]` — List of EpisodeSearchResult ranked by similarity (highest first).

### Method `RedisVectorBackend.get_recent`

Get recent episodes by namespace, ordered by created_at DESC.

`get_recent(namespace_filter: dict[str, Any], limit: int = 10, since: datetime | None = None) -> list[EpisodicMemory]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace_filter` | `dict[str, Any]` |  | Dict of field_name -> value for TAG filtering. |
| `limit` | `int` | `10` | Maximum results to return. |
| `since` | `datetime \| None` | `None` | Only return episodes created after this datetime. |

Returns: `list[EpisodicMemory]` — List of recent episodes.

### Method `RedisVectorBackend.get_failures`

Get recent failure episodes for an agent.

`get_failures(agent_id: str, tenant_id: str = 'default', limit: int = 5) -> list[EpisodicMemory]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  | Agent identifier. |
| `tenant_id` | `str` | `'default'` | Tenant identifier. |
| `limit` | `int` | `5` | Maximum results to return. |

Returns: `list[EpisodicMemory]` — List of failure episodes, most recent first.

### Method `RedisVectorBackend.delete_expired`

Delete episodes that have passed their expires_at timestamp.

Scans all episodes and deletes those with expires_at < now.

`delete_expired() -> int`

Returns: `int` — Number of episodes deleted.

### Method `RedisVectorBackend.update_metadata`

Merge ``patch`` into the stored ``metadata`` JSON field.

Reads each episode's current metadata, merges ``patch`` into it,
and rewrites only the ``metadata`` HASH field — all other fields
(including the vector) are left untouched.

`update_metadata(episode_ids: list[str], patch: dict[str, Any]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `episode_ids` | `list[str]` |  | Episode ids to patch. Unknown ids are ignored. |
| `patch` | `dict[str, Any]` |  | Key-value pairs merged into each episode's ``metadata``. |

Returns: `int` — Number of episodes actually updated.

### Method `RedisVectorBackend.count`

Count episodes matching a namespace filter.

`count(namespace_filter: dict[str, Any]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace_filter` | `dict[str, Any]` |  | Dict of field_name -> value for TAG filtering. |

Returns: `int` — Number of matching episodes.

## Attribute `logger`
