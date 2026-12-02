# parrot.knowledge.bookstore.pageindex

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/bookstore/pageindex.py)

PageIndex tools over the Bookstore library (project + global) with Bookstore's write policy (FEAT-876).

:class:`LibraryPageIndexToolkit` serves the full ``pageindex_*`` tool surface (same names, parameters and
docstrings as :class:`~parrot.knowledge.pageindex.toolkit.PageIndexToolkit`) over every resolved library
scope. Each call is routed to the scope that owns the target tree and checked against the policy table of the
FEAT-876 spec (§2):

====================  ===========================================  ==========================
Target tree           Structural ops                               Node ops
====================  ===========================================  ==========================
catalogued book       denied                                       denied
notebook              ``rename_tree`` / ``delete_tree`` denied     allowed
uncatalogued (free)   allowed                                      allowed
====================  ===========================================  ==========================

A tree is classified by name **and** catalog: ``_library_notes``, or ``<X>_notes`` where ``X`` is a catalogued
book, is a notebook even before Bookstore lazily registers its row (design-research S2). The facade reads the
catalog but never writes ``library.db``.

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](API-Reference-parrot.tools.toolkit).

## Alias `BookCard`

Re-exported from [`parrot.knowledge.bookstore.models.BookCard`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `Bookstore`

Re-exported from [`parrot.knowledge.bookstore.library.Bookstore`](API-Reference-parrot.knowledge.bookstore.library).

## Alias `JSONTreeStore`

Re-exported from [`parrot.knowledge.pageindex.store.JSONTreeStore`](API-Reference-parrot.knowledge.pageindex.store).

## Alias `LIBRARY_NOTEBOOK`

Re-exported from [`parrot.knowledge.bookstore.library.LIBRARY_NOTEBOOK`](API-Reference-parrot.knowledge.bookstore.library).

## Class `LibraryPageIndexToolkit`

pageindex_* tools over the project + global libraries, with Bookstore's write policy.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `project_root` | `Optional[str \| Path]` | `None` | Directory the project library is resolved from (``resolve_locations(cwd=...)``); ``None`` uses the process CWD. ``PARROT_LIBRARY_DIR`` / ``PARROT_HOME`` apply as usual. |
| `llm_client` | `Optional[Any]` | `None` | Optional :class:`~parrot.clients.base.AbstractClient` (what ``parrot mcp-local`` passes when the section has ``llm:``); wrapped into a PageIndex LLM adapter. ``None`` = no LLM: search and retrieve run BM25-only. |
| `lightweight_model` | `Optional[str]` | `None` | Optional cheap model id (same provider as ``llm_client``). |
| `max_result_chars` | `Optional[int]` | `None` | Upper bound on the text :meth:`retrieve` returns; ``None`` = unbounded. |
| `**kwargs` | `Any` | `{}` | Forwarded to :class:`AbstractToolkit`. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `llm_dependent_tools` | `frozenset[str]` |  |

### Method `LibraryPageIndexToolkit.list_trees`

List all PageIndex tree names available in the library (project and global).

`list_trees() -> list[str]`

Returns: `list[str]`

### Method `LibraryPageIndexToolkit.list_library_trees`

List library trees with their scope and kind (book, notes or free).

`list_library_trees() -> list[dict[str, Any]]`

Returns: `list[dict[str, Any]]`

### Method `LibraryPageIndexToolkit.create_tree`

Create an empty tree in the project (default) or global library.

`create_tree(tree_name: str, doc_name: Optional[str] = None, scope: str = 'project') -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  | Unique name for the tree (filesystem-safe). |
| `doc_name` | `Optional[str]` | `None` | Optional display name for the tree's root document. |
| `scope` | `str` | `'project'` | Library scope to create the tree in: ``"project"`` (default) or ``"global"``. |

Returns: `dict[str, Any]`

### Method `LibraryPageIndexToolkit.rename_tree`

Rename a tree inside one library scope.

`rename_tree(src: str, dst: str, *, overwrite: bool = False) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `src` | `str` |  |  |
| `dst` | `str` |  |  |
| `overwrite` | `bool` | `False` |  |

Returns: `dict[str, Any]`

### Method `LibraryPageIndexToolkit.search`

Hybrid search over a tree.

Returns ordered candidates, each ``{node_id, title, summary, score, source}``.
``source`` is one of ``"bm25"``, ``"llm"``, ``"fused"``, ``"reranked"``.

`search(tree_name: str, query: str, top_k: int = 10, use_bm25: bool = True, use_llm_walk: Optional[bool] = None, rerank: bool = False, categories: Optional[list[str]] = None, metadata_filter: Optional[dict[str, Any]] = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `query` | `str` |  |  |
| `top_k` | `int` | `10` |  |
| `use_bm25` | `bool` | `True` |  |
| `use_llm_walk` | `Optional[bool]` | `None` | Run the LLM tree walk; defaults to whether this server has an LLM configured. |
| `rerank` | `bool` | `False` |  |
| `categories` | `Optional[list[str]]` | `None` | When set, candidates whose node does NOT carry **all** of the listed categories are filtered out (AND-semantics). |
| `metadata_filter` | `Optional[dict[str, Any]]` | `None` | When set, candidates whose node metadata does not have ``metadata[k] == v`` for every ``(k, v)`` in the dict are filtered out (equality-only). |

Returns: `list[dict[str, Any]]`

### Method `LibraryPageIndexToolkit.retrieve`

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

### Method `LibraryPageIndexToolkit.search_documents_scoped`

Run an LLM tree-walk against a SUBSET of trees in one call.

Trees are grouped by library scope and each group is searched by
that scope's PageIndex toolkit; results keep the input order.
Missing tree names are skipped. Returns ``{"status": "empty", ...}``
when the input is empty or every name is missing.

`search_documents_scoped(tree_names: list[str], query: str, include_tree_context: bool = False, max_trees: int = 10) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_names` | `list[str]` |  | Tree names to search. Order is preserved. |
| `query` | `str` |  | Free-form natural-language query. |
| `include_tree_context` | `bool` | `False` | When ``True``, each result entry carries the per-tree ``tree_context`` blob. |
| `max_trees` | `int` | `10` | Hard cap on the number of trees searched (default and max: 10). |

Returns: `dict[str, Any]` — ``{"status": "ok"|"empty", "scoped_results": [...]}`` with one ``{tree_name, doc_name, node_list, thinking, context[, tree_context]}`` entry per searched tree.

## Alias `NOTEBOOK_SUFFIX`

Re-exported from [`parrot.knowledge.bookstore.library.NOTEBOOK_SUFFIX`](API-Reference-parrot.knowledge.bookstore.library).

## Alias `PageIndexToolkit`

Re-exported from [`parrot.knowledge.pageindex.toolkit.PageIndexToolkit`](API-Reference-parrot.knowledge.pageindex.toolkit).

## Alias `PageIndexWriteDenied`

Re-exported from [`parrot.knowledge.pageindex.toolkit.PageIndexWriteDenied`](API-Reference-parrot.knowledge.pageindex.toolkit).

## Attribute `logger`

## Alias `resolve_locations`

Re-exported from [`parrot.knowledge.bookstore.config.resolve_locations`](API-Reference-parrot.knowledge.bookstore.config).
