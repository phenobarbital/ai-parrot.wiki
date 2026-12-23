# parrot.knowledge.pageindex.hybrid_search

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/pageindex/hybrid_search.py)

Hybrid search over a PageIndex tree.

Combines three signals:

* **BM25** lexical search over flattened node text (title + summary + text).
  Backed by the ``bm25s`` library (an optional extra).
* **LLM tree walk** via :class:`PageIndexRetriever` — the existing
  reasoning-based retriever that selects a list of relevant node ids.
* **Dense cosine-similarity** via ``_vec_rank`` over a pre-built node
  embedding matrix (Phase A of FEAT-237, enabled with ``use_vec=True``).
* **Reciprocal Rank Fusion** to combine up to three rankings.

An :class:`AbstractReranker` may optionally be supplied to rerank the
fused candidate set with a cross-encoder.

The BM25 index is rebuilt lazily — every mutation calls ``mark_dirty``,
and the next ``search`` rebuilds before scoring.  The embedding matrix
uses the same dirty / invalidate pattern via :class:`NodeEmbeddingStore`.

## Alias `FragmentHit`

Re-exported from [`parrot.knowledge.pageindex.partial.FragmentHit`](API-Reference-parrot.knowledge.pageindex.partial).

## Class `HybridPageIndexSearch`

BM25 + LLM-walk + dense-cosine hybrid retrieval wrapping a single tree.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `dict[str, Any]` |  | A PageIndex tree dict (``{doc_name, structure: [...]}``). |
| `adapter` | `Optional[PageIndexLLMAdapter]` | `None` | The LLM adapter used by the inner :class:`PageIndexRetriever`. Optional: only needed for the LLM walk; BM25 and vector signals work without it. |
| `reranker` | `Optional[Any]` | `None` | Optional reranker applied to the fused candidate set. |
| `model` | `Optional[str]` | `None` | Model passed through to :class:`PageIndexRetriever`. |
| `default_bm25_k` | `int` | `20` | Number of candidates fetched from BM25 per query. |
| `content_loader` | `Optional[Callable[[str], Optional[str]]]` | `None` | Optional per-node content loader for BM25 index. |
| `embedding_store` | `Optional['NodeEmbeddingStore']` | `None` | Optional :class:`NodeEmbeddingStore` for dense search (Phase A of FEAT-237).  When ``None``, ``use_vec=True`` in :meth:`search` silently returns empty dense rankings. |
| `embed_fn` | `Optional[Callable[[list[str]], 'np.ndarray']]` | `None` | Callable ``(list[str]) -> np.ndarray`` used to embed node texts and query strings for dense ranking.  Required when ``embedding_store`` is supplied. |
| `use_vec_rank` | `bool` | `False` | Default value of the ``use_vec`` flag in :meth:`search`. |
| `use_embedding_walk` | `bool` | `False` | Reserved for Phase B (beam walk).  Stored but unused in this implementation. |
| `tree_name` | `Optional[str]` | `None` |  |
| `generation_id` | `int` | `0` |  |
| `walk_adapter` | `Optional[PageIndexLLMAdapter]` | `None` | Optional dedicated LLM adapter for the tree walk.  When supplied it takes precedence over ``adapter`` for the LLM walk and its own ``model`` is never mutated by the retriever. |
| `walk_settings` | `Optional[LLMWalkSettings]` | `None` | Optional :class:`LLMWalkSettings` budgets for the walk; defaults to the spec's fixed budgets when ``None``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `tree_name` | `Optional[str]` | Tree name the indexes are keyed by, if explicitly supplied. |
| `generation_id` | `int` | Generation for which this engine was built. |

### Method `HybridPageIndexSearch.set_content_loader`

Swap the per-node content loader. Marks the BM25 index dirty.

