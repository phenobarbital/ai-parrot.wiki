# parrot.memory.episodic.backends.pgvector

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/memory/episodic/backends/pgvector.py)

PgVector backend for episodic memory storage.

Uses asyncpg directly for maximum control over pgvector queries.
Auto-creates schema, table, and indexes on configure().

## Alias `EpisodeCategory`

Re-exported from [`parrot.memory.episodic.models.EpisodeCategory`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodeOutcome`

Re-exported from [`parrot.memory.episodic.models.EpisodeOutcome`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodeSearchResult`

Re-exported from [`parrot.memory.episodic.models.EpisodeSearchResult`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodicMemory`

Re-exported from [`parrot.memory.episodic.models.EpisodicMemory`](API-Reference-parrot.memory.episodic.models).

## Class `PgVectorBackend`

PostgreSQL + pgvector backend for episodic memory.

Uses asyncpg connection pool for async access. Auto-creates schema,
table, and indexes on configure(). Similarity search uses cosine
distance with dimensional WHERE filters.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `str` |  | PostgreSQL connection string. |
| `schema` | `str` | `'parrot_memory'` | PostgreSQL schema name. |
| `table` | `str` | `'episodic_memory'` | Table name within the schema. |
| `pool_size` | `int` | `10` | Connection pool size. |

### Method `PgVectorBackend.configure`

Create connection pool, schema, table, and indexes.

All DDL statements use IF NOT EXISTS for idempotency.

`configure() -> None`

### Method `PgVectorBackend.close`

Close the connection pool.

`close() -> None`

### Method `PgVectorBackend.store`

Store an episode. Returns episode_id.

Uses INSERT ... ON CONFLICT DO NOTHING for idempotency.

`store(episode: EpisodicMemory) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `episode` | `EpisodicMemory` |  |  |

Returns: `str`

### Method `PgVectorBackend.search_similar`

Search episodes by cosine similarity with dimensional filters.

Score threshold is applied post-query.

`search_similar(embedding: list[float], namespace_filter: dict[str, Any], top_k: int = 5, score_threshold: float = 0.3, include_failures_only: bool = False) -> list[EpisodeSearchResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `embedding` | `list[float]` |  |  |
| `namespace_filter` | `dict[str, Any]` |  |  |
| `top_k` | `int` | `5` |  |
| `score_threshold` | `float` | `0.3` |  |
| `include_failures_only` | `bool` | `False` |  |

Returns: `list[EpisodeSearchResult]`

### Method `PgVectorBackend.get_recent`

Get recent episodes ordered by created_at DESC.

`get_recent(namespace_filter: dict[str, Any], limit: int = 10, since: datetime | None = None) -> list[EpisodicMemory]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace_filter` | `dict[str, Any]` |  |  |
| `limit` | `int` | `10` |  |
| `since` | `datetime \| None` | `None` |  |

Returns: `list[EpisodicMemory]`

### Method `PgVectorBackend.get_failures`

Get recent failure episodes for an agent.

Uses the partial index on (agent_id, is_failure) WHERE is_failure = TRUE.

`get_failures(agent_id: str, tenant_id: str = 'default', limit: int = 5) -> list[EpisodicMemory]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  |  |
| `tenant_id` | `str` | `'default'` |  |
| `limit` | `int` | `5` |  |

Returns: `list[EpisodicMemory]`

### Method `PgVectorBackend.delete_expired`

Delete episodes past their expires_at. Returns count deleted.

`delete_expired() -> int`

Returns: `int`

### Method `PgVectorBackend.count`

Count episodes matching a namespace filter.

`count(namespace_filter: dict[str, Any]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace_filter` | `dict[str, Any]` |  |  |

Returns: `int`

### Method `PgVectorBackend.update_metadata`

Merge ``patch`` into the ``metadata`` JSONB column of episodes.

Uses a JSONB merge (``||``) so concurrent writers never clobber each
other's metadata keys — never a full-column overwrite.

`update_metadata(episode_ids: list[str], patch: dict[str, Any]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `episode_ids` | `list[str]` |  | Episode ids to patch. Unknown ids are ignored. |
| `patch` | `dict[str, Any]` |  | Key-value pairs merged into each episode's ``metadata``. |

Returns: `int` — Number of rows actually updated.

### Method `PgVectorBackend.search_hybrid`

Search episodes using tsvector full-text + cosine vector fusion.

Combines PostgreSQL ``ts_rank`` (BM25-like full-text scoring) with
pgvector cosine distance for hybrid retrieval. Scores are fused as::

    hybrid_score = semantic_weight * semantic_score
                 + text_weight * ts_rank_score

Both terms are normalized: semantic score is ``1 - cosine_distance``
(clipped to [0, 1]), ts_rank is an unbounded float that PostgreSQL
returns (typically [0, 1] for most queries).

`search_hybrid(embedding: list[float], query_text: str, namespace_filter: dict[str, Any], top_k: int = 5, semantic_weight: float = 0.6, text_weight: float = 0.4, score_threshold: float = 0.1) -> list[EpisodeSearchResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `embedding` | `list[float]` |  | Query embedding vector. |
| `query_text` | `str` |  | Raw query text for full-text search (plainto_tsquery). |
| `namespace_filter` | `dict[str, Any]` |  | Dict of field_name -> value for WHERE filtering. |
| `top_k` | `int` | `5` | Maximum results to return. |
| `semantic_weight` | `float` | `0.6` | Weight for cosine similarity component. Default 0.6. |
| `text_weight` | `float` | `0.4` | Weight for ts_rank component. Default 0.4. |
| `score_threshold` | `float` | `0.1` | Minimum hybrid score to include. Default 0.1. |

Returns: `list[EpisodeSearchResult]` — List of episodes ranked by hybrid score (highest first).

## Attribute `logger`
