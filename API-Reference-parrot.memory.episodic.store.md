# parrot.memory.episodic.store

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/memory/episodic/store.py)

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

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `backend` | `AbstractEpisodeBackend` | The storage backend this store coordinates (read-only). |

### Method `EpisodicMemoryStore.recall_context`

Reuse query embeddings only within one invocation, including concurrent scope searches.

`recall_context() -> AsyncIterator[None]`

Returns: `AsyncIterator[None]`

### Method `EpisodicMemoryStore.record_episode`

Record a new episode with auto-enrichment.

Auto-computes importance, generates reflection (if engine available),
embeds text for similarity search, stores in backend, and caches.

`record_episode(namespace: MemoryNamespace, situation: str, action_taken: str, outcome: EpisodeOutcome, outcome_details: str | None = None, error_type: str | None = None, error_message: str | None = None, category: EpisodeCategory = EpisodeCategory.TOOL_EXECUTION, importance: int | None = None, related_tools: list[str] | None = None, related_entities: list[str] | None = None, metadata: dict[str, Any] | None = None, generate_reflection: bool = True, ttl_days: int | None = None, episode_id: str | None = None) -> EpisodicMemory`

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
| `episode_id` | `str \| None` | `None` | Caller-supplied stable ID. Backends store an episode write-once by ID, so recording the same ID again (a retried event) does not create a second episode. |

Returns: `EpisodicMemory` — The stored EpisodicMemory with all enrichments.

### Method `EpisodicMemoryStore.invalidate_scope_cache`

Invalidate derived recall state (hybrid index, cache) for ``namespace`` after a committed mutation.

`invalidate_scope_cache(namespace: MemoryNamespace) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `MemoryNamespace` |  | The scope whose derived recall state changed. |

### Method `EpisodicMemoryStore.cite`

Bind visible episode versions, under their recording identities, to a runtime exposure.

Citation is intentionally bookkeeping-only: it does not call the
review backend and therefore cannot change earned dynamics state.

`cite(memory_ids: list[str], *, namespace: MemoryNamespace, exposure_id: str) -> MemoryCitation`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `memory_ids` | `list[str]` |  | Episode identifiers cited from the delivered context. |
| `namespace` | `MemoryNamespace` |  | Trusted runtime namespace for the delivery. |
| `exposure_id` | `str` |  | Runtime-minted final-delivery identifier. |

Returns: `MemoryCitation` — The validated citation for the requested episode versions.

Raises:

- `ValueError` — If the exposure, cardinality, or any reference is unavailable.

### Method `EpisodicMemoryStore.get_citation`

Return the references cited for an exposure from the authoritative source.

`get_citation(exposure_id: str) -> MemoryCitation | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `exposure_id` | `str` |  | Final-delivery exposure identifier. |

Returns: `MemoryCitation | None` — The durable citation when the backend persists citations, otherwise the process-local one; ``None`` when the exposure is unknown or released.

### Method `EpisodicMemoryStore.release_citation`

Stop admitting reviews for an exposure whose invocation has ended.

The release takes effect in this process immediately. It is callable
from synchronous lifecycle code, so a durable citation is deleted by
the next citation or review; one never reached that way is removed by
the backend's retention pruning.

`release_citation(exposure_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `exposure_id` | `str` |  | Final-delivery exposure identifier to release. |

### Method `EpisodicMemoryStore.review`

Admit cited evidence and apply each review durably at most once.

`review(memory_ids: list[str], signal: ReviewSignal, *, namespace: MemoryNamespace, exposure_id: str) -> list[ReviewReceipt]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `memory_ids` | `list[str]` |  | Episode identifiers attributed to the verified outcome. |
| `signal` | `ReviewSignal` |  | Trusted runtime or coder outcome evidence. |
| `namespace` | `MemoryNamespace` |  | Trusted requesting namespace, checked against the signal. |
| `exposure_id` | `str` |  | Final-delivery exposure previously bound by :meth:`cite`. |

Returns: `list[ReviewReceipt]` — One durable or explicitly ignored receipt per distinct episode.

Raises:

- `ValueError` — If scope, exposure, or delivered-version admission fails.

### Method `EpisodicMemoryStore.list_reviews`

List committed reviews for one namespace; fails visibly when the backend cannot.

