# parrot.embeddings.graphindex

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/embeddings/graphindex.py)

GraphIndexEmbedder — framework-side Embedder adapter (FEAT-540 M2).

Batch-embeds ``UniversalNode`` summaries and titles via
``EmbeddingModel.encode()`` and builds an in-memory FAISS hot index. Durable
vectors are a backend capability (``EmbeddingPersistence``); use
:meth:`GraphIndexEmbedder.vectors` to hand them over.

## Alias `EmbeddingRegistry`

Re-exported from [`parrot.embeddings.registry.EmbeddingRegistry`](API-Reference-parrot.embeddings.registry).

## Class `GraphIndexEmbedder`

Batch-embed UniversalNode summaries and manage vector indices.

Provides an in-memory FAISS index for fast similarity search
(satisfies the ``Embedder`` protocol).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model_name` | `str` | `'default'` | Name of the embedding model to use via ``EmbeddingRegistry``. |
| `dimension` | `int` | `384` | Embedding vector dimension.  Must match the model output. Defaults to 384 (all-MiniLM-L6-v2 style). |
| `model_type` | `str` | `'huggingface'` | Embedding provider passed to ``EmbeddingRegistry`` (``"huggingface"``, ``"openai"``, ``"google"``...). |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `index` | `faiss.IndexFlatL2` |  |
| `model_key` | `str` | ``"<model_type>:<model_name>"`` — the ``model`` stored with each vector. |

### Method `GraphIndexEmbedder.embed_nodes`

Batch-embed nodes and populate ``embedding_ref``.

Processes nodes in batches.  If embedding fails for a batch, all
nodes in that batch are persisted with ``embedding_ref=None`` and
the error is logged.

`embed_nodes(nodes: list[UniversalNode], batch_size: int = 64) -> list[UniversalNode]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `nodes` | `list[UniversalNode]` |  | List of ``UniversalNode`` instances to embed. |
| `batch_size` | `int` | `64` | Number of nodes per embedding call. |

Returns: `list[UniversalNode]` — The same nodes with ``embedding_ref`` populated (or ``None`` on failure).

### Method `GraphIndexEmbedder.search_similar`

Search for similar nodes by text query using FAISS.

`search_similar(query_text: str, top_k: int = 10) -> list[tuple[str, float]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query_text` | `str` |  | Natural language query text. |
| `top_k` | `int` | `10` | Maximum number of results to return. |

Returns: `list[tuple[str, float]]` — List of ``(node_id, distance)`` tuples sorted by ascending L2 distance (smaller = more similar).

### Method `GraphIndexEmbedder.get_embedding`

Retrieve the embedding vector for a specific node.

`get_embedding(node_id: str) -> Optional[np.ndarray]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  | The node to look up. |

Returns: `Optional[np.ndarray]` — A ``numpy.ndarray`` of shape ``(dimension,)``, or ``None`` if the node is not indexed.

### Method `GraphIndexEmbedder.vectors`

Return the hot vectors keyed by node_id.

Intended for ``EmbeddingPersistence.upsert_embeddings``.

`vectors() -> dict[str, np.ndarray]`

Returns: `dict[str, np.ndarray]` — Mapping of node_id to its float32 vector reconstructed from the FAISS index (last position wins for duplicated node ids).

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Function `attach_hot_index`

Return the ``GraphIndexToolkit`` kwargs exposing the embedder's hot index.

Single reader of the embedder's private FAISS wiring; accepts both
``GraphIndexEmbedder`` and ``HashingGraphEmbedder``.

`attach_hot_index(embedder: Any) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `embedder` | `Any` |  | Embedder exposing ``index`` and ``_node_id_map``. |

Returns: `dict[str, Any]` — Dict with ``faiss_index`` and ``node_id_list``.

## Attribute `logger`

## Alias `quiet_faiss_loader`

Re-exported from [`parrot.utils.faiss_logging.quiet_faiss_loader`](API-Reference-parrot.utils.faiss_logging).
