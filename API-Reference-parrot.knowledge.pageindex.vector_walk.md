# parrot.knowledge.pageindex.vector_walk

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/pageindex/vector_walk.py)

Embedding-guided beam walk over a PageIndex tree (Phase B of FEAT-237).

The beam walk descends the tree using local ``(N_children, d) @ (d,)``
cosine-similarity matmuls at each level, keeping the top ``beam_width``
branches.  This is a *proposer* — it produces candidate node_ids that can
be fused with BM25 / LLM-walk rankings via RRF.

Phase B is flag-gated via ``use_embedding_walk`` on
:class:`~parrot.knowledge.pageindex.hybrid_search.HybridPageIndexSearch`.
When the flag is ``False``, the system behaves identically to Phase A.

Design invariant (platform guarantee): the beam walk is deterministic
(pure numpy matmul); the LLM walk / reranker is the final arbiter.

Usage example::

    query_vec = embed_fn(["What is HIPAA?"])[0]
    candidates = await embedding_tree_walk(tree, query_vec, store, beam_width=3)
    # candidates is a list of node_id strings ordered by beam descent

## Class `FlatMatrixSearch`

Brute-force cosine similarity search over a node embedding submatrix.

Rows are L2-normalised at construction time so inner products equal
cosine similarities.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `matrix` | `np.ndarray` |  | ``(N, d)`` float32 numpy array of node embeddings. |
| `node_ids` | `list[str]` |  | List of node identifiers aligned with ``matrix`` rows. |

### Method `FlatMatrixSearch.search`

Return the top ``top_k`` nodes by cosine similarity.

`search(query_vec: np.ndarray, top_k: int) -> list[tuple[str, float]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query_vec` | `np.ndarray` |  | 1-D float32 query embedding (will be L2-normalised internally). |
| `top_k` | `int` |  | Maximum number of results. |

Returns: `list[tuple[str, float]]` — List of ``(node_id, score)`` tuples sorted by descending score.

## Alias `NodeEmbeddingStore`

Re-exported from [`parrot.knowledge.pageindex.embedding_store.NodeEmbeddingStore`](API-Reference-parrot.knowledge.pageindex.embedding_store).

## Function `embedding_tree_walk`

Beam search over per-node embeddings to propose candidate node_ids.

At each level, cosine-scores the children of surviving branches, keeps
the top ``beam_width`` candidates, and descends into their subtrees.
Both branch and leaf node_ids are collected as candidates.

The walk is ``async`` so it can be awaited inside async search methods;
current implementation is purely synchronous numpy.

`embedding_tree_walk(tree: dict, query_vec: np.ndarray, store: 'NodeEmbeddingStore', beam_width: int = 3, max_depth: int = 10, embed_fn=None, *, tree_name: Optional[str] = None, generation_id: int = 0) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `dict` |  | PageIndex tree dict (``{"doc_name": str, "structure": [...]}}``). |
| `query_vec` | `np.ndarray` |  | 1-D float32 query embedding produced by the caller. |
| `store` | `'NodeEmbeddingStore'` |  | :class:`NodeEmbeddingStore` instance. |
| `beam_width` | `int` | `3` | Number of top candidates to keep at each level. |
| `max_depth` | `int` | `10` | Maximum descent depth (prevents infinite loops on cycles). |
| `embed_fn` |  | `None` | Callable ``(list[str]) -> np.ndarray`` used to embed node texts when their vectors are not already in the store.  When ``None``, nodes missing from the store are skipped. |
| `tree_name` | `Optional[str]` | `None` |  |
| `generation_id` | `int` | `0` |  |

Returns: `list[str]` — List of ``node_id`` strings in beam-descent order (higher-ranked nodes appear first).  May be empty if no embeddings are available.

## Attribute `logger`
