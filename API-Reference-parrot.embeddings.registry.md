# parrot.embeddings.registry

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/embeddings/registry.py)

EmbeddingRegistry — Process-wide singleton for embedding model caching.

Provides LRU eviction, per-key async locks for concurrent-safe loading,
GPU memory tracking, and explicit preload/unload APIs.

## Attribute `CacheKey`

## Class `EmbeddingRegistry`

Process-wide singleton for embedding model caching with LRU eviction.

Caches instances by ``(model_name, model_type)`` key.  Multiple
bots/stores/KBs sharing the same model name reuse a single instance.

Eviction is LRU (Least Recently Used) and triggers when the cache
exceeds ``max_models``.  Eviction calls ``model.free()`` and logs a
warning so operators can tune ``max_models``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_models` | `int` | `None` |  |

### Method `EmbeddingRegistry.instance`

Get or create the process-wide singleton.

`instance(max_models: int = None) -> 'EmbeddingRegistry'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_models` | `int` | `None` | Override the LRU cache size.  Only respected on the *first* call — subsequent calls return the existing instance. |

Returns: `'EmbeddingRegistry'` — The singleton ``EmbeddingRegistry`` instance.

### Method `EmbeddingRegistry.get_or_create`

Get a cached model or create and cache it on first access.

Async-safe: concurrent calls for the **same** ``(model_name,
model_type)`` key await a per-key lock so the model is loaded
exactly once.  Requests for *different* keys proceed in parallel.

`get_or_create(model_name: str, model_type: str = 'huggingface', **kwargs) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model_name` | `str` |  | Model identifier. |
| `model_type` | `str` | `'huggingface'` | Embedding backend (default ``"huggingface"``). |
| `**kwargs` |  | `{}` | Extra arguments forwarded to the model constructor. |

Returns: `Any` — A cached (or freshly created) ``EmbeddingModel`` instance.

### Method `EmbeddingRegistry.preload`

Eagerly load a list of models into the registry cache.

Each dict must contain at least ``model_name``; ``model_type``
defaults to ``"huggingface"``.

`preload(models: List[Dict[str, str]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `models` | `List[Dict[str, str]]` |  | List of dicts like ``{"model_name": ..., "model_type": ...}``. |

### Method `EmbeddingRegistry.unload`

Remove a model from the cache and free its resources.

FEAT-150: removes ALL Matryoshka variants of the model (i.e. all
3-tuple keys whose first two elements match ``model_name`` and
``model_type``).  This matches operator intent — "forget this model"
means all cached truncation-dim variants should be evicted.

`unload(model_name: str, model_type: str = 'huggingface') -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model_name` | `str` |  | Model identifier. |
| `model_type` | `str` | `'huggingface'` | Embedding backend (default ``"huggingface"``). |

Returns: `bool` — ``True`` if at least one cached entry was removed; ``False`` if the model was not found in the cache.

### Method `EmbeddingRegistry.get_or_create_sync`

Sync variant of ``get_or_create`` for non-async contexts.

Uses a ``threading.Lock`` for mutual exclusion.  Does NOT call
``asyncio.run()`` — safe inside a running event loop.

`get_or_create_sync(model_name: str, model_type: str = 'huggingface', **kwargs) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model_name` | `str` |  | Model identifier. |
| `model_type` | `str` | `'huggingface'` | Embedding backend (default ``"huggingface"``). |
| `**kwargs` |  | `{}` | Extra arguments forwarded to the model constructor. |

Returns: `Any` — A cached (or freshly created) ``EmbeddingModel`` instance.

### Method `EmbeddingRegistry.loaded_models`

Return the list of currently cached ``(model_name, model_type)`` keys.

`loaded_models() -> List[CacheKey]`

Returns: `List[CacheKey]` — List of tuples ordered from LRU (oldest) to MRU (newest).

### Method `EmbeddingRegistry.stats`

Return a snapshot of cache statistics.

`stats() -> RegistryStats`

Returns: `RegistryStats` — ``RegistryStats`` dataclass with hit/miss/eviction counts and optional GPU memory usage in MB.

### Method `EmbeddingRegistry.clear`

Remove all cached models and free their GPU resources.

Intended for test isolation.  Calls ``free()`` on every cached model.

`clear() -> None`

## Class `RegistryStats`

Statistics exposed by the EmbeddingRegistry.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `loaded_models` | `int` | `0` |  |
| `cache_hits` | `int` | `0` |  |
| `cache_misses` | `int` | `0` |  |
| `evictions` | `int` | `0` |  |
| `gpu_memory_mb` | `Optional[float]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `loaded_models` | `int` | `0` |  |
| `cache_hits` | `int` | `0` |  |
| `cache_misses` | `int` | `0` |  |
| `evictions` | `int` | `0` |  |
| `gpu_memory_mb` | `Optional[float]` | `None` |  |

## Alias `lazy_import`

Re-exported from [`parrot._imports.lazy_import`](API-Reference-parrot._imports).
