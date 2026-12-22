# parrot.memory.episodic.backends.faiss

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/memory/episodic/backends/faiss.py)

FAISS backend for episodic memory storage (local development).

In-memory FAISS index + dict storage with optional disk persistence.
Namespace filters are applied post-search since FAISS has no SQL.

## Alias `EpisodeSearchResult`

Re-exported from [`parrot.memory.episodic.models.EpisodeSearchResult`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodicMemory`

Re-exported from [`parrot.memory.episodic.models.EpisodicMemory`](API-Reference-parrot.memory.episodic.models).

## Class `FAISSBackend`

FAISS-based backend for local development without PostgreSQL.

Uses an in-memory FAISS IndexFlatIP (inner product on L2-normalized
vectors = cosine similarity) with optional disk persistence.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dimension` | `int` | `384` | Embedding vector dimension. |
| `persistence_path` | `str \| None` | `None` | Directory for saving index and episodes to disk. If None, runs purely in-memory. |
| `max_episodes` | `int` | `10000` | Maximum number of episodes to keep. When exceeded, the oldest episodes are removed. |
| `auto_save_interval` | `int` | `100` | Save to disk every N store() calls. Only applies when persistence_path is set. |

### Method `FAISSBackend.configure`

Load persisted data if available.

`configure() -> None`

### Method `FAISSBackend.close`

Save to disk if persistence is enabled.

`close() -> None`

### Method `FAISSBackend.store`

Store an episode in the FAISS index and dict.

If the episode has an embedding, it's added to the FAISS index.
Enforces max_episodes cap by removing oldest episodes.

`store(episode: EpisodicMemory) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `episode` | `EpisodicMemory` |  |  |

Returns: `str`

### Method `FAISSBackend.search_similar`

Search by vector similarity after namespace pre-filtering.

FAISS does not support SQL-like filters, so this backend selects the
complete scoped candidate set before calculating similarity and
applying ``top_k``. This avoids losing an in-scope record when many
higher-scoring records belong to another scope.

`search_similar(embedding: list[float], namespace_filter: dict[str, Any], top_k: int = 5, score_threshold: float = 0.3, include_failures_only: bool = False) -> list[EpisodeSearchResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `embedding` | `list[float]` |  |  |
| `namespace_filter` | `dict[str, Any]` |  |  |
| `top_k` | `int` | `5` |  |
| `score_threshold` | `float` | `0.3` |  |
| `include_failures_only` | `bool` | `False` |  |

Returns: `list[EpisodeSearchResult]`

### Method `FAISSBackend.get_recent`

Get recent episodes matching the namespace filter.

`get_recent(namespace_filter: dict[str, Any], limit: int = 10, since: datetime | None = None) -> list[EpisodicMemory]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace_filter` | `dict[str, Any]` |  |  |
| `limit` | `int` | `10` |  |
| `since` | `datetime \| None` | `None` |  |

Returns: `list[EpisodicMemory]`

### Method `FAISSBackend.get_failures`

Get recent failure episodes for an agent.

`get_failures(agent_id: str, tenant_id: str = 'default', limit: int = 5) -> list[EpisodicMemory]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  |  |
| `tenant_id` | `str` | `'default'` |  |
| `limit` | `int` | `5` |  |

Returns: `list[EpisodicMemory]`

### Method `FAISSBackend.delete_expired`

Delete episodes past their expires_at timestamp.

`delete_expired() -> int`

Returns: `int`

### Method `FAISSBackend.count`

Count episodes matching a namespace filter.

`count(namespace_filter: dict[str, Any]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace_filter` | `dict[str, Any]` |  |  |

Returns: `int`

### Method `FAISSBackend.update_metadata`

Merge ``patch`` into the in-memory ``metadata`` dict of episodes.

Auto-saves afterwards (when persistence is enabled) so the patch
survives a save/load round-trip. Unknown ids are ignored.

`update_metadata(episode_ids: list[str], patch: dict[str, Any]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `episode_ids` | `list[str]` |  | Episode ids to patch. |
| `patch` | `dict[str, Any]` |  | Key-value pairs merged into each episode's ``metadata``. |

Returns: `int` — Number of episodes actually updated.

### Method `FAISSBackend.save`

Save FAISS index and episodes to disk.

`save() -> None`

### Method `FAISSBackend.load`

Load FAISS index and episodes from disk.

`load() -> None`

## Attribute `logger`

## Alias `quiet_faiss_loader`

Re-exported from [`parrot.utils.faiss_logging.quiet_faiss_loader`](API-Reference-parrot.utils.faiss_logging).
