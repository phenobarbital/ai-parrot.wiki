# parrot.memory.episodic.embedding

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/memory/episodic/embedding.py)

Embedding provider for episodic memory.

Lazy-loads sentence-transformers on first use. Uses asyncio.to_thread()
for non-blocking embedding in async contexts.

## Class `EpisodeEmbeddingProvider`

Lazy-loading sentence-transformers embedding provider.

The model is loaded only on the first call to embed() or embed_batch(),
keeping import time minimal for applications that don't need embeddings
immediately.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model_name` | `str` | `'sentence-transformers/all-MiniLM-L6-v2'` | HuggingFace model identifier. |
| `dimension` | `int` | `384` | Expected embedding dimension (validated on first load). |
| `device` | `str` | `'cpu'` | Torch device string ("cpu", "cuda", etc.). |
| `batch_size` | `int` | `32` | Maximum batch size for embed_batch(). |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `dimension` | `int` | Return the embedding dimension. |

### Method `EpisodeEmbeddingProvider.embed`

Embed a single text string.

Lazy-loads the model on first call. Runs encoding in a thread
to avoid blocking the event loop.

`embed(text: str) -> list[float]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Text to embed. |

Returns: `list[float]` — Embedding vector of length self.dimension.

### Method `EpisodeEmbeddingProvider.embed_batch`

Embed multiple texts efficiently.

Lazy-loads the model on first call. Runs encoding in a thread
to avoid blocking the event loop.

`embed_batch(texts: list[str]) -> list[list[float]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `texts` | `list[str]` |  | List of texts to embed. |

Returns: `list[list[float]]` — List of embedding vectors.

### Method `EpisodeEmbeddingProvider.get_searchable_text`

Build the text used for embedding an episode.

Concatenates situation, action_taken, and lesson_learned
(if available) into a single searchable string.

`get_searchable_text(episode: EpisodicMemory) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `episode` | `EpisodicMemory` |  | The episode to build text for. |

Returns: `str` — Formatted text for embedding.

## Alias `EpisodicMemory`

Re-exported from [`parrot.memory.episodic.models.EpisodicMemory`](API-Reference-parrot.memory.episodic.models).

## Alias `lazy_import`

Re-exported from [`parrot._imports.lazy_import`](API-Reference-parrot._imports).

## Attribute `logger`
