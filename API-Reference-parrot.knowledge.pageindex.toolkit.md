# parrot.knowledge.pageindex.toolkit

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/pageindex/toolkit.py)

Agent-facing toolkit for PageIndex.

This toolkit lets an Agent manage one or more named PageIndex trees:
search them (hybrid BM25 + LLM-walk), retrieve aggregated text,
insert new pages from raw content (Two-Step Chain-of-Thought ingest),
and import whole folders preserving directory structure.

Per-tree storage is split into two artefacts:

    <storage_dir>/<tree_name>.json   — lean ToC tree (titles, summaries,
                                       categories, metadata)
    <storage_dir>/<tree_name>/       — sidecar markdown, one .md per node,
                                       served by NodeContentStore

This matches the upstream PageIndex contract: vectorless retrieval over
a hierarchical index, with bodies fetched on demand by node_id.

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](API-Reference-parrot.tools.toolkit).

## Alias `HybridPageIndexSearch`

Re-exported from [`parrot.knowledge.pageindex.hybrid_search.HybridPageIndexSearch`](API-Reference-parrot.knowledge.pageindex.hybrid_search).

## Alias `IngestedMarkdown`

Re-exported from [`parrot.knowledge.pageindex.ingest.IngestedMarkdown`](API-Reference-parrot.knowledge.pageindex.ingest).

## Alias `JSONTreeStore`

Re-exported from [`parrot.knowledge.pageindex.store.JSONTreeStore`](API-Reference-parrot.knowledge.pageindex.store).

## Alias `NodeContentStore`

Re-exported from [`parrot.knowledge.pageindex.content_store.NodeContentStore`](API-Reference-parrot.knowledge.pageindex.content_store).

## Alias `NodeEmbeddingStore`

Re-exported from [`parrot.knowledge.pageindex.embedding_store.NodeEmbeddingStore`](API-Reference-parrot.knowledge.pageindex.embedding_store).

## Alias `PageIndexLLMAdapter`

Re-exported from [`parrot.knowledge.pageindex.llm_adapter.PageIndexLLMAdapter`](API-Reference-parrot.knowledge.pageindex.llm_adapter).

## Alias `PageIndexRetriever`

Re-exported from [`parrot.knowledge.pageindex.retriever.PageIndexRetriever`](API-Reference-parrot.knowledge.pageindex.retriever).

## Class `PageIndexToolkit`

Toolkit exposing search / retrieve / insert tools over PageIndex trees.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `adapter` | `PageIndexLLMAdapter` |  | Heavy LLM adapter. Used for Step-2 markdown generation, tree-walk search, and node summarisation via :func:`md_to_tree`. |
| `storage_dir` | `str \| Path` |  | Filesystem directory where each tree is persisted as ``<tree_name>.json``. |
| `reranker` | `Optional[Any]` | `None` | Optional :class:`AbstractReranker` instance applied to the fused candidate set when ``rerank=True`` is requested. |
| `lightweight_model` | `Optional[str]` | `None` | Model id used for the cheaper helper calls — Step-1 Chain-of-Thought analysis during text ingest, and during ``import_pdf``: TOC-page detection, per-node summaries, doc description, title verification, and TOC accuracy checks. A second :class:`PageIndexLLMAdapter` is built with this model, sharing the same underlying client; ``adapter`` is never mutated. |
| `model` | `Optional[str]` | `None` | Optional override for the model passed to :class:`PageIndexRetriever`. Defaults to ``adapter.model``. |
| `default_bm25_k` | `int` | `20` | Number of BM25 candidates fetched per query. |
| `folder_concurrency` | `int` | `4` | Maximum concurrent file ingests during ``import_folder``. |
| `content_cache_size` | `int` | `256` |  |
| `embedding_model` | `Optional[str]` | `None` | Sentence-Transformers model identifier for dense node embeddings (FEAT-237).  Defaults to the ``EMBEDDING_DEFAULT_MODEL`` config value when embedding is enabled. |
| `embedding_dimension` | `int` | `256` | Dimensionality of the embedding vectors. Must match the selected model's output (or MRL truncation dim). |
| `embedding_backend` | `Optional[str]` | `None` | Optional runtime backend for ``SentenceTransformerModel`` — ``"onnx"``, ``"openvino"``, or ``None`` (default torch). |
| `use_vec_rank` | `bool` | `False` | Enable Phase A dense cosine-similarity ranking signal. |
| `use_embedding_walk` | `bool` | `False` | Enable Phase B embedding-guided beam walk. |
| `**kwargs` | `Any` | `{}` |  |

### Method `PageIndexToolkit.set_okf_toolkit`

Register an :class:`~parrot.knowledge.pageindex.okf.tools.OKFToolkit`
for ``tree_name`` so OKF read tools appear in :meth:`get_tools`.

