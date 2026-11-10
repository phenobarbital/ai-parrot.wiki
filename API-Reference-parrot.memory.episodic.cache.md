# parrot.memory.episodic.cache

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/memory/episodic/cache.py)

Redis hot cache for episodic memory.

Caches recent episodes and failures per namespace using Redis data structures:
- ZSET (sorted by timestamp) for recent episodes.
- HASH for full episode data.
- LIST for failure episode IDs.

All operations degrade gracefully when Redis is unavailable.

## Class `EpisodeRedisCache`

Redis-based hot cache for episodic memory.

Stores recent episodes per namespace for fast access without
hitting the backend. All methods return None on Redis errors,
allowing the caller to fall back to the backend transparently.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis_client` | `Any` |  | An async Redis client (redis.asyncio.Redis). |
| `default_ttl` | `int` | `3600` | TTL in seconds for cached data (default: 1 hour). |
| `max_recent` | `int` | `50` | Maximum recent episodes per namespace in the ZSET. |
| `key_prefix` | `str` | `'episodic'` | Base prefix for all Redis keys. |

### Method `EpisodeRedisCache.cache_episode`

Cache an episode in Redis.

Stores the episode as a HASH, adds it to the recent ZSET,
and (if it's a failure) prepends its ID to the failures LIST.

`cache_episode(namespace: MemoryNamespace, episode: EpisodicMemory) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `MemoryNamespace` |  | The namespace scope for cache keys. |
| `episode` | `EpisodicMemory` |  | The episode to cache. |

### Method `EpisodeRedisCache.get_recent`

Get recent episodes from the cache.

`get_recent(namespace: MemoryNamespace, limit: int = 10) -> list[EpisodicMemory] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `MemoryNamespace` |  | The namespace scope. |
| `limit` | `int` | `10` | Maximum number of episodes to return. |

Returns: `list[EpisodicMemory] | None` — List of episodes ordered by recency, or None on cache miss/error.

### Method `EpisodeRedisCache.get_failures`

Get cached failure episodes.

`get_failures(namespace: MemoryNamespace, limit: int = 5) -> list[EpisodicMemory] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `MemoryNamespace` |  | The namespace scope. |
| `limit` | `int` | `5` | Maximum number of failures to return. |

Returns: `list[EpisodicMemory] | None` — List of failure episodes, or None on cache miss/error.

### Method `EpisodeRedisCache.get_episode`

Get a single cached episode.

`get_episode(namespace: MemoryNamespace, episode_id: str) -> EpisodicMemory | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `MemoryNamespace` |  | The namespace scope. |
| `episode_id` | `str` |  | The episode to retrieve. |

Returns: `EpisodicMemory | None` — The episode, or None on cache miss/error.

### Method `EpisodeRedisCache.invalidate`

Invalidate all cached data for a namespace.

Deletes the recent ZSET, failures LIST, and all individual
episode HASHes referenced by the ZSET.

`invalidate(namespace: MemoryNamespace) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `MemoryNamespace` |  | The namespace to invalidate. |

## Alias `EpisodicMemory`

Re-exported from [`parrot.memory.episodic.models.EpisodicMemory`](API-Reference-parrot.memory.episodic.models).

## Alias `MemoryNamespace`

Re-exported from [`parrot.memory.episodic.models.MemoryNamespace`](API-Reference-parrot.memory.episodic.models).

## Attribute `logger`
