# parrot_tools.multistoresearch.origins.pageindex

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-tools/src/parrot_tools/multistoresearch/origins/pageindex.py)

``PageIndexOrigin`` — PageIndex (vectorless, tree-based) adapter (FEAT-379).

PageIndex offers three retrieval backends with very different cost/latency
profiles:

* ``hybrid`` (**default**) — :class:`~parrot.knowledge.pageindex.
  hybrid_search.HybridPageIndexSearch`. Combines BM25 + optional LLM-walk
  + optional dense-cosine signals via Reciprocal Rank Fusion. Balanced
  cost/quality tradeoff.
* ``llm`` — :class:`~parrot.knowledge.pageindex.retriever.
  PageIndexRetriever`. Asks an LLM to reason over the tree structure
  directly. **Spends LLM tokens on every call** — use sparingly.
* ``vector`` — :class:`~parrot.knowledge.pageindex.vector_walk.
  FlatMatrixSearch`. Brute-force cosine similarity over a pre-built node
  embedding matrix. Its ``search`` method is **synchronous**; this adapter
  offloads it to an executor so it never blocks the event loop (the one
  sanctioned exception to the no-``asyncio.to_thread`` decision, which
  governs ``batch_search`` semantics, not sync-backend wrapping — see
  spec §7 Known Risks).

## Class `PageIndexOrigin`

Adapter wrapping one of PageIndex's three retrieval backends.

Exactly one of ``hybrid``, ``llm``, ``vector`` must be provided,
matching the selected ``mode`` (validated at construction time).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `hybrid` | `Optional['HybridPageIndexSearch']` | `None` | A :class:`HybridPageIndexSearch` instance. Required when ``mode="hybrid"``. |
| `llm` | `Optional['PageIndexRetriever']` | `None` | A :class:`PageIndexRetriever` instance. Required when ``mode="llm"`` — **this mode spends LLM tokens per call**. |
| `vector` | `Optional['FlatMatrixSearch']` | `None` | A :class:`FlatMatrixSearch` instance. Required when ``mode="vector"``, together with ``embed_fn``. |
| `embed_fn` | `Optional[Callable[[str], Awaitable[Any]]]` | `None` | Async callable ``(query: str) -> embedding vector``, used to embed the query text before the ``vector`` mode's cosine-similarity search. Required when ``mode="vector"``. |
| `mode` | `str` | `'hybrid'` | One of ``"vector"``, ``"hybrid"``, ``"llm"``. Defaults to ``"hybrid"`` (resolved decision — balanced cost/quality). |
| `name` | `str` | `'pageindex'` | Adapter name. Defaults to ``"pageindex"``. |
| `description` | `Optional[str]` | `None` | LLM-readable explanation of this origin. Defaults to a mode-aware description of tree-based retrieval. |
| `timeout` | `Optional[float]` | `None` | Optional per-adapter timeout override in seconds. |

### Method `PageIndexOrigin.search`

Dispatch to the configured backend and normalize to ``OriginHit``.

`search(query: str, k: int) -> List[OriginHit]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | The search query text. |
| `k` | `int` |  | Maximum number of hits to return. |

Returns: `List[OriginHit]` — Normalized hits, 1-based ``native_rank`` in the backend's own result order.

## Alias `SearchOrigin`

Re-exported from [`parrot_tools.multistoresearch.origins.base.SearchOrigin`](API-Reference-parrot_tools.multistoresearch.origins.base).
