# parrot.knowledge.ontology.cache

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/ontology/cache.py)

Redis cache helpers for ontology pipeline results.

Provides key building, serialization, TTL management, and pattern-based
invalidation for the full ontology RAG pipeline cache.

FEAT-159 (TASK-1099): Extended with ``subscribe_invalidation()`` — a long-running
async coroutine that listens to the Redis ``ontology:invalidate:*`` pub/sub channel
and triggers both in-memory manager invalidation and Redis key deletion on receipt.

## Alias `EnrichedContext`

Re-exported from [`parrot.knowledge.ontology.schema.EnrichedContext`](API-Reference-parrot.knowledge.ontology.schema).

## Class `OntologyCache`

Redis cache for ontology pipeline results.

Cache key format: ``{prefix}:{tenant}:{user}:{pattern}``
Extended format (FEAT-158): ``{prefix}:{tenant}:{user}:{pattern}:e={k1}={v1},...``
when ``resolved_entities`` is provided and non-empty.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis_client` | `Any` | `None` | An async Redis client (aioredis or redis.asyncio). |

### Method `OntologyCache.build_key`

Build a cache key for a pipeline result.

When ``resolved_entities`` is provided and non-empty, appends a
deterministic suffix ``':e={k1}={v1},{k2}={v2},...'`` (sorted by key)
to prevent cross-target cache poisoning (FEAT-158).

Backwards compatible: omitting ``resolved_entities`` (or passing
``None`` or ``{}``) returns the identical key as the pre-FEAT-158
format ``'{prefix}:{tenant_id}:{user_id}:{pattern}'``.

`build_key(tenant_id: str, user_id: str, pattern: str, resolved_entities: dict[str, str] | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | Tenant identifier. |
| `user_id` | `str` |  | User identifier. |
| `pattern` | `str` |  | Traversal pattern name. |
| `resolved_entities` | `dict[str, str] \| None` | `None` | Optional mapping of rule_name → graph _id from entity extraction (FEAT-158). Sorted by key for determinism. |

Returns: `str` — Formatted cache key string.

### Method `OntologyCache.get`

Retrieve a cached EnrichedContext.

`get(key: str) -> EnrichedContext | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  | Cache key. |

Returns: `EnrichedContext | None` — EnrichedContext if found, None on cache miss or error.

### Method `OntologyCache.set`

Store an EnrichedContext in cache.

`set(key: str, context: EnrichedContext, ttl: int | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  | Cache key. |
| `context` | `EnrichedContext` |  | EnrichedContext to cache. |
| `ttl` | `int \| None` | `None` | TTL in seconds. If None, uses ONTOLOGY_CACHE_TTL from conf. |

### Method `OntologyCache.invalidate_tenant`

Delete all cache keys for a specific tenant.

`invalidate_tenant(tenant_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | Tenant identifier. |

### Method `OntologyCache.invalidate_all`

Delete all ontology cache keys across all tenants.

`invalidate_all() -> None`

### Method `OntologyCache.subscribe_invalidation`

Subscribe to ontology:invalidate:* and trigger cache + manager invalidation.

Long-running coroutine designed to be launched with
``asyncio.create_task()`` during application bootstrap.

On each ``pmessage`` received on the ``ontology:invalidate:<tenant_id>``
channel, this method:
1. Extracts ``tenant_id`` from the channel name.
2. Calls ``manager.invalidate(tenant_id)`` (sync — clears in-memory cache).
3. Calls ``self.invalidate_tenant(tenant_id)`` (async — deletes Redis keys).

If the Redis connection drops, the error is logged and the method
attempts to resubscribe after a short delay.

`subscribe_invalidation(manager: 'TenantOntologyManager') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager` | `'TenantOntologyManager'` |  | ``TenantOntologyManager`` whose in-memory cache will be invalidated alongside the Redis key cache. |

## Alias `TenantOntologyManager`

Re-exported from [`parrot.knowledge.ontology.tenant.TenantOntologyManager`](API-Reference-parrot.knowledge.ontology.tenant).

## Attribute `logger`
