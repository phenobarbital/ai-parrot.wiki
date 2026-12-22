# parrot.knowledge.bookstore.library

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/bookstore/library.py)

The Bookstore manager — catalogs + PageIndex trees per scope.

:class:`Bookstore` composes one :class:`~parrot.knowledge.bookstore.catalog.CatalogStore`
and one :class:`~parrot.knowledge.pageindex.toolkit.PageIndexToolkit`
per resolved library location (project first, then global), providing:

- the ingestion surface used by the ``bookstore`` CLI (:meth:`add_book`,
  :meth:`remove_book`, :meth:`refresh_card`), and
- the read surface wrapped by
  :class:`~parrot.knowledge.bookstore.toolkit.BookstoreToolkit` for
  agents (catalog search → ToC → in-book search → section read).

The whole library works without any LLM configured: ingestion falls
back to deterministic carding and searches run BM25-only.

## Alias `Anchor`

Re-exported from [`parrot.knowledge.bookstore.models.Anchor`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `Annotation`

Re-exported from [`parrot.knowledge.bookstore.models.Annotation`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `BookCard`

Re-exported from [`parrot.knowledge.bookstore.models.BookCard`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `BookCommunity`

Re-exported from [`parrot.knowledge.bookstore.models.BookCommunity`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `BookRelation`

Re-exported from [`parrot.knowledge.bookstore.models.BookRelation`](API-Reference-parrot.knowledge.bookstore.models).

## Class `Bookstore`

Personal indexed library over one or more library locations.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `locations` | `list[LibraryLocation]` |  | Ordered locations (project scope first) from :func:`~parrot.knowledge.bookstore.config.resolve_locations`. |
| `adapter` | `Optional[Any]` | `None` | Optional heavy :class:`~parrot.knowledge.pageindex.llm_adapter.PageIndexLLMAdapter`. When ``None`` the library runs in degraded (no-LLM) mode: BM25-only search and deterministic carding. |
| `lightweight_model` | `Optional[str]` | `None` | Optional cheap model id for PageIndex helper calls. Ignored (with a warning) when ``adapter`` is ``None``. |
| `reindex_lock_timeout_s` | `float` | `5.0` |  |
| `use_llm_walk` | `bool` | `False` | Whether searches opt in to the LLM tree walk. The walk remains disabled when no real LLM adapter is configured. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `has_llm` | `bool` | Whether a real LLM adapter is configured. |

### Method `Bookstore.doctor`

Report recovery, structural drift and missing judgements; optionally repair or relate.

A structural comparison only covers the derived table of contents.  It
cannot prove that a crashed publication did not replace text with
different content having an identical table of contents.

`doctor(scope: Optional[str] = None, *, repair: bool = False, relate: bool = False, use_llm: bool = True, notes: bool = False) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `Optional[str]` | `None` |  |
| `repair` | `bool` | `False` |  |
| `relate` | `bool` | `False` |  |
| `use_llm` | `bool` | `True` |  |
| `notes` | `bool` | `False` |  |

Returns: `dict[str, Any]`

### Method `Bookstore.list_books`

All cards across scopes, project scope winning collisions.

`list_books() -> list[BookCard]`

Returns: `list[BookCard]`

### Method `Bookstore.catalog_search`

Lexical "which book covers X?" search over the fichas.

`catalog_search(query: str, top_k: int = 8) -> list[BookCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `top_k` | `int` | `8` |  |

Returns: `list[BookCard]`

### Method `Bookstore.resolve_book`

Find a card by id across scopes (project first).

`resolve_book(book_id: str) -> tuple[BookCard, LibraryLocation]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  |  |

Returns: `tuple[BookCard, LibraryLocation]`

Raises:

- `BookstoreError` — When no scope holds ``book_id``.

### Method `Bookstore.get_card`

Full ficha for one book.

`get_card(book_id: str) -> BookCard`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  |  |

Returns: `BookCard`

### Method `Bookstore.get_toc`

Structured table of contents with node ids and page ranges.

`get_toc(book_id: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `Bookstore.search_book`

Hybrid search inside one book's tree, optionally returning bounded verbatim excerpts.

The LLM tree walk runs only when explicitly enabled on this store and
a real adapter is configured; otherwise this is BM25-only (requires
the optional ``bm25s``). With ``partial=True`` the PageIndex partial mode is used; its
``PartialSearchError`` (stable ``code``/``details``) propagates unchanged.

`search_book(book_id: str, query: str, top_k: int = 8, *, partial: bool = False, max_chars: StrictInt = 12000, max_passage_chars: StrictInt = 4000, max_fragments: StrictInt = 3, cursor: Optional[str] = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  | The book to search. |
| `query` | `str` |  | Natural-language question or keywords. |
| `top_k` | `int` | `8` | Maximum results. |
| `partial` | `bool` | `False` | Return relevant excerpts instead of whole-section candidates. |
| `max_chars` | `StrictInt` | `12000` | Global rendered-character budget of a partial response. |
| `max_passage_chars` | `StrictInt` | `4000` | Rendered-character budget per document of a partial response. |
| `max_fragments` | `StrictInt` | `3` | Maximum excerpts per document of a partial response. |
| `cursor` | `Optional[str]` | `None` | Continuation from a previous partial response. |

Returns: `list[dict[str, Any]]`

Raises:

- `PartialSearchError` — Invalid partial options, cursor or budget.

### Method `Bookstore.extract`

Resolve one book/scope and delegate strict extraction, decorated with book identity.

`extract(book_id: str, *, page: Optional[StrictInt] = None, paragraph: Optional[StrictInt] = None, seq: Optional[StrictInt] = None, start: Optional[StrictInt] = None, end: Optional[StrictInt] = None, max_chars: StrictInt = 12000, cursor: Optional[str] = None, expected_revision: Optional[str] = None, expected_manifest: Optional[str] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  | The book to extract from. |
| `page` | `Optional[StrictInt]` | `None` | Physical page, from 1. |
| `paragraph` | `Optional[StrictInt]` | `None` | Prose paragraph of ``page``, from 1. |
| `seq` | `Optional[StrictInt]` | `None` | Segment position (alternative to ``page``). |
| `start` | `Optional[StrictInt]` | `None` | First code point of the slice (with ``end``). |
| `end` | `Optional[StrictInt]` | `None` | Exclusive last code point of the slice (with ``start``). |
| `max_chars` | `StrictInt` | `12000` | Character budget of this call. |
| `cursor` | `Optional[str]` | `None` | ``next_cursor`` of a previous call. |
| `expected_revision` | `Optional[str]` | `None` | Revision the document must still have. |
| `expected_manifest` | `Optional[str]` | `None` | Manifest the document must still have. |

Returns: `dict[str, Any]`

Raises:

- `PartialSearchError` — With a stable ``code`` and ``details``; never wrapped.

### Method `Bookstore.read_section`

Load one section's markdown body (plus title/pages context).

Falls back to the node summary when the content sidecar is
missing.

`read_section(book_id: str, node_id: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  |  |
| `node_id` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `Bookstore.notebook_for`

Registered or on-disk ``<book_id>_notes`` in the book's scope (lazy ``kind='notes'`` upsert).

`notebook_for(book_id: str) -> Optional[BookCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  | The annotated book. |

Returns: `Optional[BookCard]` — The notebook card (scope stamped), or ``None`` when no notebook tree exists.

### Method `Bookstore.library_notebook`

Registered or on-disk ``_library_notes`` of ``scope``.

`library_notebook(scope: str) -> Optional[BookCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `str` |  | Library scope (``"project"`` or ``"global"``). |

Returns: `Optional[BookCard]` — The library notebook card, or ``None`` when its tree does not exist.

### Method `Bookstore.ensure_notebook`

Create the conventional notebook tree when missing and register it.

`ensure_notebook(book_id: Optional[str], scope: str = 'project') -> BookCard`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `Optional[str]` |  | Book to annotate, or ``None`` for the scope's library notebook. |
| `scope` | `str` | `'project'` | Scope of the library notebook; ignored for a book notebook, which always lives in the book's own scope. |

Returns: `BookCard` — The registered ``kind='notes'`` card.

### Method `Bookstore.remap_anchors`

Re-point notebook anchors of ``book_id`` after a re-index; never deletes (spec S9).

`remap_anchors(book_id: str, *, previous: Optional[dict[str, dict[str, Any]]] = None) -> dict[str, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  | The re-indexed book. |
| `previous` | `Optional[dict[str, dict[str, Any]]]` | `None` | Snapshot of the pre-re-index tree nodes (``_anchor_snapshot``). Without it only anchors whose node still exists can be judged; the rest are ``stale``. |

Returns: `dict[str, int]` — Counts ``{"current": n, "remapped": n, "stale": n}`` over the anchors of this book.

### Method `Bookstore.annotations_for`

Notes anchored to ``(book_id, node_id)``; ``[]`` when the book has no notebook.

`annotations_for(book_id: str, node_id: str) -> list[Annotation]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  | The annotated book. |
| `node_id` | `str` |  | Node of the book the notes point at. |

Returns: `list[Annotation]` — The anchored notebook nodes, in tree order.

### Method `Bookstore.find_books`

Which books treat ``query`` and where: sectors of every ``_library_notes`` first, catalog FTS fallback.

Each scope's library notebook is searched with the PageIndex hybrid search (BM25; the LLM
walk only when explicitly enabled and a real adapter is configured), project scope first.
A hit counts only when it is a sector node (``metadata.sector_code``) sharing at least one
query term with its code, title, summary or note body; its anchors are resolved through
``(scope, book_id)`` against the catalog (S11) — whole-book anchors name the book, node
anchors point at ToC entries.
Book bodies are never read. Without ``bm25s`` the sectors are matched by title only and
the ``hint`` says so.

`find_books(query: str, top_k: int = 5) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Topic or keywords. |
| `top_k` | `int` | `5` | Maximum sectors (or fallback books) returned. |

Returns: `dict[str, Any]` — ``{"source": "sectors", "sectors": [{code, title, books: [{book_id, title, scope, [{node_id, title, start_page, end_page}]}]}]}`` (plus ``hint`` when degraded), or ``{"source": "catalog_fts", "books": [brief...], "hint": ...}``.

### Method `Bookstore.agentic_retrieve`

Return per-book PageIndex evidence with generation-safe book citation labels.

`agentic_retrieve(book_id: str, query: str, top_k: int = 5, draft_answer: bool = True, budget_chars: Optional[int] = None, max_reads: Optional[int] = None, timeout_s: Optional[float] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  | Stable identifier of the indexed book to research. |
| `query` | `str` |  | Research question for the bounded PageIndex reading loop. |
| `top_k` | `int` | `5` | Number of first-stage candidates to consider. |
| `draft_answer` | `bool` | `True` | Whether PageIndex should ask the model for a final answer. |
| `budget_chars` | `Optional[int]` | `None` | Optional read-character budget forwarded to PageIndex. |
| `max_reads` | `Optional[int]` | `None` | Optional read-operation budget forwarded to PageIndex. |
| `timeout_s` | `Optional[float]` | `None` | Optional total request timeout forwarded to PageIndex. |

Returns: `dict[str, Any]`

Raises:

- `BookstoreError` — If the book lacks indexed segments or no compatible LLM is configured.
- `ValueError` — If PageIndex rejects a numeric argument.

### Method `Bookstore.decorate_citations`

Copy and enrich citations, using ownership only from the matching snapshot.

Public so other packages (the multi-store origin) decorate citations identically.

A current tree is safe to consult only when it is the same generation captured by
the PageIndex retrieval.  It may otherwise describe a re-indexed document whose
node ownership no longer applies to the already validated citation.

`decorate_citations(card: BookCard, scope: str, bundle: dict[str, Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `BookCard` |  |  |
| `scope` | `str` |  |  |
| `bundle` | `dict[str, Any]` |  |  |

Returns: `dict[str, Any]`

### Method `Bookstore.read_pages`

Read a page range of a book (``"5-7,12"``) with citable segment addresses.

`read_pages(book_id: str, pages: str, max_chars: int = 12000, cursor: Optional[str] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  |  |
| `pages` | `str` |  |  |
| `max_chars` | `int` | `12000` |  |
| `cursor` | `Optional[str]` | `None` |  |

Returns: `dict[str, Any]`

### Method `Bookstore.read_segments`

Read paragraphs of a book by position or a section's own text (``node_id``).

`read_segments(book_id: str, start: Optional[int] = None, end: Optional[int] = None, node_id: Optional[str] = None, max_chars: int = 12000, cursor: Optional[str] = None, *, expected_revision: Optional[str] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  | Stable identifier of the book to read. |
| `start` | `Optional[int]` | `None` | Optional first segment sequence number. |
| `end` | `Optional[int]` | `None` | Optional exclusive final segment sequence number. |
| `node_id` | `Optional[str]` | `None` | Optional section node to read instead of a sequence range. |
| `max_chars` | `int` | `12000` | Maximum text budget for the read. |
| `cursor` | `Optional[str]` | `None` | Optional continuation cursor from a previous read. |
| `expected_revision` | `Optional[str]` | `None` | Optional revision that the returned snapshot must match. |

Returns: `dict[str, Any]`

Raises:

- `RevisionMismatchError` — The returned snapshot or cursor names another revision.
- `BookstoreError` — The underlying read cannot be completed.

### Method `Bookstore.outline`

Compact outline of a book or one of its sections.

`outline(book_id: str, node_id: Optional[str] = None, max_depth: int = 3) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  |  |
| `node_id` | `Optional[str]` | `None` |  |
| `max_depth` | `int` | `3` |  |

Returns: `dict[str, Any]`

### Method `Bookstore.search`

Cross-book research search.

Shortlists books via the catalog (or validates ``book_ids``),
then searches each shortlisted tree — via the scoped LLM
tree-walk when an adapter is configured, else per-book BM25.

`search(query: str, book_ids: Optional[list[str]] = None, max_books: int = 3, top_k: int = 5, expand_related: bool = False) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Natural-language research question. |
| `book_ids` | `Optional[list[str]]` | `None` | Explicit books to search; ``None`` = catalog shortlist. |
| `max_books` | `int` | `3` | Cap on books searched (keep small — each book may cost an LLM call). |
| `top_k` | `int` | `5` | Per-book result cap in the BM25 path. |
| `expand_related` | `bool` | `False` | When ``True``, widen the shortlist with depth-1 related books (:meth:`related_books`, no extra LLM call) before applying ``max_books`` — the cap still applies afterwards, so this can only narrow *which* books are searched, never how many. |

Returns: `dict[str, Any]` — ``{"query", "books": [{book_id, title, scope, results|context}]}``.

### Method `Bookstore.related_books`

Walk the book graph outward from ``book_id`` (SQL-only, no LLM).

Backs both the CLI ``bookstore related`` command and the
``bookstore_related_books`` MCP tool — synchronous and
side-effect-free by design.

`related_books(book_id: str, rel: Optional[str] = None, depth: int = 1, top_k: int = 10, min_confidence: float = 0.0) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  | Origin book. |
| `rel` | `Optional[str]` | `None` | Optional relation kind filter. |
| `depth` | `int` | `1` | Hops to walk from ``book_id`` — clamped to 1 or 2. |
| `top_k` | `int` | `10` | Maximum results returned. |
| `min_confidence` | `float` | `0.0` | Drop LLM edges below this confidence (deterministic/community edges have no confidence and are never filtered by this). |

Returns: `list[dict[str, Any]]` — Dicts ``{book, rel, origin, weight, confidence, rationale, hop, via}`` — ``book`` is the neighbour's :meth:`BookCard.brief`, ``via`` is the hop-1 book that led to a hop-2 result (``None`` for hop-1). Ordered by hop ascending, then weight descending. When several edges reach the same book, the strongest (smallest hop, then largest weight) wins.

Raises:

- `BookstoreError` — When ``book_id`` is unknown.

### Method `Bookstore.relate_books`

Compute and persist relations for ``book_ids`` (or every visible book).

Runs Stage 1 (deterministic, always — unless ``communities_only``),
Stage 2 (LLM conceptual relations, when ``use_llm and self.has_llm
and not communities_only``), and Stage 3 (communities — a hook
only in this task; see :meth:`_relate_stage3`, wired by TASK-2917).

`relate_books(book_ids: Optional[list[str]] = None, *, use_llm: bool = True, communities: bool = True, communities_only: bool = False, force: bool = False, resolution: float = 1.0) -> RelateSummary`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_ids` | `Optional[list[str]]` | `None` | Explicit target book ids (validated via :meth:`resolve_book`), or ``None`` for every visible book. |
| `use_llm` | `bool` | `True` | Whether Stage 2 may run at all (still gated by :attr:`has_llm`). |
| `communities` | `bool` | `True` | Whether Stage 3 runs. |
| `communities_only` | `bool` | `False` | Skip Stage 1/2 entirely and only run Stage 3 (used by :meth:`add_folder`'s end-of-batch pass). |
| `force` | `bool` | `False` | Re-judge candidate pairs already logged in ``relation_judgements`` instead of skipping them. |
| `resolution` | `float` | `1.0` | Forwarded to Stage 3's community detection. |

Returns: `RelateSummary` — class:`RelateSummary` describing what ran.

Raises:

- `BookstoreError` — An explicit ``book_ids`` entry is unknown.

### Method `Bookstore.communities`

All communities from the merged graph (read-only, SQL-only).

`communities() -> list[BookCommunity]`

Returns: `list[BookCommunity]`

### Method `Bookstore.get_community`

One community by id.

`get_community(community_id: str) -> BookCommunity`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `community_id` | `str` |  |  |

Returns: `BookCommunity`

Raises:

- `BookstoreError` — When ``community_id`` is unknown.

### Method `Bookstore.export_wiki`

Project the book graph into a dedicated wikitoolkit plane.

Lazily imports ``parrot.knowledge.wiki``/``graphindex.export_html``
(via ``.wiki_export``) — the MCP read path never touches this
method, so ``parrot.knowledge.wiki`` never enters ``sys.modules``
there.

`export_wiki(output_dir: Optional[Path] = None, *, scope: str = 'project', register: bool = True) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `output_dir` | `Optional[Path]` | `None` | Export directory; defaults to ``<library>/wiki`` for ``scope``. |
| `scope` | `str` | `'project'` | Which library location to export (``"project"`` or ``"global"``); cards from every scope are still exported as pages (the graph is the full merged one), this only picks the output directory and the default namespace registry. |
| `register` | `bool` | `True` | Register namespace ``"bookstore"`` afterwards (project's ``.parrot/wiki.json`` normally, global ``wikis.json`` when ``scope="global"`` or no git root is found). |

Returns: `dict[str, Any]` — ``{"pages", "edges", "html", "json", "registered_in"}`` — ``registered_in`` is the registry path written, or ``None`` when ``register=False``.

Raises:

- `BookstoreError` — The wiki/graphindex packages are not
importable, or namespace registration conflicts with an
existing, different entry.

### Method `Bookstore.add_book`

Index a book file and catalog its ficha.

`add_book(file_path: str | Path, scope: str = 'project', title: Optional[str] = None, authors: Optional[list[str]] = None, topics: Optional[list[str]] = None, force: bool = False, *, relate: bool = False) -> tuple[BookCard, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `file_path` | `str \| Path` |  | Source PDF, Markdown, text, EPUB, MOBI, or DOCX book. |
| `scope` | `str` | `'project'` | Target library (``"project"`` or ``"global"``). |
| `title` | `Optional[str]` | `None` | Override the carded title (also seeds the slug). |
| `authors` | `Optional[list[str]]` | `None` | Override the carded authors. |
| `topics` | `Optional[list[str]]` | `None` | Override the carded topics. |
| `force` | `bool` | `False` | Re-index even when the same file (by sha256) is already catalogued. A file whose content changed at an already-catalogued path is always re-indexed in place (same ``book_id``), ``force`` or not. |
| `relate` | `bool` | `False` | When ``True``, run :meth:`relate_books` for just this book (Stages 1-2 only, no communities) right after cataloguing it. ``False`` by default (G3: plain ``add`` must never call the relation LLM). |

Returns: `tuple[BookCard, str]` — ``(card, status)`` where status is ``"added"``, ``"updated"`` or ``"skipped"`` (sha match without ``force``). ``"updated"`` also covers changed content at an already-catalogued path.

Raises:

- `BookstoreError` — Unsupported format, missing file, ``.pdf``
or ``.txt`` without an LLM, or EPUB without
``ai-parrot-loaders``.

### Method `Bookstore.import_tree`

Adopt an existing PageIndex tree as a book or a notebook, without re-ingesting.

``source`` is a tree JSON path outside the library (copied; the original is untouched) or an uncatalogued
tree name inside it (adopted in place). Status ``added`` | ``adopted`` | ``skipped`` (same snapshot sha).

`import_tree(source: str | Path, scope: str = 'project', *, as_kind: Literal['book', 'notes'] = 'book', notes_for: Optional[str] = None, title: Optional[str] = None, force: bool = False) -> tuple[BookCard, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str \| Path` |  |  |
| `scope` | `str` | `'project'` |  |
| `as_kind` | `Literal['book', 'notes']` | `'book'` |  |
| `notes_for` | `Optional[str]` | `None` |  |
| `title` | `Optional[str]` | `None` |  |
| `force` | `bool` | `False` |  |

Returns: `tuple[BookCard, str]`

Raises:

- `BookstoreError` — ``as_kind='book'`` with != 1 document; a ``_notes`` tree without ``as_kind='notes'``;
``notes_for`` already has a notebook and not ``force``; unresolvable body/segment references.

### Method `Bookstore.iter_folder_files`

Enumerate a folder's ingestable files.

`iter_folder_files(folder: str | Path, recursive: bool = False) -> tuple[list[Path], list[Path]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `folder` | `str \| Path` |  | Directory to scan. |
| `recursive` | `bool` | `False` | Also descend into subdirectories. |

Returns: `tuple[list[Path], list[Path]]` — ``(supported, ignored)`` — files whose suffix ``add_book`` can ingest, and the rest — both in stable alphabetical order (relative path).

Raises:

- `BookstoreError` — When ``folder`` is not a directory.

### Method `Bookstore.add_folder`

Index every supported file in a folder, one book per file.

Files are processed sequentially — each book can be a
minutes-long LLM batch, and sequential ingest is friendly to
provider rate limits. A failing file never stops the loop; its
error is recorded and the next file proceeds.

`add_folder(folder: str | Path, scope: str = 'project', recursive: bool = False, force: bool = False, *, relate: bool = False) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `folder` | `str \| Path` |  | Directory holding the books. |
| `scope` | `str` | `'project'` | Target library (``"project"`` or ``"global"``). |
| `recursive` | `bool` | `False` | Also ingest files in subdirectories. |
| `force` | `bool` | `False` | Re-index files already catalogued (by sha256). Files whose content changed at a catalogued path are always re-indexed in place. |
| `relate` | `bool` | `False` | When ``True``, each new book is related right after its own ingest (Stage 1-2 only, per file — same as ``add_book(relate=True)``); once the whole folder is processed, one Stage-3-only ``relate_books(None, communities_only=True)`` pass runs if at least one file was added/updated — communities are computed once over the whole merged library, never per file. |

Returns: `dict[str, Any]` — ``{"folder", "results": [{file, status, book_id?, error?}], "ignored": [paths]}`` where status is ``added`` / ``updated`` / ``skipped`` / ``failed``.

### Method `Bookstore.remove_book`

Remove a book — catalog row, PageIndex tree, and graph edges.

Edges touching ``book_id`` may live in either scope's DB (the
scope owning an edge's ``src`` — spec §7 cross-scope rule), so
the relation/judgement cascade runs across every store, not
just the book's own scope.

Any persisted community partition is also invalidated (spec §7:
community ids are membership hashes, so removing a member
changes every affected community's identity at once — there is
no way to "repair" the old partition in place). The next
successful ``relate_books(communities=True)`` recomputes it;
until then, ``communities()``/``get_community()`` correctly
report nothing rather than a book that no longer exists.

The book's notebook (``<book_id>_notes``) is kept by default as an
orphan (row kept, ``notes_for`` cleared); ``with_notes=True`` also
deletes the notebook tree and its row.

`remove_book(book_id: str, *, with_notes: bool = False) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  | The book to remove. |
| `with_notes` | `bool` | `False` | Also delete the book's notebook. |

Returns: `bool` — Whether the catalog row was removed.

### Method `Bookstore.optimize_book`

Optimize a book's PageIndex tree and refresh its structural card fields.

`optimize_book(book_id: str, *, apply: bool = False, llm_passes: Optional[bool] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  | Catalog id of the book whose tree should be optimized. |
| `apply` | `bool` | `False` | Whether to publish the optimized tree. Defaults to a dry run. |
| `llm_passes` | `Optional[bool]` | `None` | Whether to run model-backed optimizer passes. When omitted, follows whether this bookstore has an LLM adapter configured. |

Returns: `dict[str, Any]` — The optimizer report.

### Method `Bookstore.refresh_card`

Re-run carding on an existing tree (e.g. after enabling an LLM).

`refresh_card(book_id: str) -> BookCard`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  |  |

Returns: `BookCard`

### Method `Bookstore.update_card`

Overwrite the given descriptive fields of an existing card and persist it.

Only non-``None`` arguments are applied. ``title``/``summary`` are
stripped; an empty ``title`` is rejected. Marks the card
``card_origin="manual"``; community stamps survive untouched.

`update_card(book_id: str, *, title: Optional[str] = None, authors: Optional[list[str]] = None, topics: Optional[list[str]] = None, summary: Optional[str] = None) -> BookCard`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  |  |
| `title` | `Optional[str]` | `None` |  |
| `authors` | `Optional[list[str]]` | `None` |  |
| `topics` | `Optional[list[str]]` | `None` |  |
| `summary` | `Optional[str]` | `None` |  |

Returns: `BookCard`

Raises:

- `BookstoreError` — Unknown ``book_id``, empty ``title``, or no field given.

## Class `BookstoreError`

User-facing bookstore failure (bad input, missing book, no LLM…).

## Alias `CardDraft`

Re-exported from [`parrot.knowledge.bookstore.models.CardDraft`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `CatalogStore`

Re-exported from [`parrot.knowledge.bookstore.catalog.CatalogStore`](API-Reference-parrot.knowledge.bookstore.catalog).

## Alias `JSONTreeStore`

Re-exported from [`parrot.knowledge.pageindex.store.JSONTreeStore`](API-Reference-parrot.knowledge.pageindex.store).

## Attribute `LIBRARY_NOTEBOOK`

## Alias `LibraryLocation`

Re-exported from [`parrot.knowledge.bookstore.config.LibraryLocation`](API-Reference-parrot.knowledge.bookstore.config).

## Attribute `NOTEBOOK_SUFFIX`

## Alias `NodeContentStore`

Re-exported from [`parrot.knowledge.pageindex.content_store.NodeContentStore`](API-Reference-parrot.knowledge.pageindex.content_store).

## Alias `PDFStructureError`

Re-exported from [`parrot.knowledge.pageindex.layout.PDFStructureError`](API-Reference-parrot.knowledge.pageindex.layout).

## Alias `PageIndexToolkit`

Re-exported from [`parrot.knowledge.pageindex.toolkit.PageIndexToolkit`](API-Reference-parrot.knowledge.pageindex.toolkit).

## Alias `REL_WEIGHTS`

Re-exported from [`parrot.knowledge.bookstore.models.REL_WEIGHTS`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `REPLACED_MARKER`

Re-exported from [`parrot.knowledge.pageindex.toolkit.REPLACED_MARKER`](API-Reference-parrot.knowledge.pageindex.toolkit).

## Alias `RelateSummary`

Re-exported from [`parrot.knowledge.bookstore.models.RelateSummary`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `RevisionMismatchError`

Re-exported from [`parrot.knowledge.pageindex.segments.RevisionMismatchError`](API-Reference-parrot.knowledge.pageindex.segments).

## Alias `SegmentStore`

Re-exported from [`parrot.knowledge.pageindex.segment_store.SegmentStore`](API-Reference-parrot.knowledge.pageindex.segment_store).

## Alias `TreeLockTimeout`

Re-exported from [`parrot.knowledge.pageindex.locks.TreeLockTimeout`](API-Reference-parrot.knowledge.pageindex.locks).

## Alias `candidate_pairs`

Re-exported from [`parrot.knowledge.bookstore.relations.candidate_pairs`](API-Reference-parrot.knowledge.bookstore.relations).

## Alias `communities_from_result`

Re-exported from [`parrot.knowledge.bookstore.relations.communities_from_result`](API-Reference-parrot.knowledge.bookstore.relations).

## Alias `derive_toc`

Re-exported from [`parrot.knowledge.bookstore.carding.derive_toc`](API-Reference-parrot.knowledge.bookstore.carding).

## Alias `detect_book_communities`

Re-exported from [`parrot.knowledge.bookstore.relations.detect_book_communities`](API-Reference-parrot.knowledge.bookstore.relations).

## Alias `deterministic_relations`

Re-exported from [`parrot.knowledge.bookstore.relations.deterministic_relations`](API-Reference-parrot.knowledge.bookstore.relations).

## Alias `disambiguate_title`

Re-exported from [`parrot.knowledge.bookstore.carding.disambiguate_title`](API-Reference-parrot.knowledge.bookstore.carding).

## Function `docx_to_markdown`

Convert a Word document to markdown via ``parrot_loaders``.

Reuses ``MSWordLoader.docx_to_markdown`` (heading styles → markdown
headings, tables → markdown tables). The import is lazy —
``ai-parrot-loaders`` is a separate distribution and core must not
hard-depend on it — and the synchronous conversion is offloaded with
:func:`asyncio.to_thread`. A document with no Word heading styles
yields heading-less markdown and therefore a 0-chapter tree (the same
accepted behaviour as the markdown route).

`docx_to_markdown(path: Path) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  | Path to the ``.docx`` file. |

Returns: `str` — The converted markdown.

Raises:

- `BookstoreError` — When ``ai-parrot-loaders`` is not installed, or the
document has no readable content.

## Alias `fallback_card_fields`

Re-exported from [`parrot.knowledge.bookstore.carding.fallback_card_fields`](API-Reference-parrot.knowledge.bookstore.carding).

## Alias `fallback_label`

Re-exported from [`parrot.knowledge.bookstore.relations.fallback_label`](API-Reference-parrot.knowledge.bookstore.relations).

## Alias `generate_card_fields`

Re-exported from [`parrot.knowledge.bookstore.carding.generate_card_fields`](API-Reference-parrot.knowledge.bookstore.carding).

## Alias `judge_relations`

Re-exported from [`parrot.knowledge.bookstore.relations.judge_relations`](API-Reference-parrot.knowledge.bookstore.relations).

## Alias `label_community`

Re-exported from [`parrot.knowledge.bookstore.relations.label_community`](API-Reference-parrot.knowledge.bookstore.relations).

## Alias `llm_relations_from_draft`

Re-exported from [`parrot.knowledge.bookstore.relations.llm_relations_from_draft`](API-Reference-parrot.knowledge.bookstore.relations).

## Attribute `logger`

## Alias `merged_cards`

Re-exported from [`parrot.knowledge.bookstore.catalog.merged_cards`](API-Reference-parrot.knowledge.bookstore.catalog).

## Alias `merged_communities`

Re-exported from [`parrot.knowledge.bookstore.catalog.merged_communities`](API-Reference-parrot.knowledge.bookstore.catalog).

## Alias `merged_relations`

Re-exported from [`parrot.knowledge.bookstore.catalog.merged_relations`](API-Reference-parrot.knowledge.bookstore.catalog).

## Alias `merged_search`

Re-exported from [`parrot.knowledge.bookstore.catalog.merged_search`](API-Reference-parrot.knowledge.bookstore.catalog).

## Function `notebook_tree_name`

Tree name of a book's notebook, or of the scope's library notebook when ``book_id`` is ``None``.

`notebook_tree_name(book_id: Optional[str]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `Optional[str]` |  | The annotated book's id, or ``None`` for the scope-wide library notebook. |

Returns: `str` — ``"<book_id>_notes"`` or ``"_library_notes"``.

## Alias `sample_sections`

Re-exported from [`parrot.knowledge.bookstore.carding.sample_sections`](API-Reference-parrot.knowledge.bookstore.carding).

## Alias `slugify`

Re-exported from [`parrot.knowledge.bookstore.carding.slugify`](API-Reference-parrot.knowledge.bookstore.carding).

## Alias `structure_to_list`

Re-exported from [`parrot.knowledge.pageindex.utils.structure_to_list`](API-Reference-parrot.knowledge.pageindex.utils).

## Alias `tree_lock`

Re-exported from [`parrot.knowledge.pageindex.locks.tree_lock`](API-Reference-parrot.knowledge.pageindex.locks).

## Alias `unique_slug`

Re-exported from [`parrot.knowledge.bookstore.carding.unique_slug`](API-Reference-parrot.knowledge.bookstore.carding).
