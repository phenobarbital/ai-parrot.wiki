# parrot.models.stores

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/models/stores.py)

Store-identifier and store data models.

Lightweight, dependency-free models for the vector/graph stores supported
by AI-Parrot. Lives in ``parrot.models`` (core) so that the store-routing
registry, bots and tools can reference store identifiers and the shared
data contracts (``StoreConfig``, ``SearchResult``) **without** importing
from ``parrot.stores`` — whose package ``__init__`` eagerly pulls in
``AbstractStore`` → ``parrot.embeddings`` → ``parrot.conf`` …  Importing
those models from here keeps the dependency graph acyclic and avoids the
heavy store backends (which now ship from ``ai-parrot-embeddings``).

``parrot.stores.models`` re-exports ``StoreConfig`` and ``SearchResult``
from this module for backward compatibility.

## Class `MultiSearch`

Narrow protocol core code types against (FEAT-379).

Defined in core so that ``StoreRouter`` (FAN_OUT) and ``AbstractBot``
can depend on this protocol without importing ``parrot_tools``. Any
object exposing an async ``search`` method with this signature
satisfies the protocol — in particular, ``MultiStoreSearchToolkit``
from ``ai-parrot-tools``.

### Method `MultiSearch.search`

`search(query: str, k: Optional[int] = None, **kwargs) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `k` | `Optional[int]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `Any`

## Class `MultiSearchResponse`

``store_search`` / ``fts_search`` payload (FEAT-379).

Carries BOTH the grouped-by-origin sections (native ranking, kept
intact even with cross-origin duplicates) AND a merged,
BM25-reranked, deduped top-k block.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `sections` | `List[OriginSection]` |  |  |
| `merged_top_k` | `List[OriginHit]` |  | BM25-reranked + deduped across origins. |
| `notes` | `List[str]` |  | e.g. 'score scales are origin-native'. |

## Class `OriginHit`

One normalized result from any multi-search origin (FEAT-379).

``score`` is origin-native and is **not** comparable across origins
(a vector-store distance, a wiki FTS rank, and a graph score live on
different scales). Only :attr:`native_rank` — the hit's 1-based
position within its own origin's ranking — is safe to compare within
that origin.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `Optional[str]` | `None` |  |
| `content` | `str` |  |  |
| `score` | `Optional[float]` | `None` | Origin-native score; NOT cross-origin comparable. See MultiSearchResponse.notes for the score-comparability caveat. |
| `metadata` | `Dict[str, Any]` |  |  |
| `origin` | `str` |  | Adapter name, e.g. 'pgvector', 'wiki'. |
| `origin_kind` | `SearchOriginKind` |  |  |
| `native_rank` | `int` |  | 1-based position in the origin's own ranking. |

## Class `OriginSection`

Grouped per-origin block of a multi-search response (FEAT-379).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `origin` | `str` |  |  |
| `origin_kind` | `SearchOriginKind` |  |  |
| `description` | `str` |  | LLM-readable explanation of this origin. |
| `status` | `str` |  | One of 'ok' \| 'error' \| 'timeout' \| 'skipped'. |
| `note` | `Optional[str]` | `None` | Error/timeout/skip explanation, if any. |
| `hits` | `List[OriginHit]` |  | Native order preserved; may be empty. |

## Class `SearchOriginKind`

Kinds of multi-search origins (FEAT-379).

Distinct from :class:`StoreType`, which stays DB-store-only.
``SearchOriginKind`` classifies the retrieval *plane* a
``SearchOrigin`` adapter wraps (vector-store, PageIndex, GraphIndex,
the ParrotWiki/LLM-Wiki store, or the Bookstore personal library).

## Class `SearchResult`

Data model for a single document returned from a vector search.

``score`` carries the raw value produced by the configured vector-store
metric (e.g. L2 / cosine distance / negative inner product). For
distance-based metrics (the common case) **lower means closer**. The
same value is also serialised as ``distance`` via a computed alias so
API consumers can use the unambiguous name without any input changes
on the producer side.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `content` | `str` |  |  |
| `metadata` | `Dict[str, Any]` |  |  |
| `score` | `float` |  | Raw value from the configured metric. For L2 / cosine / negative-inner-product, lower = closer. Also exposed as ``distance`` in serialised output. |
| `ensemble_score` | `float` | `None` |  |
| `search_source` | `str` | `None` |  |
| `similarity_rank` | `Optional[int]` | `None` |  |
| `mmr_rank` | `Optional[int]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `distance` | `float` | Alias for :attr:`score` — same value, unambiguous name. |

## Class `StoreConfig`

Vector Store configuration dataclass.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `vector_store` | `str` | `'postgres'` |  |
| `table` | `Optional[str]` | `None` |  |
| `schema` | `str` | `'public'` |  |
| `embedding_model` | `Union[str, dict]` | `(lambda: {'model_name': 'sentence-transformers/all-mpnet-base-v2', 'model_type': 'huggingface'})()` |  |
| `dimension` | `int` | `768` |  |
| `dsn` | `Optional[str]` | `None` |  |
| `distance_strategy` | `str` | `'COSINE'` |  |
| `metric_type` | `str` | `'COSINE'` |  |
| `index_type` | `str` | `'IVF_FLAT'` |  |
| `auto_create` | `bool` | `False` |  |
| `extra` | `Dict[str, Any]` | `dict()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `vector_store` | `str` | `'postgres'` |  |
| `table` | `Optional[str]` | `None` |  |
| `schema` | `str` | `'public'` |  |
| `embedding_model` | `Union[str, dict]` | `field(default_factory=lambda: {'model_name': 'sentence-transformers/all-mpnet-base-v2', 'model_type': 'huggingface'})` |  |
| `dimension` | `int` | `768` |  |
| `dsn` | `Optional[str]` | `None` |  |
| `distance_strategy` | `str` | `'COSINE'` |  |
| `metric_type` | `str` | `'COSINE'` |  |
| `index_type` | `str` | `'IVF_FLAT'` |  |
| `auto_create` | `bool` | `False` |  |
| `extra` | `Dict[str, Any]` | `field(default_factory=dict)` |  |

## Class `StoreType`

DB Store type — source of truth for store identifiers.
