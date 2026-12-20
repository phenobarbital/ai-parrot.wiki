# parrot.knowledge.graphindex.extractors.loader

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/graphindex/extractors/loader.py)

Loader-based extractor for GraphIndex.

Bridges ai-parrot's loader ecosystem and PageIndex hierarchical indexing
system to produce ``UniversalNode`` / ``UniversalEdge`` instances from
documents (PDF, Markdown, DOCX, audio/video transcripts, web pages, etc.).

Hierarchical content routes through :class:`PageIndexToolkit` (when one
is supplied) so the document body is persisted as per-node markdown
sidecars in a :class:`NodeContentStore` and ``UniversalNode.content_ref``
points at it via the ``pageindex://<tree_name>/<node_id>`` scheme. The
toolkit's tree name is also exposed as ``domain_tags['pageindex_tree_id']``
on the document root so the ontology's
``search_documents_scoped`` routing has something concrete to dispatch on.

When no toolkit is supplied, the extractor degrades gracefully: it
builds a transient in-memory tree via ``md_to_tree`` and emits
``content_ref=None``. This path stays so callers without a PageIndex
storage directory (legacy code, ad-hoc graph builds) keep working.

Flat content (transcripts, plain text) always produces a single
``Document`` node — there's no hierarchy to persist.

## Alias `EbookSection`

Re-exported from [`parrot.loaders.ebook.EbookSection`](API-Reference-parrot.loaders.ebook).

## Alias `EdgeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.EdgeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `GraphDocument`

Re-exported from [`parrot.knowledge.graphindex.models.GraphDocument`](API-Reference-parrot.knowledge.graphindex.models).

## Attribute `HIERARCHICAL_LOADERS`

Type: `set[str]`

## Class `LoaderExtractor`

Extract document structure from ai-parrot-loaders output.

Routes hierarchical content (PDF, Markdown, DOCX, ebook) through
:class:`PageIndexToolkit` (when supplied) so per-node markdown is
persisted and addressable via
``UniversalNode.content_ref``. Flat content (transcripts, plain text)
becomes a single ``Document`` node.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `llm_adapter` | `Optional[object]` | `None` | Optional ``PageIndexLLMAdapter`` for section summaries. If ``None``, falls back to the first ``summary_length`` characters. |
| `toolkit` | `Optional['PageIndexToolkit']` | `None` | Optional :class:`PageIndexToolkit`. When provided, hierarchical content is persisted as a PageIndex tree (lean ToC JSON + per-node markdown sidecars) and section UniversalNodes carry a ``content_ref`` that points at it. When omitted, the extractor falls back to a transient in-memory ``md_to_tree`` walk and emits ``content_ref=None``. |
| `summary_length` | `int` | `200` | Number of characters for the fallback summary. |

### Method `LoaderExtractor.extract`

Run loader, detect content type, and extract nodes/edges.

`extract(loader: object, source: str, *, source_uri: Optional[str] = None) -> tuple[list[UniversalNode], list[UniversalEdge]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `loader` | `object` |  | Any ai-parrot-loaders loader instance.  Must implement ``_load(source) -> List[GraphDocument]`` (each with ``page_content`` and ``metadata`` attributes). |
| `source` | `str` |  | What the loader reads (file path, URL, etc.). |
| `source_uri` | `Optional[str]` | `None` | Names the nodes and the tree. Defaults to ``source``. |

Returns: `tuple[list[UniversalNode], list[UniversalEdge]]` — Tuple of ``(nodes, edges)``.  Returns ``([], [])`` on loader failure — the pipeline continues.

## Alias `NodeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.NodeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Attribute `PLAIN_TEXT_EXTENSIONS`

Type: `set[str]`

## Alias `PageIndexToolkit`

Re-exported from [`parrot.knowledge.pageindex.toolkit.PageIndexToolkit`](API-Reference-parrot.knowledge.pageindex.toolkit).

## Class `PlainTextLoader`

Read a text-like file straight off disk, with no loader backend.

``LoaderExtractor`` only needs an object exposing
``async _load(source) -> list[GraphDocument]``. For Markdown and plain text
that is a file read, so GraphIndex can ingest a documentation or
knowledge corpus without ai-parrot-loaders (and its markitdown/OCR
dependency chain) being installed. Richer formats — PDF, DOCX, HTML —
still route through the real loaders.

It is listed in :data:`HIERARCHICAL_LOADERS` so Markdown headings become
``SECTION`` nodes; a file with no headings falls back to a single
``DOCUMENT`` node on its own.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `object` | `None` | Accepted for signature parity with ai-parrot loaders; the path actually read is the one passed to :meth:`_load`. |
| `encoding` | `str` | `'utf-8'` | Text encoding. Undecodable bytes are replaced, never fatal. |

## Alias `UniversalEdge`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalEdge`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Attribute `logger`
