# parrot.registry.routing.cache

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/registry/routing/cache.py)

Asyncio-safe LRU cache for store routing decisions (FEAT-111 Module 6).

``functools.lru_cache`` silently misbehaves on async methods — it caches the
coroutine object instead of the awaited result.  This module provides a small
``asyncio.Lock``-guarded LRU implemented over ``collections.OrderedDict``.

Usage::

    from parrot.registry.routing import DecisionCache, build_cache_key

    cache = DecisionCache(maxsize=256)
    key = build_cache_key(query, ("pgvector", "arango"))
    decision = await cache.get(key)
    if decision is None:
        decision = ... # compute it
        await cache.put(key, decision)

## Class `DecisionCache`

Asyncio-safe LRU cache for :class:`~parrot.registry.routing.StoreRoutingDecision`.

Uses :class:`collections.OrderedDict` + :class:`asyncio.Lock` to provide
a thread/coroutine-safe LRU without requiring ``functools.lru_cache`` (which
does not work correctly with async methods).

.. note::
    Returned ``StoreRoutingDecision`` objects are **not** deep-copied.
    Callers must not mutate them.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `maxsize` | `int` |  | Maximum number of entries.  ``0`` disables the cache (all ``get`` calls return ``None``; ``put`` calls are no-ops). |

### Method `DecisionCache.get`

Retrieve *key* from the cache, promoting it to MRU position.

`get(key: str) -> Optional[StoreRoutingDecision]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  | Cache key produced by :func:`build_cache_key`. |

Returns: `Optional[StoreRoutingDecision]` — The cached :class:`StoreRoutingDecision`, or ``None`` on miss / when the cache is disabled.

### Method `DecisionCache.put`

Store *decision* under *key*, evicting the LRU entry if needed.

`put(key: str, decision: StoreRoutingDecision) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  | Cache key produced by :func:`build_cache_key`. |
| `decision` | `StoreRoutingDecision` |  | Routing decision to cache.  Must not be mutated after calling this method. |

## Alias `StoreRoutingDecision`

Re-exported from [`parrot.registry.routing.models.StoreRoutingDecision`](API-Reference-parrot.registry.routing.models).

## Function `build_cache_key`

Build a stable, compact cache key.

Normalisation: lowercase + collapse whitespace + strip leading/trailing
whitespace.  The sorted *store_fingerprint* tuple is included so that a
change in available stores invalidates stale decisions.

`build_cache_key(query: str, store_fingerprint: tuple[str, ...]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Raw user query string. |
| `store_fingerprint` | `tuple[str, ...]` |  | Sorted tuple of store-type strings (or other stable identifiers) that uniquely identifies the current store configuration. |

Returns: `str` — A 64-character hex string (SHA-256).
