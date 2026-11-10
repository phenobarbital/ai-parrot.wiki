# parrot.handlers.stores.helpers

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-server/src/parrot/handlers/stores/helpers.py)

Vector Store Helper — public metadata endpoints for vector store configuration.

## Alias `DistanceStrategy`

Re-exported from [`parrot.stores.models.DistanceStrategy`](API-Reference-parrot.stores.models).

## Class `VectorStoreHelper`

Public metadata endpoints for vector store configuration.

All methods are static and return plain dicts/lists.
These are called by VectorStoreHandler.get() to serve
unauthenticated metadata endpoints.

### Method `VectorStoreHelper.supported_stores`

Return supported vector store types.

`supported_stores() -> dict`

Returns: `dict` — Mapping of store key to class name, e.g. {'postgres': 'PgVectorStore'}.

### Method `VectorStoreHelper.supported_embeddings`

Return supported embedding model types.

`supported_embeddings() -> dict`

Returns: `dict` — Mapping of embedding key to class name.

### Method `VectorStoreHelper.supported_loaders`

Return supported file loaders as a clean extension→class_name mapping.

Transforms the internal LOADER_MAPPING (extension → (module, class))
into a simpler (extension → class_name) format.

`supported_loaders() -> dict`

Returns: `dict` — Mapping of file extension to loader class name.

### Method `VectorStoreHelper.supported_embedding_models`

Return the curated catalog of embedding models, optionally filtered.

All active filters compose with AND semantics.

`supported_embedding_models(provider: str = None, use_case: str = None, metric: str = None, max_dims: int = None, hnsw_compatible: bool = None, requires_prefix: bool = None) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` | `None` | Filter by provider (``"huggingface"``, ``"openai"``, ``"google"``). ``None`` disables this filter. |
| `use_case` | `str` | `None` | Filter by use-case tag (``"similarity"``, ``"retrieval"``, ``"clustering"``, ``"multilingual"``, ``"code"``, ``"qa"``, ``"long-context"``, ``"instruct"``, ``"asymmetric"``, ``"symmetric"``). ``None`` disables this filter. |
| `metric` | `str` | `None` | Filter by recommended similarity metric (``"cosine"``, ``"dot"``, ``"l2"``). ``None`` disables this filter. |
| `max_dims` | `int` | `None` | Keep only models whose ``dimension <= max_dims``. ``None`` disables this filter. |
| `hnsw_compatible` | `bool` | `None` | If ``True``/``False``, filter by pgvector HNSW compatibility (dimension <= 2000). ``None`` disables this filter. |
| `requires_prefix` | `bool` | `None` | If ``True``/``False``, filter by whether the model requires query/passage prefixes. ``None`` disables this filter. |

Returns: `List[Dict[str, Any]]` — Embedding model descriptors satisfying all active filters.

### Method `VectorStoreHelper.supported_use_cases`

Return embedding use-case categories and descriptions.

`supported_use_cases() -> Dict[str, str]`

Returns: `Dict[str, str]` — Mapping of use-case key to human-readable description.

### Method `VectorStoreHelper.supported_index_types`

Return supported distance strategy / index types.

`supported_index_types() -> list`

Returns: `list` — List of DistanceStrategy enum values as strings.

## Alias `get_embedding_models`

Re-exported from [`parrot.embeddings.get_embedding_models`](API-Reference-parrot.embeddings).

## Alias `get_use_cases`

Re-exported from [`parrot.embeddings.get_use_cases`](API-Reference-parrot.embeddings).

## Alias `supported_embeddings`

Re-exported from [`parrot.embeddings.supported_embeddings`](API-Reference-parrot.embeddings).

## Alias `supported_stores`

Re-exported from [`parrot.stores.supported_stores`](API-Reference-parrot.stores).
