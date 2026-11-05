# parrot.embeddings.huggingface

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-embeddings/src/parrot/embeddings/huggingface.py)

## Alias `EMBEDDING_MODELS`

Re-exported from [`parrot.embeddings.catalog.EMBEDDING_MODELS`](API-Reference-parrot.embeddings.catalog).

## Alias `EmbeddingModel`

Re-exported from [`parrot.embeddings.base.EmbeddingModel`](API-Reference-parrot.embeddings.base).

## Alias `HUGGINGFACE_EMBEDDING_CACHE_DIR`

Re-exported from [`parrot.conf.HUGGINGFACE_EMBEDDING_CACHE_DIR`](API-Reference-parrot.conf).

## Alias `MatryoshkaConfig`

Re-exported from [`parrot.embeddings.matryoshka.MatryoshkaConfig`](API-Reference-parrot.embeddings.matryoshka).

## Class `ModelType`

Enumerator for different model types used in embeddings.

## Class `SentenceTransformerModel`

A wrapper class for HuggingFace sentence-transformers embeddings.

Supports optional Matryoshka Representation Learning (MRL) truncation via
the ``matryoshka`` kwarg.  When enabled, ``embed_documents`` and
``embed_query`` slice the native-dim output to the requested dimension and
re-apply L2 normalisation so cosine similarity remains correct in the
lower-dimensional space.  ``get_embedding_dimension()`` then reports the
truncated dimension, so downstream consumers (pgvector table creation) see
the correct size.

The truncation is implemented with a plain numpy slice + renorm — we do NOT
rely on ``SentenceTransformer.encode(truncate_dim=N)`` because that
parameter is only available in newer sentence-transformers versions and the
project does not pin to those.

FEAT-237: Added ``backend`` and ``file_name`` kwargs for ONNX/OpenVINO
CPU-optimised inference via ``sentence-transformers>=5.0.0``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model_name` | `str` |  | The name of the Hugging Face model to load. |
| `matryoshka` | `Optional[dict]` | `None` | Optional Matryoshka truncation config dict with shape ``{"enabled": bool, "dimension": int}``.  When ``None`` or ``{}`` the model behaves exactly as before FEAT-150. |
| `backend` | `Optional[str]` | `None` | Optional inference backend for CPU-optimised inference. One of ``"torch"`` (default), ``"onnx"``, or ``"openvino"``. Requires ``sentence-transformers>=5.0.0`` and the corresponding optional runtime (``optimum[onnxruntime]`` or ``openvino``). When ``None``, defaults to standard torch behaviour. |
| `file_name` | `Optional[str]` | `None` | Optional quantized model filename within the model repo, e.g. ``"model_quantized.onnx"`` for ONNX int8 quantized models. Forwarded to ``SentenceTransformer`` via ``model_kwargs``. Only used when ``backend`` is set; has no effect otherwise. |
| `**kwargs` |  | `{}` | Additional keyword arguments forwarded to the parent ``EmbeddingModel.__init__`` and ultimately to ``SentenceTransformer``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `model_name` | `str` |  |
| `model` |  | Return the raw SentenceTransformer model, syncing dimension on load.  Extends the base ``model`` property to ensure ``self._dimension`` is populated after the lazy load.  The base property sets ``_dimension`` only on the registry-cached wrapper, not on the calling instance. This override propagates the effective dimension (honoring the Matryoshka override) to ``self`` so that :meth:`get_embedding_dimension` returns the correct value. |

### Method `SentenceTransformerModel.embed_documents`

Encode documents, applying the family-specific passage prefix.

Overrides :meth:`EmbeddingModel.embed_documents` so that E5/BGE
models receive the prefix they were trained on. Without this,
retrieval quality collapses — similarity scores cluster near
the centroid and ranking becomes essentially random.

When Matryoshka truncation is active (``self._matryoshka_dim`` is
set), the native-dim vectors are sliced to the requested dimension
and L2-renormalised before being returned.

`embed_documents(texts: List[str], batch_size: Optional[int] = None) -> List[List[float]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `texts` | `List[str]` |  |  |
| `batch_size` | `Optional[int]` | `None` |  |

Returns: `List[List[float]]`

### Method `SentenceTransformerModel.embed_query`

Encode a query, applying the family-specific query prefix.

Overrides :meth:`EmbeddingModel.embed_query` for the same
reason as :meth:`embed_documents` — E5 models in particular
are trained with asymmetric ``query:`` / ``passage:`` markers
and degrade badly when either side is omitted.

When Matryoshka truncation is active, the result is sliced and
renormalised before ``embedding = result[0]`` is extracted.

`embed_query(text: str, as_nparray: bool = False) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `as_nparray` | `bool` | `False` |  |

Returns: `Any`

### Method `SentenceTransformerModel.encode`

`encode(texts: List[str], **kwargs) -> np.ndarray`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `texts` | `List[str]` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `np.ndarray`

## Alias `lazy_import`

Re-exported from [`parrot._imports.lazy_import`](API-Reference-parrot._imports).

## Attribute `logger`

## Alias `validate_against_catalog`

Re-exported from [`parrot.embeddings.matryoshka.validate_against_catalog`](API-Reference-parrot.embeddings.matryoshka).
