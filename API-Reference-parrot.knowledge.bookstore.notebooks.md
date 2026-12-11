# parrot.knowledge.bookstore.notebooks

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/bookstore/notebooks.py)

Bookstore notebooks: relation sheets and drafting — FEAT-876.

A *relation sheet* is a notebook node — in a scope's ``_library_notes`` or in a
book notebook ``<book_id>_notes`` — whose ``metadata.anchors`` point at two or
more distinct books. :func:`relation_sheets` projects every such node into
``origin="manual"`` :class:`~parrot.knowledge.bookstore.models.BookRelation`
edges; :func:`apply_relation_sheets` persists them in the scope DB that owns
each edge's source book, where a later computed ``relate_books`` run never
overwrites them (``CatalogStore.upsert_relations``).

Librarian *sectors* (nodes carrying ``metadata.sector_code``) are
classification, not relation claims: they routinely anchor many books and are
answered through :meth:`~parrot.knowledge.bookstore.library.Bookstore.find_books`,
so they are never projected into edges here.

*Drafting* (:func:`draft_library_notebook`, :func:`draft_book_notebook`)
proposes structure as ordinary notebook nodes with ``metadata.origin="draft"``.
A re-run updates its own drafts and never overwrites a node of any other
origin (a human or agent edit).

## Alias `Anchor`

Re-exported from [`parrot.knowledge.bookstore.models.Anchor`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `BookCommunity`

Re-exported from [`parrot.knowledge.bookstore.models.BookCommunity`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `BookRelation`

Re-exported from [`parrot.knowledge.bookstore.models.BookRelation`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `Bookstore`

Re-exported from [`parrot.knowledge.bookstore.library.Bookstore`](API-Reference-parrot.knowledge.bookstore.library).

## Alias `CatalogStore`

Re-exported from [`parrot.knowledge.bookstore.catalog.CatalogStore`](API-Reference-parrot.knowledge.bookstore.catalog).

## Alias `JSONTreeStore`

Re-exported from [`parrot.knowledge.pageindex.store.JSONTreeStore`](API-Reference-parrot.knowledge.pageindex.store).

## Alias `LIBRARY_NOTEBOOK`

Re-exported from [`parrot.knowledge.bookstore.library.LIBRARY_NOTEBOOK`](API-Reference-parrot.knowledge.bookstore.library).

## Alias `NOTEBOOK_SUFFIX`

Re-exported from [`parrot.knowledge.bookstore.library.NOTEBOOK_SUFFIX`](API-Reference-parrot.knowledge.bookstore.library).

## Alias `RelationKind`

Re-exported from [`parrot.knowledge.bookstore.models.RelationKind`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `SectorDraft`

Re-exported from [`parrot.knowledge.bookstore.models.SectorDraft`](API-Reference-parrot.knowledge.bookstore.models).

## Function `apply_relation_sheets`

Upsert the sheet relations into the store owning each edge's source; returns the edge count.

`apply_relation_sheets(store: Bookstore, scope: Optional[str] = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `Bookstore` |  | The library whose notebooks are read and whose catalogs are written. |
| `scope` | `Optional[str]` | `None` | Restrict the walk to one scope's notebooks (``None`` = every scope). Only a full walk (``None``) also prunes manual edges no sheet backs any more. |

Returns: `int` — Number of manual edges written.

## Function `draft_book_notebook`

Reading-guide skeleton: one empty ``note`` per top-level ToC entry, anchored, ``origin='draft'``.

Top level is the minimum ToC depth present. Each note anchors
``{book_id, scope, node_id, doc_id, revision}``; a section already carrying
a non-draft note anchored at it is left alone (``skipped_human``).

`draft_book_notebook(store: Bookstore, book_id: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `Bookstore` |  | The library holding the book. |
| `book_id` | `str` |  | The book whose notebook receives the skeleton. |

Returns: `dict[str, Any]` — ``{"created": n, "updated": n, "skipped_human": n}``.

## Function `draft_library_notebook`

Propose Dewey-like sectors with book anchors into ``_library_notes`` of ``scope``.

One sector per book community. With ``use_llm`` and a configured model each
community is described by one structured LLM call (falling back to the
no-LLM sector on any failure); without it the sector code is sequential
(``"000"``, ``"010"``, …) and its title is the community label.

`draft_library_notebook(store: Bookstore, scope: str = 'project', *, use_llm: bool = True) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `Bookstore` |  | The library to draft for. |
| `scope` | `str` | `'project'` | Scope whose library notebook receives the sectors. |
| `use_llm` | `bool` | `True` | Ask the configured model for codes/titles when one is available. |

Returns: `dict[str, Any]` — ``{"created": n, "updated": n, "skipped_human": n}``.

## Attribute `logger`

## Function `relation_sheets`

Every notebook node anchoring two or more books, as ``origin='manual'`` relations.

``metadata.rel`` picks the relation kind (default ``"parallels"``; a value
outside :data:`~parrot.knowledge.bookstore.models.RelationKind` skips the
node with a warning). For the directed kinds (``influenced_by``,
``responds_to``) the first anchored book is the source of one edge per
other book; symmetric kinds emit one edge per pair. Pairs are not
canonicalised here — :meth:`CatalogStore.upsert_relations` does that.

`relation_sheets(store: Bookstore, scope: Optional[str] = None) -> list[BookRelation]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `Bookstore` |  | The library whose notebooks are read. |
| `scope` | `Optional[str]` | `None` | Restrict the walk to one scope's notebooks (``None`` = every scope). |

Returns: `list[BookRelation]` — The sheet relations, in notebook/node order.

## Alias `structure_to_list`

Re-exported from [`parrot.knowledge.pageindex.utils.structure_to_list`](API-Reference-parrot.knowledge.pageindex.utils).
