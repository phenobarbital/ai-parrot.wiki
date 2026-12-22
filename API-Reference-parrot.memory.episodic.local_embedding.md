# parrot.memory.episodic.local_embedding

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/memory/episodic/local_embedding.py)

Shared, preloaded local inference in a dedicated process, without blocking async callers.

## Alias `EpisodeEmbeddingProvider`

Re-exported from [`parrot.memory.episodic.embedding.EpisodeEmbeddingProvider`](API-Reference-parrot.memory.episodic.embedding).

## Class `EpisodicEmbeddingConfig`

Explicit local-model settings; omitted configuration keeps lexical recall enabled.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `model_name` | `str` | `_DEFAULT_MODEL` |  |
| `revision` | `str \| None` | `None` |  |
| `dimension` | `int` | `384` |  |
| `device` | `str` | `'cpu'` |  |
| `batch_size` | `int` | `16` |  |
| `cpu_threads` | `int` | `1` |  |
| `local_files_only` | `bool` | `False` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `resolved_revision` | `str \| None` | Pin the built-in model so a later download cannot silently change its vector space. |
| `identity` | `str` | Identify the vector space independently of device and execution settings. |

## Class `SharedEpisodeEmbeddingProvider`

Reference-count a single inference worker per configuration and application process.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `EpisodicEmbeddingConfig` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `identity` | `str` | Return the identity stored alongside vectors to prevent mixed-model comparison. |

### Method `SharedEpisodeEmbeddingProvider.acquire`

Acquire one owner synchronously before any async initialization can interleave.

`acquire(config: EpisodicEmbeddingConfig) -> SharedEpisodeEmbeddingProvider`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `EpisodicEmbeddingConfig` |  |  |

Returns: `SharedEpisodeEmbeddingProvider`

### Method `SharedEpisodeEmbeddingProvider.preload`

Share model loading and warmup across concurrent agent initialization.

`preload() -> None`

### Method `SharedEpisodeEmbeddingProvider.embed`

Encode one query without running model inference in the application process.

`embed(text: str) -> list[float]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `list[float]`

### Method `SharedEpisodeEmbeddingProvider.embed_batch`

Submit one bounded batch to the shared worker.

`embed_batch(texts: list[str]) -> list[list[float]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `texts` | `list[str]` |  |  |

Returns: `list[list[float]]`

### Method `SharedEpisodeEmbeddingProvider.close`

Release an owner and stop the worker after the last agent releases it.

`close() -> None`

## Alias `lazy_import`

Re-exported from [`parrot._imports.lazy_import`](API-Reference-parrot._imports).
