# parrot.embeddings.catalog

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/embeddings/catalog.py)

Curated catalog of supported embedding models.

Single source of truth for all embedding models available in the system.
Add new models here — they become available to APIs and frontends automatically.

Each entry includes a ``use_case`` list so consumers can filter models by
intended workload (similarity, retrieval, clustering, multilingual, code,
qa, long-context, instruct, asymmetric, symmetric).

Schema validation is performed at module import time via ``EmbeddingModelEntry``
(Pydantic v2). The runtime object remains a plain ``list[dict]`` for
JSON-serialisation compatibility with the consumer API.

## Attribute `EMBEDDING_MODELS`

Type: `List[Dict[str, Any]]`

## Class `EmbeddingModelEntry`

Validation schema for a single catalog entry.

Used at module import time to guarantee every entry in
EMBEDDING_MODELS is well-formed. The runtime exposed object remains
a plain dict for JSON-serialisation compatibility with the consumer API.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  | HuggingFace model identifier or provider model ID. |
| `provider` | `Provider` |  | One of ``"huggingface"``, ``"openai"``, ``"google"``. |
| `name` | `str` |  | Human-readable display name. |
| `dimension` | `int` |  | Embedding vector dimensionality (must be > 0). |
| `multilingual` | `bool` |  | Whether the model supports multiple languages. |
| `language` | `str` |  | Primary language code (``"en"``, ``"multi"``, etc.). |
| `use_case` | `list[UseCaseTag]` |  | List of applicable use-case tags. |
| `description` | `str` |  | Short prose description for operator UIs. |
| `metric_recommended` | `Metric` |  | Similarity metric the model was trained with. |
| `requires_prefix` | `bool` |  | Whether query / passage prefixes are required. |
| `prefix_query` | `Optional[str]` | `None` | Prefix prepended to query text (if any). |
| `prefix_passage` | `Optional[str]` | `None` | Prefix prepended to passage text (if any). |
| `normalized_output` | `bool` |  | Whether the model outputs L2-normalised vectors. |
| `max_seq_length` | `int` |  | Maximum input token length supported by the model. |
| `hnsw_compatible` | `bool` |  | Whether pgvector HNSW indexing is supported (dimension <= 2000). |
| `license` | `str` |  | SPDX license identifier or ``"proprietary"``. |
| `recommended_score_threshold` | `float` |  | Minimum similarity score below which retrieved chunks should be discarded by RAG consumers. Units match ``metric_recommended`` — for cosine/L2-normalised models the value sits in ``[0.0, 1.0]``; for raw dot product on non-normalised models (e.g. ``multi-qa-mpnet-base-dot-v1``) it can exceed 1.0. The global default of 0.7 is too aggressive for several models — for example ``multi-qa-mpnet-base-cos-v1`` naturally produces scores in the 0.30-0.55 range. |
| `recommended_search_limit` | `int` |  | Default top-k for vector retrieval that consumers should use when the operator has not configured one. Heavyweight instruct/long-context models warrant a smaller pool than fast lightweight encoders. |
| `matryoshka_dimensions` | `Optional[list[int]]` | `None` | Optional list of supported Matryoshka dims. |
| `backend` | `Optional[Literal['torch', 'onnx', 'openvino']]` | `None` |  |

## Attribute `Metric`

## Attribute `Provider`

## Attribute `USE_CASE_DESCRIPTIONS`

Type: `Dict[str, str]`

## Attribute `UseCaseTag`

## Function `get_embedding_models`

Return the curated list of embedding models, optionally filtered.

All active filters compose with AND semantics — only entries satisfying
every non-``None`` filter are returned.

`get_embedding_models(provider: Optional[str] = None, use_case: Optional[str] = None, metric: Optional[str] = None, max_dims: Optional[int] = None, hnsw_compatible: Optional[bool] = None, requires_prefix: Optional[bool] = None) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `Optional[str]` | `None` | Filter by provider name (``"huggingface"``, ``"openai"``, ``"google"``). If ``None``, no provider filtering is applied. |
| `use_case` | `Optional[str]` | `None` | Filter by use case tag (``"similarity"``, ``"retrieval"``, ``"clustering"``, ``"multilingual"``, ``"code"``, ``"qa"``, ``"long-context"``, ``"instruct"``, ``"asymmetric"``, ``"symmetric"``). If ``None``, no use-case filtering is applied. |
| `metric` | `Optional[str]` | `None` | Filter by recommended similarity metric (``"cosine"``, ``"dot"``, ``"l2"``). If ``None``, no metric filtering is applied. |
| `max_dims` | `Optional[int]` | `None` | Keep only models whose ``dimension <= max_dims``. If ``None``, no dimension cap is applied. |
| `hnsw_compatible` | `Optional[bool]` | `None` | If ``True``, return only models whose ``hnsw_compatible`` flag is ``True`` (dimension <= 2000 for pgvector HNSW). If ``False``, return only non-HNSW-compatible models. If ``None``, no filtering on this field. |
| `requires_prefix` | `Optional[bool]` | `None` | If ``True``, return only prefix-requiring models. If ``False``, return only models that do not require prefixes. If ``None``, no filtering on this field. |

Returns: `List[Dict[str, Any]]` — List of embedding model descriptor dicts satisfying all active filters.

## Function `get_model_recommendations`

Return per-model retrieval recommendations from the catalog.

Provides default ``score_threshold`` and ``search_limit`` values that
consumers (chatbots, RAG pipelines, vector-store handlers) should use
when the operator has not configured them explicitly. The global
fallback of ``0.7`` is too aggressive for several models — e.g.
``multi-qa-mpnet-base-cos-v1`` produces scores in the 0.30-0.55 range
and would silently return empty result sets.

`get_model_recommendations(model_name: Optional[str]) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model_name` | `Optional[str]` |  | HuggingFace model identifier or provider model ID. ``None`` or unknown names return ``None``. |

Returns: `Optional[Dict[str, Any]]` — A dict with keys ``recommended_score_threshold`` (float) and ``recommended_search_limit`` (int) when ``model_name`` matches a catalog entry; ``None`` otherwise.

## Function `get_use_cases`

Return available use-case categories and their descriptions.

`get_use_cases() -> Dict[str, str]`

Returns: `Dict[str, str]`
