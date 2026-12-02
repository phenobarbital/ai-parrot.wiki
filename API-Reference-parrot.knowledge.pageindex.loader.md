# parrot.knowledge.pageindex.loader

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/pageindex/loader.py)

PageIndexLoader — :class:`AbstractLoader` wrapper around PageIndex.

This loader accepts a list of files (PDF / Markdown / plain text), drives the
existing :class:`~parrot.knowledge.pageindex.toolkit.PageIndexToolkit` to build a
single hierarchical **PageIndex tree** (a lean ToC tree plus per-node markdown
sidecars persisted under ``storage_dir``), and exposes the result through the
familiar loader contract.

Two complementary views of the same build are offered:

* ``load()`` returns **one** :class:`~parrot.stores.models.Document` **per tree
  node** so the output flows straight into the existing RAG / vector-store
  pipeline. Re-chunking is disabled by default because tree nodes are already
  bounded retrieval units.
* :meth:`build_tree` / the :pyattr:`tree` property return the **native** tree
  dict (validated against :class:`PageIndexTree`), and :pyattr:`toolkit`
  exposes the underlying toolkit for downstream hybrid search / retrieval.

Persistence is mandatory (decision recorded in the feature plan): a
``storage_dir`` must be supplied and every tree is written to disk via the
toolkit so it is immediately searchable afterwards.

## Alias `AbstractLoader`

Re-exported from [`parrot.loaders.abstract.AbstractLoader`](API-Reference-parrot.loaders.abstract).

## Alias `Document`

Re-exported from [`parrot.stores.models.Document`](API-Reference-parrot.stores.models).

## Alias `NodeContentStore`

Re-exported from [`parrot.knowledge.pageindex.content_store.NodeContentStore`](API-Reference-parrot.knowledge.pageindex.content_store).

## Alias `PageIndexLLMAdapter`

Re-exported from [`parrot.knowledge.pageindex.llm_adapter.PageIndexLLMAdapter`](API-Reference-parrot.knowledge.pageindex.llm_adapter).

## Class `PageIndexLoader`

Build a PageIndex tree from a list of files.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `Optional[Union[str, Path, List[Union[str, Path]]]]` | `None` | Path, directory, or list of paths/directories to ingest. Resolved the same way :class:`AbstractLoader` resolves sources, filtered by :pyattr:`extensions`. |
| `storage_dir` | `Optional[Union[str, Path]]` | `None` | **Required.** Directory where the tree JSON and per-node markdown sidecars are persisted (via :class:`PageIndexToolkit`). |
| `tree_name` | `str` | `'pageindex'` | Name of the single aggregate tree all files are imported into. Must match ``[A-Za-z0-9_-]{1,128}``. |
| `client` | `Any` | `None` | An ``AbstractClient`` used to drive the PageIndex LLM calls. Ignored when ``adapter`` is supplied. When both ``client`` and ``adapter`` are ``None`` a default client is created via :meth:`AbstractLoader.get_default_llm`. |
| `model` | `Optional[str]` | `None` | Heavy model id for the adapter (tree-walk, summaries, Step-2 markdown generation). |
| `lightweight_model` | `Optional[str]` | `None` | Optional cheaper model id for the toolkit's helper calls (TOC detection, Step-1 analysis, summaries). |
| `adapter` | `Optional[PageIndexLLMAdapter]` | `None` | A pre-built :class:`PageIndexLLMAdapter`. Takes precedence over ``client`` / ``model``. |
| `with_summaries` | `bool` | `True` | Generate per-node LLM summaries when importing PDFs. |
| `with_doc_description` | `bool` | `True` | Generate a one-sentence document description when importing PDFs. |
| `reset_tree` | `bool` | `True` | When ``True`` (default) an existing tree with the same name is deleted before ingestion so each ``load()`` is reproducible. Set ``False`` to append to an existing tree. |
| `**kwargs` | `Any` | `{}` | Forwarded to :class:`AbstractLoader`. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `extensions` | `List[str]` |  |
| `tree` | `Optional[dict]` | The most recently built tree dict, or ``None`` before ``load()``. |

### Method `PageIndexLoader.load`

Import every file into one tree and return per-node Documents.

Unlike the base loader this runs ingestion **sequentially** (the
toolkit performs read-modify-write on a shared tree JSON, so concurrent
splices would race) and leaves ``split_documents`` ``False`` by default.

`load(source: Optional[Any] = None, split_documents: bool = False, **kwargs: Any) -> List[Document]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `Optional[Any]` | `None` | Override for the source provided at construction time. |
| `split_documents` | `bool` | `False` | Re-chunk node Documents. Off by default — tree nodes are already bounded retrieval units. |
| `**kwargs` | `Any` | `{}` | Accepted for signature compatibility; ignored. |

Returns: `List[Document]` — class:`Document` per node in the resulting tree.

### Method `PageIndexLoader.build_tree`

Build the tree and return the native tree dict.

`build_tree(source: Optional[Any] = None) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `Optional[Any]` | `None` | Optional override for the construction-time source. |

Returns: `dict` — The raw tree dict (``{"doc_name", "structure": [...]}``). It is also validated into a :class:`PageIndexTree` to surface schema errors early; the dict (not the model) is returned for direct toolkit use.

## Alias `PageIndexToolkit`

Re-exported from [`parrot.knowledge.pageindex.toolkit.PageIndexToolkit`](API-Reference-parrot.knowledge.pageindex.toolkit).

## Alias `PageIndexTree`

Re-exported from [`parrot.knowledge.pageindex.schemas.PageIndexTree`](API-Reference-parrot.knowledge.pageindex.schemas).

## Alias `find_node_by_id`

Re-exported from [`parrot.knowledge.pageindex.utils.find_node_by_id`](API-Reference-parrot.knowledge.pageindex.utils).
