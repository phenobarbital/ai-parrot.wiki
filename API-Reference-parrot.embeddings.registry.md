# parrot.embeddings.registry

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/embeddings/registry.py)

EmbeddingRegistry — Process-wide singleton for embedding model caching.

Provides LRU eviction, per-key async locks for concurrent-safe loading,
GPU memory tracking, and explicit preload/unload APIs.

## Attribute `CacheKey`

## Class `EmbeddingRegistry`

Process-wide singleton for embedding model caching with LRU eviction.

Bots, stores and KBs reuse a wrapper when all five cache key fields match.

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

### Method `EmbeddingRegistry.acquire_skill_encoder`

Join or own one off-loop load. Raise ValueError for invalid names and signal busy capacity.

The first compatible acquisition reserves a slot and constructs the
encoder off the event loop; concurrent acquisitions for the same
name join the same load through a thread-safe ``Future`` and a
shielded loop-local wait, so cancelling one waiter never aborts the
others.  Raw entries are counted separately from the wrapper LRU
and capped by the same ``_max_models`` limit.

`acquire_skill_encoder(model_name: str, *, loader: Callable[[str], Any]) -> SkillEncoderLease`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model_name` | `str` |  | Canonical model identifier from trusted settings. |
| `loader` | `Callable[[str], Any]` |  | Trusted factory called once, off-loop, with the name. |

Returns: `SkillEncoderLease` — A ``SkillEncoderLease`` owning one reference to the shared encoder.  ``lease.reused`` is ``False`` for the cold initiator and ``True`` for joiners.

Raises:

- `ValueError` — If ``model_name`` is empty or not a string.
- `RuntimeError` — ``"skill_encoder_busy"`` when every raw slot is
occupied or the key is being retired.
- `Exception` — Whatever the loader raised, fanned out to every
waiter; the failed entry is forgotten so a retry reloads.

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

Remove all entries matching the model name and type, regardless of
truncation dimension, backend or file name.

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

Return cached wrapper keys as ``(model_name, model_type, matryoshka_dim, backend, file_name, output_dim)``.

`loaded_models() -> List[CacheKey]`

Returns: `List[CacheKey]` — List of tuples ordered from LRU (oldest) to MRU (newest).

### Method `EmbeddingRegistry.stats`

Return a snapshot of cache statistics.

`stats() -> RegistryStats`

Returns: `RegistryStats` — ``RegistryStats`` dataclass with hit/miss/eviction counts and optional GPU memory usage in MB.

### Method `EmbeddingRegistry.clear`

Remove all cached models and free their GPU resources.

Intended for test isolation.  Calls ``free()`` on every cached model.
Additionally retires every raw skill-encoder entry: existing owners
and in-flight uses keep the model alive until the final use exits,
while new acquisitions of a retiring key are rejected with
``RuntimeError("skill_encoder_busy")``.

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

## Class `SkillEncoderLease`

Hold a borrowed encoder. # shortcut: local encoders only, revisit for a second compatible provider.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry` | `'EmbeddingRegistry'` |  |  |
| `key` | `str` |  |  |
| `entry` | `_SkillEncoderEntry` |  |  |
| `model` | `Any` |  |  |
| `reused` | `bool` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `model` | `Any` |  |
| `reused` | `bool` |  |

### Method `SkillEncoderLease.use`

Reserve one pin; RuntimeError("SkillEncoderLease.use() called after release()") after release().

`use() -> SkillEncoderPin`

Returns: `SkillEncoderPin` — A ``SkillEncoderPin`` holding the shared encoder.  The pin is claimed atomically on entry and released exactly once, so an active inference keeps the model alive even across an administrative ``clear()``.

Raises:

- `RuntimeError` — If the lease was already released.

### Method `SkillEncoderLease.release`

Relinquish one owner once, allowing queued and running work to drain.

`release() -> None`

## Class `SkillEncoderPin`

One reserved in-flight use of a shared skill encoder, released exactly once (FEAT-1053).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry` | `'EmbeddingRegistry'` |  |  |
| `key` | `str` |  |  |
| `entry` | `'_SkillEncoderEntry'` |  |  |
| `model` | `Any` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `model` | `Any` |  |

### Method `SkillEncoderPin.claim`

Worker side: reserved -> claimed. False when the pin was already released (the worker must not run).

`claim() -> bool`

Returns: `bool`

### Method `SkillEncoderPin.release_if_unclaimed`

Awaiter side: reserved -> released and unpin; True. False when claimed or already released.

`release_if_unclaimed() -> bool`

Returns: `bool`

### Method `SkillEncoderPin.release`

Idempotent: the first call unpins (outside the pin lock), later calls do nothing.

`release() -> None`

## Alias `lazy_import`

Re-exported from [`parrot._imports.lazy_import`](API-Reference-parrot._imports).
