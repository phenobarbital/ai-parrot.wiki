# parrot.memory.cache

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/memory/cache.py)

## Class `CacheMixin`

Mixin to add caching capabilities using Redis.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis_url` | `str` | `None` |  |
| `**kwargs` |  | `{}` |  |

### Method `CacheMixin.get`

Get a cached value from Redis based on the query type and parameters.

`get(query_type: str, **params) -> Optional[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query_type` | `str` |  |  |
| `**params` |  | `{}` |  |

Returns: `Optional[Any]`

### Method `CacheMixin.set`

Save result to cache with TTL (async).

`set(query_type: str, value: Any, ttl: Optional[int] = None, **params)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query_type` | `str` |  |  |
| `value` | `Any` |  |  |
| `ttl` | `Optional[int]` | `None` |  |
| `**params` |  | `{}` |  |

### Method `CacheMixin.invalidate_cache`

Invalidate cache related to an object (async).

`invalidate_cache(object_oid: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `object_oid` | `str` |  |  |

### Method `CacheMixin.clear_all`

Clear all hierarchy cache (async).

`clear_all()`

## Attribute `P`

## Alias `REDIS_URL`

Re-exported from [`parrot.conf.REDIS_URL`](API-Reference-parrot.conf).

## Attribute `T`

## Function `cached_query`

Decorator to cache the result of async methods in classes
that inherit from CacheMixin.

Usage:
```python
@cached_query("get_superiors", ttl=600)
def get_all_superiors(self, employee_oid: str):
    ...
```

`cached_query(query_type: str, ttl: Optional[int] = None) -> Callable[[Callable[P, asyncio.Future[T]]], Callable[P, asyncio.Future[T]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query_type` | `str` |  |  |
| `ttl` | `Optional[int]` | `None` |  |

Returns: `Callable[[Callable[P, asyncio.Future[T]]], Callable[P, asyncio.Future[T]]]`