`set_okf_toolkit(tree_name: str, okf_toolkit: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  | The PageIndex tree this toolkit is scoped to. |
| `okf_toolkit` | `Any` |  | An ``OKFToolkit`` instance bound to the enriched tree. |

### Method `PageIndexToolkit.get_tools`

Return all tools, including OKF read tools for enriched trees.

Extends the base ``AbstractToolkit.get_tools()`` with any
``OKFToolkit`` tools registered via :meth:`set_okf_toolkit`.

`get_tools(permission_context: Any = None, resolver: Any = None) -> list`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `permission_context` | `Any` | `None` | Passed through to super (unused, compat). |
| `resolver` | `Any` | `None` | Passed through to super (unused, compat). |

Returns: `list` — Combined list of toolkit tools + OKF read tools.

### Method `PageIndexToolkit.list_trees`

List all PageIndex tree names available in the storage directory.

`list_trees() -> list[str]`

Returns: `list[str]`

### Method `PageIndexToolkit.create_tree`

Create a new empty PageIndex tree.

`create_tree(tree_name: str, doc_name: Optional[str] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  | Unique name for the tree (filesystem-safe). |
| `doc_name` | `Optional[str]` | `None` | Optional display name for the tree's root document. |

Returns: `dict[str, Any]`

### Method `PageIndexToolkit.delete_tree`

Delete a tree JSON and every sidecar markdown file for it.

`delete_tree(tree_name: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `PageIndexToolkit.rename_tree`

Rename a tree and its sidecars, optionally replacing the destination.

`rename_tree(src: str, dst: str, *, overwrite: bool = False) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `src` | `str` |  | Existing filesystem-safe tree name. |
| `dst` | `str` |  | New filesystem-safe tree name, distinct from ``src``. |
| `overwrite` | `bool` | `False` | Replace an existing destination when true. |

Returns: `dict[str, Any]` — Source, destination and whether a destination was replaced.

Raises:

- `KeyError` — Source tree does not exist.
- `ValueError` — Invalid names, identical names, an open batch, or a
destination collision without overwrite.

### Method `PageIndexToolkit.get_tree`

Return the full tree dict for ``tree_name``.

`get_tree(tree_name: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `PageIndexToolkit.search`

Hybrid search over a tree.

Returns ordered candidates, each ``{node_id, title, summary, score, source}``.
``source`` is one of ``"bm25"``, ``"llm"``, ``"fused"``, ``"reranked"``.

`search(tree_name: str, query: str, top_k: int = 10, use_bm25: bool = True, use_llm_walk: bool = True, rerank: bool = False, categories: Optional[list[str]] = None, metadata_filter: Optional[dict[str, Any]] = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `query` | `str` |  |  |
| `top_k` | `int` | `10` |  |
| `use_bm25` | `bool` | `True` |  |
| `use_llm_walk` | `bool` | `True` |  |
| `rerank` | `bool` | `False` |  |
| `categories` | `Optional[list[str]]` | `None` | When set, candidates whose node does NOT carry **all** of the listed categories are filtered out (AND-semantics). |
| `metadata_filter` | `Optional[dict[str, Any]]` | `None` | When set, candidates whose node metadata does not have ``metadata[k] == v`` for every ``(k, v)`` in the dict are filtered out (equality-only). |

Returns: `list[dict[str, Any]]`

### Method `PageIndexToolkit.retrieve`

Hybrid search + per-node markdown aggregation.

Loads each result's markdown from :class:`NodeContentStore`. Falls
back to summary text only when the content sidecar is missing
(e.g. a tree imported before this feature).

`retrieve(tree_name: str, query: str, top_k: int = 5) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `query` | `str` |  |  |
| `top_k` | `int` | `5` |  |

Returns: `str`

### Method `PageIndexToolkit.search_documents_scoped`

Run an LLM tree-walk against a SUBSET of trees in one call.

Iterates over ``tree_names``, runs :class:`PageIndexRetriever`
per tree (LLM-walk only — no BM25), and assembles a per-tree
``context`` string from sidecar markdown loaded via
:class:`NodeContentStore`. Falls back to summaries when a node
has no sidecar (e.g. legacy tree).

Designed for the ontology routing pattern: a graph query
produces a list of ``Document.pageindex_tree_id`` values, this
method searches just those trees, the agent grounds its answer
in the merged result.

Missing tree names are skipped with a WARNING log. Returns
``{"status": "empty", ...}`` when the input is empty or every
name is missing.

`search_documents_scoped(tree_names: list[str], query: str, include_tree_context: bool = False, max_trees: int = _MAX_TREES_HARD_CAP) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_names` | `list[str]` |  | Tree names to search. Order is preserved. |
| `query` | `str` |  | Free-form natural-language query. |
| `include_tree_context` | `bool` | `False` | When ``True``, each result entry carries the per-tree ``tree_context`` blob from :meth:`PageIndexRetriever.get_tree_context`. |
| `max_trees` | `int` | `_MAX_TREES_HARD_CAP` | Hard cap on the number of trees searched (default and max: 10). Names past the cap are dropped with a DEBUG log. |

Returns: `dict[str, Any]` — ``{"status": "ok"|"empty", "scoped_results": [...]}``. Each entry has::

{
    "tree_name": str,
    "doc_name":  str | None,
    "node_list": list[str],
    "thinking":  str,
    "context":   str,
    # only when include_tree_context=True:
    "tree_context": str,
}

### Method `PageIndexToolkit.tag_node`

Add or merge ``categories`` / ``metadata`` tags on a node.

Categories are merged as a set (sorted on persist); metadata as
a shallow dict (later writes win on overlapping keys). The tree
is persisted and the BM25 index is marked dirty so the next
search picks up the change.

`tag_node(tree_name: str, node_id: str, categories: Optional[list[str]] = None, metadata: Optional[dict[str, Any]] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  | Tree containing the node. |
| `node_id` | `str` |  | Node id to tag. |
| `categories` | `Optional[list[str]]` | `None` | Categories to add to the node. Free-form strings. |
| `metadata` | `Optional[dict[str, Any]]` | `None` | Arbitrary key/value pairs to merge into the node's metadata. Equality-match only for v1 — range queries and wildcards are out of scope. |

Returns: `dict[str, Any]` — ``{tree_name, node_id, categories, metadata}`` with the post-merge values.

### Method `PageIndexToolkit.insert_markdown`

Parse ``markdown`` into a PageIndex subtree and splice it in.

Lean-tree semantics: the ToC keeps titles, summaries, and metadata;
the per-node markdown body is moved to :class:`NodeContentStore`
keyed by ``node_id``. This matches the PageIndex contract — the
persisted JSON does NOT carry inline ``text`` fields.

``parent_node_id=None`` appends at the tree root.

After splicing, the T3 OKF type-classification step is run for any
node that is missing a ``type`` field.  The step falls back to
``ConceptType.SECTION`` when no LLM adapter is available, so it
never blocks ingest.

`insert_markdown(tree_name: str, markdown: str, parent_node_id: Optional[str] = None, doc_name: Optional[str] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `markdown` | `str` |  |  |
| `parent_node_id` | `Optional[str]` | `None` |  |
| `doc_name` | `Optional[str]` | `None` |  |

Returns: `dict[str, Any]`

### Method `PageIndexToolkit.insert_ebook`

Persist source ebook sections with their exact TOC relationships.

Unlike Markdown ingestion this does not infer parents from headings,
thin small nodes, or rewrite source content through an LLM.

`insert_ebook(tree_name: str, sections: list[dict[str, Any]], parent_node_id: Optional[str] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `sections` | `list[dict[str, Any]]` |  |  |
| `parent_node_id` | `Optional[str]` | `None` |  |

Returns: `dict[str, Any]`

### Method `PageIndexToolkit.insert_content`

Two-Step CoT ingest of raw content into the tree.

Step 1 analyses the content with the lightweight model; Step 2
generates clean markdown which is then parsed via
:func:`md_to_tree` and spliced under ``parent_node_id``.

`insert_content(tree_name: str, content: str, parent_node_id: Optional[str] = None, hint: Optional[str] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `content` | `str` |  |  |
| `parent_node_id` | `Optional[str]` | `None` |  |
| `hint` | `Optional[str]` | `None` |  |

Returns: `dict[str, Any]`

### Method `PageIndexToolkit.import_file`

Read a text file and ingest it via :meth:`insert_content`.

`import_file(tree_name: str, file_path: str, parent_node_id: Optional[str] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `file_path` | `str` |  |  |
| `parent_node_id` | `Optional[str]` | `None` |  |

Returns: `dict[str, Any]`

### Method `PageIndexToolkit.import_pdf`

Build a PageIndex subtree from a PDF and splice it into ``tree_name``.

`import_pdf(tree_name: str, pdf_path: str, parent_node_id: Optional[str] = None, with_summaries: bool = True, with_doc_description: bool = False) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  | Existing tree to insert into. |
| `pdf_path` | `str` |  | Path to the source PDF on disk. |
| `parent_node_id` | `Optional[str]` | `None` | Insert under this node id, or at root if ``None``. |
| `with_summaries` | `bool` | `True` | When ``True``, generate per-node LLM summaries. |
| `with_doc_description` | `bool` | `False` | When ``True``, also generate a one-sentence top-level document description. |

Returns: `dict[str, Any]` — ``{tree_name, new_node_ids, doc_name, doc_description?, pages}``

### Method `PageIndexToolkit.import_folder`

Recursively import all matching files from ``folder_path``.

Directories become synthetic inner nodes that mirror the source
layout; files are ingested concurrently (capped by
``folder_concurrency``). Binary files that are not UTF-8 decodable
are skipped with a WARNING log line.

`import_folder(tree_name: str, folder_path: str, recursive: bool = True, glob_pattern: str = '*', parent_node_id: Optional[str] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `folder_path` | `str` |  |  |
| `recursive` | `bool` | `True` |  |
| `glob_pattern` | `str` | `'*'` |  |
| `parent_node_id` | `Optional[str]` | `None` |  |

Returns: `dict[str, Any]`

### Method `PageIndexToolkit.delete_node`

Delete a node and all its descendants from the tree.

Also removes any sidecar markdown for the deleted subtree and
evicts the matching LRU cache entries so a later ``retrieve``
cannot see stale content.

OKF integration: if the node carries a ``concept_id``, the
flattened-concept_id sidecar (``<concept_id>.md``) is also removed
so no stale OKF sidecars accumulate after deletion.

`delete_node(tree_name: str, node_id: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `node_id` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `PageIndexToolkit.add_node`

Atomically create a single node and register its content.

The PageIndex authoring primitive: an agent says "register this
finding under section X" and gets back the new ``node_id`` —
one call, one node, body persisted via :class:`NodeContentStore`,
tags merged in the same write.

`add_node(tree_name: str, title: str, body: str = '', parent_node_id: Optional[str] = None, summary: Optional[str] = None, categories: Optional[list[str]] = None, metadata: Optional[dict[str, Any]] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  | Tree to insert into. |
| `title` | `str` |  | Node title — the human-facing label that BM25 and the LLM walker see. |
| `body` | `str` | `''` | Markdown body. Persisted as the node's sidecar so ``retrieve`` returns it verbatim. Empty body is allowed (synthetic / placeholder nodes). |
| `parent_node_id` | `Optional[str]` | `None` | Insert under this node id; ``None`` appends at the tree root. |
| `summary` | `Optional[str]` | `None` | Optional short description the LLM walker uses when deciding which node to dive into. Defaults to an empty string. |
| `categories` | `Optional[list[str]]` | `None` | Free-form tags merged as a set. |
| `metadata` | `Optional[dict[str, Any]]` | `None` | Arbitrary key/value pairs (equality-only matching at search time). |

Returns: `dict[str, Any]` — ``{tree_name, node_id, parent_node_id}`` with the post-splice ``node_id`` of the new node.

### Method `PageIndexToolkit.update_node_content`

Overwrite a node's sidecar markdown without touching the tree.

Use this when an agent revises a finding — the ToC entry stays
put (same title, summary, position) but the body is rewritten.
Marks the BM25 index dirty so the next search reflects the
new content.

`update_node_content(tree_name: str, node_id: str, body: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `node_id` | `str` |  |  |
| `body` | `str` |  |  |

Returns: `dict[str, Any]`

Raises:

- `KeyError` — If ``node_id`` does not exist in the tree.

### Method `PageIndexToolkit.update_node`

Rename and/or re-summarize an existing node.

Persists the tree and marks the BM25 index dirty (title and
summary both feed the corpus). Body / categories / metadata
are untouched — use :meth:`update_node_content` or
:meth:`tag_node` for those.

`update_node(tree_name: str, node_id: str, title: Optional[str] = None, summary: Optional[str] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `node_id` | `str` |  |  |
| `title` | `Optional[str]` | `None` |  |
| `summary` | `Optional[str]` | `None` |  |

Returns: `dict[str, Any]`

Raises:

- `KeyError` — If ``node_id`` does not exist.
- `ValueError` — If neither ``title`` nor ``summary`` is set.

## Attribute `REPLACED_MARKER`

## Alias `TwoStepIngester`

Re-exported from [`parrot.knowledge.pageindex.ingest.TwoStepIngester`](API-Reference-parrot.knowledge.pageindex.ingest).

## Alias `build_page_index`

Re-exported from [`parrot.knowledge.pageindex.builder.build_page_index`](API-Reference-parrot.knowledge.pageindex.builder).

## Alias `find_node_by_id`

Re-exported from [`parrot.knowledge.pageindex.utils.find_node_by_id`](API-Reference-parrot.knowledge.pageindex.utils).

## Attribute `logger`

## Alias `make_folder_node`

Re-exported from [`parrot.knowledge.pageindex.tree_ops.make_folder_node`](API-Reference-parrot.knowledge.pageindex.tree_ops).

## Alias `md_to_tree`

Re-exported from [`parrot.knowledge.pageindex.md_builder.md_to_tree`](API-Reference-parrot.knowledge.pageindex.md_builder).

## Alias `splice_subtree`

Re-exported from [`parrot.knowledge.pageindex.tree_ops.splice_subtree`](API-Reference-parrot.knowledge.pageindex.tree_ops).