`set_content_loader(loader: Optional[Callable[[str], Optional[str]]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `loader` | `Optional[Callable[[str], Optional[str]]]` |  |  |

### Method `HybridPageIndexSearch.mark_dirty`

Invalidate the BM25 index and embedding matrix.

Both will be rebuilt lazily on the next :meth:`search` call.
The per-tree embedding matrix is deleted via
:meth:`NodeEmbeddingStore.invalidate_tree`; global-tier vectors
(content-addressed) are preserved.

`mark_dirty() -> None`

### Method `HybridPageIndexSearch.replace_tree`

`replace_tree(tree: dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `dict[str, Any]` |  |  |

### Method `HybridPageIndexSearch.search_fragments`

Rank eligible source windows without rebuilding persisted indexes.

`search_fragments(query: str, manifests: Sequence[OffsetManifest], *, eligible_seqs: dict[str, set[int]], top_k: int, use_bm25: bool = True, use_vec: bool = True) -> tuple[list[FragmentHit], str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | User query used for lexical and optional semantic ranking. |
| `manifests` | `Sequence[OffsetManifest]` |  | Snapshot-pinned canonical manifests to search. |
| `eligible_seqs` | `dict[str, set[int]]` |  | Allowed source segment sequences keyed by manifest id. |
| `top_k` | `int` |  | Maximum number of fragment hits to return. |
| `use_bm25` | `bool` | `True` | Enable distinct-term lexical coverage with BM25 tie-breaking. |
| `use_vec` | `bool` | `True` | Enable exact fragment-matrix cosine ranking. |

Returns: `tuple[list[FragmentHit], str]` — Ranked fragment hits and the explicit semantic status.

Raises:

- `PartialSearchError` — If no enabled signal can localize evidence.

### Method `HybridPageIndexSearch.search`

Run hybrid search and return a list of candidate node summaries.

Each result is a dict with ``node_id``, ``title``, ``summary``,
``score`` and ``source`` (one of ``"bm25"``, ``"llm"``, ``"vec"``,
``"beam"``, ``"fused"``).

When ``use_vec=False`` and ``use_embedding_walk`` is not set, the
output is byte-identical to the pre-embedding baseline.

`search(query: str, top_k: int = 10, use_bm25: bool = True, use_llm_walk: bool = False, use_vec: Optional[bool] = None, use_embedding_walk: Optional[bool] = None, rerank: bool = False) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Query string. |
| `top_k` | `int` | `10` | Maximum number of results to return. |
| `use_bm25` | `bool` | `True` | Include BM25 lexical ranking signal. |
| `use_llm_walk` | `bool` | `False` | Include the opt-in LLM tree-walk ranking signal (off by default).  When enabled, the walk is seeded with the deduplicated BM25-then-vector candidate ids, capped by ``walk_settings.max_seed_nodes``. |
| `use_vec` | `Optional[bool]` | `None` | Include dense cosine-similarity ranking signal (Phase A). Requires ``embedding_store`` and ``embed_fn`` to be set. |
| `use_embedding_walk` | `Optional[bool]` | `None` | Override Phase B beam walk flag.  When ``None`` (default), falls back to the ``use_embedding_walk`` constructor flag. |
| `rerank` | `bool` | `False` | Apply cross-encoder reranking to the fused candidates. |

Returns: `list[dict[str, Any]]`

Raises:

- `ValueError` — When all signals are disabled.

## Alias `LLMWalkSettings`

Re-exported from [`parrot.knowledge.pageindex.llm_walk.LLMWalkSettings`](API-Reference-parrot.knowledge.pageindex.llm_walk).

## Alias `NodeEmbeddingStore`

Re-exported from [`parrot.knowledge.pageindex.embedding_store.NodeEmbeddingStore`](API-Reference-parrot.knowledge.pageindex.embedding_store).

## Alias `OffsetManifest`

Re-exported from [`parrot.knowledge.pageindex.partial.OffsetManifest`](API-Reference-parrot.knowledge.pageindex.partial).

## Alias `PageIndexLLMAdapter`

Re-exported from [`parrot.knowledge.pageindex.llm_adapter.PageIndexLLMAdapter`](API-Reference-parrot.knowledge.pageindex.llm_adapter).

## Alias `PageIndexRetriever`

Re-exported from [`parrot.knowledge.pageindex.retriever.PageIndexRetriever`](API-Reference-parrot.knowledge.pageindex.retriever).

## Alias `PartialSearchError`

Re-exported from [`parrot.knowledge.pageindex.partial.PartialSearchError`](API-Reference-parrot.knowledge.pageindex.partial).

## Alias `find_node_by_id`

Re-exported from [`parrot.knowledge.pageindex.utils.find_node_by_id`](API-Reference-parrot.knowledge.pageindex.utils).

## Alias `get_nodes`

Re-exported from [`parrot.knowledge.pageindex.utils.get_nodes`](API-Reference-parrot.knowledge.pageindex.utils).

## Function `key_item_text`

Space-joined ``key_items`` labels of ``node`` or ``""``.

`key_item_text(node: dict) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `dict` |  |  |

Returns: `str`

## Alias `lazy_import`

Re-exported from [`parrot._imports.lazy_import`](API-Reference-parrot._imports).

## Attribute `logger`

## Alias `structure_to_list`

Re-exported from [`parrot.knowledge.pageindex.utils.structure_to_list`](API-Reference-parrot.knowledge.pageindex.utils).