`list_reviews(namespace: MemoryNamespace, *, limit: int | None = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `MemoryNamespace` |  | Scope of committed review commands to return. Every set dimension must match; unset dimensions are unconstrained, exactly as in ``build_filter``. |
| `limit` | `int \| None` | `None` | Optional maximum row count after scope filtering and ordering. |

Returns: `list[dict[str, Any]]` — Committed review rows supplied by the configured backend.

Raises:

- `RuntimeError` — If the configured backend cannot list committed reviews.

### Method `EpisodicMemoryStore.record_tool_episode`

Record an episode from a tool execution.

Extracts episode fields from a ToolResult and delegates to
record_episode(). The outcome comes only from ``success`` /
``status`` fields the tool set explicitly (FEAT-892 E4); a result
that sets neither is recorded as ``PARTIAL`` with
``metadata["outcome_verified"] = False`` rather than as a success.
When redaction is requested, it keeps only the exception class and
classified error type from tool text, plus a digest of the failure
signature so a recurring failure can still be graded AGAIN
(issue:c7ba5f8de8ab).

`record_tool_episode(namespace: MemoryNamespace, tool_name: str, tool_args: dict[str, Any], tool_result: Any, user_query: str | None = None, episode_id: str | None = None, *, redact_text: bool = False, error_class: str | None = None, error_signature: str | None = None) -> EpisodicMemory`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `MemoryNamespace` |  | Scoping dimensions. |
| `tool_name` | `str` |  | Name of the tool that was called. |
| `tool_args` | `dict[str, Any]` |  | Arguments passed to the tool. |
| `tool_result` | `Any` |  | The ToolResult from the tool execution. |
| `user_query` | `str \| None` | `None` | The original user query that triggered the tool. |
| `episode_id` | `str \| None` | `None` | Stable id for the episode, so a retried attempt is written once. |
| `redact_text` | `bool` | `False` | Whether to omit the result and raw error text from the episode. |
| `error_class` | `str \| None` | `None` | Exception class retained in a redacted error message. |
| `error_signature` | `str \| None` | `None` | Failure signature the runtime review signal carries for this attempt; a redacted episode stores only its digest under ``metadata["error_signature_digest"]``. |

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

### Method `EpisodicMemoryStore.recall_interactions`

Recall nonfailure interactions with scoped semantic and lexical candidates.

`recall_interactions(query: str, namespace: MemoryNamespace, *, top_k: int = 3, score_threshold: float = 0.3, exclude_session_id: str | None = None, null_dimensions: tuple[str, ...] = ()) -> list[EpisodeSearchResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Natural language query to search for. |
| `namespace` | `MemoryNamespace` |  | Scoping dimensions for filtering. |
| `top_k` | `int` | `3` | Maximum results after interaction eligibility is applied. |
| `score_threshold` | `float` | `0.3` | Minimum lexical term-overlap score from zero to one. |
| `exclude_session_id` | `str \| None` | `None` | Exact non-null session to reject, or ``None`` to reject no session. |
| `null_dimensions` | `tuple[str, ...]` | `()` | Unset namespace dimensions that must match only unset values. |

Returns: `list[EpisodeSearchResult]` — Eligible episodes ranked by the shared episodic dynamics policy.

Raises:

- `ValueError` — If ``top_k`` is negative or ``score_threshold`` is outside zero to one.

### Method `EpisodicMemoryStore.recall_similar`

Recall episodes similar to a query.

Embeds the query and performs vector similarity search with
namespace filtering.

`recall_similar(query: str, namespace: MemoryNamespace, top_k: int = 5, score_threshold: float = 0.3, category: EpisodeCategory | None = None, include_failures_only: bool = False, null_dimensions: tuple[str, ...] = ()) -> list[EpisodeSearchResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Natural language query to search for. |
| `namespace` | `MemoryNamespace` |  | Scoping dimensions for filtering. |
| `top_k` | `int` | `5` | Maximum results. |
| `score_threshold` | `float` | `0.3` | Minimum similarity score (0-1). |
| `category` | `EpisodeCategory \| None` | `None` | Optional category filter (applied post-search). |
| `include_failures_only` | `bool` | `False` | If True, only return failure episodes. |
| `null_dimensions` | `tuple[str, ...]` | `()` | Unset namespace dimensions that must match only episodes leaving them unset, instead of every value (see ``MemoryNamespace.build_filter``). |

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

### Method `EpisodicMemoryStore.get_episodes`

Read episodes by id, keeping only those inside a scope.

Thin passthrough over ``backend.get_by_ids()``. An unknown id and an id outside the scope are
both simply absent. A backend without an id lookup returns no episode, with a WARNING.

`get_episodes(episode_ids: Sequence[str], namespace_filter: dict[str, Any]) -> list[EpisodicMemory]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `episode_ids` | `Sequence[str]` |  | Episode ids to read. |
| `namespace_filter` | `dict[str, Any]` |  | Scope dimensions every returned episode must match. |

Returns: `list[EpisodicMemory]` — The matching episodes.

### Method `EpisodicMemoryStore.mark_forgotten`

Exclude episodes from every future dream cycle without deleting them.

Used when a user forgets a fact that cites these episodes: they never become brain knowledge.

`mark_forgotten(episode_ids: list[str]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `episode_ids` | `list[str]` |  | Episode ids to exclude. |

Returns: `int` — Number of episodes actually updated.

### Method `EpisodicMemoryStore.get_forgotten_derivations`

Return forgotten episodes whose derived brain page is not removed yet.

Thin passthrough over ``backend.get_forgotten_derivations()``. A backend without it returns no
episode, with one WARNING per store.

`get_forgotten_derivations(namespace_filter: dict[str, Any], limit: int = 500) -> list[EpisodicMemory]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace_filter` | `dict[str, Any]` |  | Scope dimensions every returned episode must match. |
| `limit` | `int` | `500` | Maximum number of episodes to return. |

Returns: `list[EpisodicMemory]` — The matching episodes.

### Method `EpisodicMemoryStore.mark_derivation_removed`

Record that the brain page derived from these forgotten episodes is gone.

`mark_derivation_removed(episode_ids: list[str]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `episode_ids` | `list[str]` |  | Forgotten episodes whose page was deleted or found absent. |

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

## Alias `HybridBM25Strategy`

Re-exported from [`parrot.memory.episodic.recall.HybridBM25Strategy`](API-Reference-parrot.memory.episodic.recall).

## Alias `ImportanceScorer`

Re-exported from [`parrot.memory.episodic.scoring.ImportanceScorer`](API-Reference-parrot.memory.episodic.scoring).

## Alias `MemoryCitation`

Re-exported from [`parrot.memory.dynamics.models.MemoryCitation`](API-Reference-parrot.memory.dynamics.models).

## Alias `MemoryNamespace`

Re-exported from [`parrot.memory.episodic.models.MemoryNamespace`](API-Reference-parrot.memory.episodic.models).

## Alias `MemoryParameters`

Re-exported from [`parrot.memory.dynamics.models.MemoryParameters`](API-Reference-parrot.memory.dynamics.models).

## Alias `MemoryRef`

Re-exported from [`parrot.memory.dynamics.models.MemoryRef`](API-Reference-parrot.memory.dynamics.models).

## Alias `MemoryState`

Re-exported from [`parrot.memory.dynamics.models.MemoryState`](API-Reference-parrot.memory.dynamics.models).

## Alias `RecallStrategy`

Re-exported from [`parrot.memory.episodic.recall.RecallStrategy`](API-Reference-parrot.memory.episodic.recall).

## Alias `ReflectionEngine`

Re-exported from [`parrot.memory.episodic.reflection.ReflectionEngine`](API-Reference-parrot.memory.episodic.reflection).

## Alias `ReviewCommand`

Re-exported from [`parrot.memory.dynamics.models.ReviewCommand`](API-Reference-parrot.memory.dynamics.models).

## Alias `ReviewReceipt`

Re-exported from [`parrot.memory.dynamics.models.ReviewReceipt`](API-Reference-parrot.memory.dynamics.models).

## Alias `ReviewSignal`

Re-exported from [`parrot.memory.dynamics.models.ReviewSignal`](API-Reference-parrot.memory.dynamics.models).

## Alias `episode_state_ref`

Re-exported from [`parrot.memory.episodic.recall.episode_state_ref`](API-Reference-parrot.memory.episodic.recall).

## Attribute `logger`

## Alias `query_terms`

Re-exported from [`parrot.memory.lexical.query_terms`](API-Reference-parrot.memory.lexical).

## Alias `rank_episodes`

Re-exported from [`parrot.memory.episodic.recall.rank_episodes`](API-Reference-parrot.memory.episodic.recall).

## Alias `recall_scopes`

Re-exported from [`parrot.memory.episodic.visibility.recall_scopes`](API-Reference-parrot.memory.episodic.visibility).

## Alias `select_grade`

Re-exported from [`parrot.memory.dynamics.grade.select_grade`](API-Reference-parrot.memory.dynamics.grade).

## Alias `visible_to_scope`

Re-exported from [`parrot.memory.episodic.visibility.visible_to_scope`](API-Reference-parrot.memory.episodic.visibility).
