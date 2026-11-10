# parrot.memory.episodic.store

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/memory/episodic/store.py)

EpisodicMemoryStore — main orchestrator for episodic memory.

Coordinates backend storage, embedding, reflection, and caching to provide
a unified API for recording, recalling, and maintaining agent episodes.

## Alias `AbstractEpisodeBackend`

Re-exported from [`parrot.memory.episodic.backends.abstract.AbstractEpisodeBackend`](API-Reference-parrot.memory.episodic.backends.abstract).

## Alias `EpisodeCategory`

Re-exported from [`parrot.memory.episodic.models.EpisodeCategory`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodeEmbeddingProvider`

Re-exported from [`parrot.memory.episodic.embedding.EpisodeEmbeddingProvider`](API-Reference-parrot.memory.episodic.embedding).

## Alias `EpisodeOutcome`

Re-exported from [`parrot.memory.episodic.models.EpisodeOutcome`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodeRedisCache`

Re-exported from [`parrot.memory.episodic.cache.EpisodeRedisCache`](API-Reference-parrot.memory.episodic.cache).

## Alias `EpisodeSearchResult`

Re-exported from [`parrot.memory.episodic.models.EpisodeSearchResult`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodicMemory`

Re-exported from [`parrot.memory.episodic.models.EpisodicMemory`](API-Reference-parrot.memory.episodic.models).

## Class `EpisodicMemoryStore`

Main orchestrator for episodic memory operations.

Coordinates a backend (PgVector, FAISS, or RedisVector), an optional
embedding provider (sentence-transformers), an optional reflection engine
(LLM + heuristic), and an optional Redis cache for fast recent/failure
lookups.

Pluggable strategies:
- ``importance_scorer``: When provided, used to compute episode importance
  in ``record_episode()`` instead of the inline heuristic. Must satisfy
  the ``ImportanceScorer`` protocol.
- ``recall_strategy``: When provided, used in ``recall_similar()`` instead
  of calling ``backend.search_similar()`` directly. Must satisfy the
  ``RecallStrategy`` protocol.

When neither is provided, behavior is identical to the pre-FEAT-075
implementation (no breaking changes).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `AbstractEpisodeBackend` |  | Storage backend (PgVector, FAISS, or RedisVector). |
| `embedding_provider` | `EpisodeEmbeddingProvider \| None` | `None` | Optional embedding provider for semantic search. |
| `reflection_engine` | `ReflectionEngine \| None` | `None` | Optional reflection engine for lesson extraction. |
| `redis_cache` | `EpisodeRedisCache \| None` | `None` | Optional Redis cache for hot episodes. |
| `default_ttl_days` | `int` | `90` | Default time-to-live for episodes (0 = no expiry). |
| `importance_scorer` | `ImportanceScorer \| None` | `None` | Optional pluggable importance scorer. |
| `recall_strategy` | `RecallStrategy \| None` | `None` | Optional pluggable recall strategy. |

### Method `EpisodicMemoryStore.record_episode`

Record a new episode with auto-enrichment.

Auto-computes importance, generates reflection (if engine available),
embeds text for similarity search, stores in backend, and caches.

`record_episode(namespace: MemoryNamespace, situation: str, action_taken: str, outcome: EpisodeOutcome, outcome_details: str | None = None, error_type: str | None = None, error_message: str | None = None, category: EpisodeCategory = EpisodeCategory.TOOL_EXECUTION, importance: int | None = None, related_tools: list[str] | None = None, related_entities: list[str] | None = None, metadata: dict[str, Any] | None = None, generate_reflection: bool = True, ttl_days: int | None = None) -> EpisodicMemory`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `MemoryNamespace` |  | Scoping dimensions for this episode. |
| `situation` | `str` |  | What the agent was trying to do. |
| `action_taken` | `str` |  | What action was executed. |
| `outcome` | `EpisodeOutcome` |  | The result classification. |
| `outcome_details` | `str \| None` | `None` | Additional outcome description. |
| `error_type` | `str \| None` | `None` | Error category if applicable. |
| `error_message` | `str \| None` | `None` | Detailed error message. |
| `category` | `EpisodeCategory` | `EpisodeCategory.TOOL_EXECUTION` | Episode classification. |
| `importance` | `int \| None` | `None` | Override auto-computed importance (1-10). |
| `related_tools` | `list[str] \| None` | `None` | Tools involved in this episode. |
| `related_entities` | `list[str] \| None` | `None` | Entities referenced. |
| `metadata` | `dict[str, Any] \| None` | `None` | Additional key-value metadata. |
| `generate_reflection` | `bool` | `True` | Whether to generate reflection via engine. |
| `ttl_days` | `int \| None` | `None` | Override default TTL. 0 = no expiry. |

Returns: `EpisodicMemory` — The stored EpisodicMemory with all enrichments.

### Method `EpisodicMemoryStore.record_tool_episode`

Record an episode from a tool execution.

Extracts episode fields from a ToolResult and delegates to
record_episode().

`record_tool_episode(namespace: MemoryNamespace, tool_name: str, tool_args: dict[str, Any], tool_result: Any, user_query: str | None = None) -> EpisodicMemory`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `MemoryNamespace` |  | Scoping dimensions. |
| `tool_name` | `str` |  | Name of the tool that was called. |
| `tool_args` | `dict[str, Any]` |  | Arguments passed to the tool. |
| `tool_result` | `Any` |  | The ToolResult from the tool execution. |
| `user_query` | `str \| None` | `None` | The original user query that triggered the tool. |

Returns: `EpisodicMemory` — The stored episode.

### Method `EpisodicMemoryStore.record_crew_episode`

Record episodes from a crew execution.

Creates a crew-level episode and optionally per-agent episodes.

`record_crew_episode(namespace: MemoryNamespace, crew_result: Any, flow_description: str, per_agent: bool = True) -> list[EpisodicMemory]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `MemoryNamespace` |  | Scoping dimensions (should include crew_id). |
| `crew_result` | `Any` |  | The result from AgentCrew execution. |
| `flow_description` | `str` |  | Description of the workflow. |
| `per_agent` | `bool` | `True` | If True, create one episode per participating agent. |

Returns: `list[EpisodicMemory]` — List of all created episodes.

### Method `EpisodicMemoryStore.recall_similar`

Recall episodes similar to a query.

Embeds the query and performs vector similarity search with
namespace filtering.

`recall_similar(query: str, namespace: MemoryNamespace, top_k: int = 5, score_threshold: float = 0.3, category: EpisodeCategory | None = None, include_failures_only: bool = False) -> list[EpisodeSearchResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Natural language query to search for. |
| `namespace` | `MemoryNamespace` |  | Scoping dimensions for filtering. |
| `top_k` | `int` | `5` | Maximum results. |
| `score_threshold` | `float` | `0.3` | Minimum similarity score (0-1). |
| `category` | `EpisodeCategory \| None` | `None` | Optional category filter (applied post-search). |
| `include_failures_only` | `bool` | `False` | If True, only return failure episodes. |

Returns: `list[EpisodeSearchResult]` — List of episodes ranked by similarity score.

### Method `EpisodicMemoryStore.get_failure_warnings`

Generate injectable warning text from past failures.

Combines semantically similar failures (if query provided)
with recent failures, deduplicates, and formats as text
suitable for system prompt injection.

`get_failure_warnings(namespace: MemoryNamespace, current_query: str | None = None, max_warnings: int = 5) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `MemoryNamespace` |  | Scoping dimensions. |
| `current_query` | `str \| None` | `None` | Current user query for semantic matching. |
| `max_warnings` | `int` | `5` | Maximum number of warnings. |

Returns: `str` — Formatted warning text (empty string if no failures found).

### Method `EpisodicMemoryStore.get_user_preferences`

Get user preference episodes.

`get_user_preferences(namespace: MemoryNamespace, limit: int = 10) -> list[EpisodicMemory]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `MemoryNamespace` |  | Must include user_id for meaningful results. |
| `limit` | `int` | `10` | Maximum preferences to return. |

Returns: `list[EpisodicMemory]` — List of USER_PREFERENCE category episodes.

### Method `EpisodicMemoryStore.get_room_context`

Get recent episodes for a room.

`get_room_context(namespace: MemoryNamespace, limit: int = 10, categories: list[EpisodeCategory] | None = None) -> list[EpisodicMemory]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `MemoryNamespace` |  | Must include room_id for room scoping. |
| `limit` | `int` | `10` | Maximum episodes to return. |
| `categories` | `list[EpisodeCategory] \| None` | `None` | Optional category filter (applied post-retrieval). |

Returns: `list[EpisodicMemory]` — List of recent room-scoped episodes.

### Method `EpisodicMemoryStore.mark_consolidated`

Mark episodes as consolidated into a dream-cycle brain wiki page.

Thin passthrough over ``backend.update_metadata()`` (FEAT-390).
Never deletes episodes — existing TTL/compaction keeps pruning.
Backends that do not implement ``update_metadata`` are tolerated
(watermark-only mode): this returns 0 with a WARNING logged.

`mark_consolidated(episode_ids: list[str], page_id: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `episode_ids` | `list[str]` |  | Episode ids to mark as consolidated. |
| `page_id` | `str` |  | Brain wiki page id the episodes were distilled into. |

Returns: `int` — Number of episodes actually updated.

### Method `EpisodicMemoryStore.cleanup_expired`

Delete expired episodes from the backend.

`cleanup_expired() -> int`

Returns: `int` — Number of episodes deleted.

### Method `EpisodicMemoryStore.compact_namespace`

Compact a namespace by keeping only the most important episodes.

Retains the top-N episodes by importance score, plus all failure
episodes if keep_all_failures is True. Deletes the rest.

`compact_namespace(namespace: MemoryNamespace, keep_top_n: int = 100, keep_all_failures: bool = True) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `MemoryNamespace` |  | The namespace to compact. |
| `keep_top_n` | `int` | `100` | Number of top episodes to retain. |
| `keep_all_failures` | `bool` | `True` | If True, retain all failure episodes. |

Returns: `int` — Number of episodes deleted.

### Method `EpisodicMemoryStore.export_episodes`

Export episodes as JSONL string.

`export_episodes(namespace: MemoryNamespace, limit: int = 1000) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `MemoryNamespace` |  | The namespace to export. |
| `limit` | `int` | `1000` | Maximum episodes to export. |

Returns: `str` — JSONL-formatted string of episodes.

### Method `EpisodicMemoryStore.create_pgvector`

Create a store with PgVector backend.

`create_pgvector(dsn: str, schema: str = 'parrot_memory', table: str = 'episodic_memory', embedding_provider: EpisodeEmbeddingProvider | None = None, reflection_engine: ReflectionEngine | None = None, redis_cache: EpisodeRedisCache | None = None, recall_strategy: RecallStrategy | None = None, importance_scorer: ImportanceScorer | None = None, **kwargs: Any) -> 'EpisodicMemoryStore'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `str` |  | PostgreSQL connection string. |
| `schema` | `str` | `'parrot_memory'` | PostgreSQL schema name. |
| `table` | `str` | `'episodic_memory'` | Table name. |
| `embedding_provider` | `EpisodeEmbeddingProvider \| None` | `None` | Optional embedding provider. |
| `reflection_engine` | `ReflectionEngine \| None` | `None` | Optional reflection engine. |
| `redis_cache` | `EpisodeRedisCache \| None` | `None` | Optional Redis cache. |
| `recall_strategy` | `RecallStrategy \| None` | `None` | Optional recall strategy. |
| `importance_scorer` | `ImportanceScorer \| None` | `None` | Optional importance scorer. |
| `**kwargs` | `Any` | `{}` | Additional kwargs for EpisodicMemoryStore. |

Returns: `'EpisodicMemoryStore'` — Configured EpisodicMemoryStore with PgVector backend.

### Method `EpisodicMemoryStore.create_redis_vector`

Create a store with RedisVectorBackend.

Requires Redis Stack with RediSearch module enabled.

`create_redis_vector(redis_url: str, index_name: str = 'idx:episodes', embedding_dim: int = 384, namespace: MemoryNamespace | None = None, embedding_provider: EpisodeEmbeddingProvider | None = None, reflection_engine: ReflectionEngine | None = None, redis_cache: EpisodeRedisCache | None = None, recall_strategy: RecallStrategy | None = None, importance_scorer: ImportanceScorer | None = None, **kwargs: Any) -> 'EpisodicMemoryStore'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis_url` | `str` |  | Redis connection URL (e.g., ``redis://localhost:6379``). |
| `index_name` | `str` | `'idx:episodes'` | RediSearch index name. |
| `embedding_dim` | `int` | `384` | Dimension of embedding vectors. |
| `namespace` | `MemoryNamespace \| None` | `None` | Optional namespace for default scoping. |
| `embedding_provider` | `EpisodeEmbeddingProvider \| None` | `None` | Optional embedding provider. |
| `reflection_engine` | `ReflectionEngine \| None` | `None` | Optional reflection engine. |
| `redis_cache` | `EpisodeRedisCache \| None` | `None` | Optional Redis cache (separate from vector backend). |
| `recall_strategy` | `RecallStrategy \| None` | `None` | Optional recall strategy. |
| `importance_scorer` | `ImportanceScorer \| None` | `None` | Optional importance scorer. |
| `**kwargs` | `Any` | `{}` | Additional kwargs for EpisodicMemoryStore. |

Returns: `'EpisodicMemoryStore'` — Configured EpisodicMemoryStore with RedisVectorBackend.

### Method `EpisodicMemoryStore.create_faiss`

Create a store with FAISS backend.

`create_faiss(persistence_path: str | None = None, dimension: int = 384, max_episodes: int = 10000, embedding_provider: EpisodeEmbeddingProvider | None = None, reflection_engine: ReflectionEngine | None = None, redis_cache: EpisodeRedisCache | None = None, **kwargs: Any) -> 'EpisodicMemoryStore'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `persistence_path` | `str \| None` | `None` | Directory for disk persistence (None = in-memory only). |
| `dimension` | `int` | `384` | Embedding vector dimension. |
| `max_episodes` | `int` | `10000` | Maximum episodes in the FAISS index. |
| `embedding_provider` | `EpisodeEmbeddingProvider \| None` | `None` | Optional embedding provider. |
| `reflection_engine` | `ReflectionEngine \| None` | `None` | Optional reflection engine. |
| `redis_cache` | `EpisodeRedisCache \| None` | `None` | Optional Redis cache. |
| `**kwargs` | `Any` | `{}` | Additional kwargs for EpisodicMemoryStore. |

Returns: `'EpisodicMemoryStore'` — Configured EpisodicMemoryStore with FAISS backend.

## Alias `ImportanceScorer`

Re-exported from [`parrot.memory.episodic.scoring.ImportanceScorer`](API-Reference-parrot.memory.episodic.scoring).

## Alias `MemoryNamespace`

Re-exported from [`parrot.memory.episodic.models.MemoryNamespace`](API-Reference-parrot.memory.episodic.models).

## Alias `RecallStrategy`

Re-exported from [`parrot.memory.episodic.recall.RecallStrategy`](API-Reference-parrot.memory.episodic.recall).

## Alias `ReflectionEngine`

Re-exported from [`parrot.memory.episodic.reflection.ReflectionEngine`](API-Reference-parrot.memory.episodic.reflection).

## Attribute `logger`
