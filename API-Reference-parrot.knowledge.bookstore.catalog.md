# parrot.knowledge.bookstore.catalog

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/bookstore/catalog.py)

SQLite + FTS5 catalog store for Bookstore cards.

One ``library.db`` per library location holds the ``books`` table (the
durable card rows) plus a plain content-carrying ``books_fts`` FTS5
table for lexical "which book covers X?" queries.

Design notes (mirroring the repo's canonical SQLite planes):

- Synchronous ``sqlite3`` with short-lived per-call connections, WAL
  journal — the :class:`~parrot.knowledge.wiki.sources.SourceCollectionManager`
  pattern. The catalog is tiny (tens of rows); every call is
  sub-millisecond, so blocking inside async tool methods is negligible
  and the Click CLI stays wrapper-free. Switching to ``aiosqlite``
  (the ``graphindex/persist_sqlite.py`` pattern) later is mechanical.
- The read-only guarantee of the MCP surface is enforced at the
  toolkit layer (``BookstoreToolkit`` simply exposes no write methods),
  not by the database connection.
- Additive column migrations via ``PRAGMA table_info`` (same shape as
  ``persist_sqlite.py``).
- FTS5 upserts are DELETE + INSERT — ``INSERT OR REPLACE`` on a
  non-rowid key silently duplicates FTS rows.
- FTS5 availability is probed at first connect; when the SQLite build
  lacks it, :meth:`CatalogStore.search` falls back to ``LIKE``.

## Alias `BookCard`

Re-exported from [`parrot.knowledge.bookstore.models.BookCard`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `BookCommunity`

Re-exported from [`parrot.knowledge.bookstore.models.BookCommunity`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `BookRelation`

Re-exported from [`parrot.knowledge.bookstore.models.BookRelation`](API-Reference-parrot.knowledge.bookstore.models).

## Class `CatalogStore`

Card catalog over one ``library.db`` file.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `db_path` | `Path \| str` |  | Location of the SQLite database. Parent directories and the schema are created on construction. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `supports_fts` | `bool` | Whether this database has a usable ``books_fts`` table. |

### Method `CatalogStore.upsert`

Insert or replace one card (and its FTS row) atomically.

`upsert(card: BookCard) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `BookCard` |  | The card to persist. ``card.scope`` is not stored — scope is implicit per database file. |

### Method `CatalogStore.remove`

Delete a card (books row + FTS row).

`remove(book_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  |  |

Returns: `bool` — ``True`` when a row was actually deleted.

### Method `CatalogStore.get`

Load one card by id, or ``None``.

`get(book_id: str) -> Optional[BookCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  |  |

Returns: `Optional[BookCard]`

### Method `CatalogStore.find_by_sha`

Find the card for an already-ingested source file, if any.

`find_by_sha(sha256: str) -> Optional[BookCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sha256` | `str` |  |  |

Returns: `Optional[BookCard]`

### Method `CatalogStore.find_by_path`

Find the card whose stored ``source_path`` equals ``source_path``.

The value is the resolved path string ``Bookstore.add_book`` stores, so
this is an exact string match — callers pass ``str(path)`` of a
resolved ``Path``.

`find_by_path(source_path: str) -> Optional[BookCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_path` | `str` |  |  |

Returns: `Optional[BookCard]`

### Method `CatalogStore.list_cards`

Cards of one ``kind`` ordered by title; ``None`` returns every row.

`list_cards(kind: Optional[str] = 'book') -> list[BookCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Optional[str]` | `'book'` | ``"book"`` (default), ``"notes"``, or ``None`` for all rows. |

Returns: `list[BookCard]` — The matching cards, ordered by title.

### Method `CatalogStore.notebook_for`

The ``kind='notes'`` row whose ``notes_for == book_id``, or ``None``.

`notebook_for(book_id: str) -> Optional[BookCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  | The book whose notebook is wanted. |

Returns: `Optional[BookCard]` — The notebook card, or ``None`` when the book has none.

### Method `CatalogStore.library_notebook`

The ``kind='notes'`` row with ``notes_for IS NULL`` (tree ``_library_notes``), or ``None``.

`library_notebook() -> Optional[BookCard]`

Returns: `Optional[BookCard]`

### Method `CatalogStore.taken_slugs`

Every id already used in this catalog — books AND notebooks.

Deliberately not kind-filtered (unlike :meth:`list_cards` / :meth:`search`): a notebook's tree name
(``<book>_notes``) must stay taken so slug allocation can never reuse it.

`taken_slugs() -> set[str]`

Returns: `set[str]`

### Method `CatalogStore.search`

Lexical card search — "which book covers X?".

Uses BM25 over ``books_fts`` when FTS5 is available, otherwise a
``LIKE`` scan over title/topics/summary/toc_digest. Scores are
"higher is better" in both modes (BM25 rank is negated).

`search(query: str, top_k: int = 8) -> list[tuple[BookCard, float]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Free-form topic/keyword query. |
| `top_k` | `int` | `8` | Maximum cards returned. |

Returns: `list[tuple[BookCard, float]]` — ``(card, score)`` tuples, best first.

### Method `CatalogStore.upsert_relations`

Insert or replace edges, canonicalising symmetric pairs.

`upsert_relations(relations: list[BookRelation]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `relations` | `list[BookRelation]` |  | Edges to persist. Existing rows sharing the canonical ``(src, dst, rel)`` key are replaced, except a ``origin="manual"`` row by a computed (non-manual) edge. |

### Method `CatalogStore.delete_relations`

Delete edges matching ``book_id`` (as either endpoint) and/or ``origin``.

With no filters, deletes every edge in this store.

`delete_relations(book_id: Optional[str] = None, origin: Optional[str] = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `Optional[str]` | `None` |  |
| `origin` | `Optional[str]` | `None` |  |

Returns: `int` — Number of rows deleted.

### Method `CatalogStore.delete_relation_pair`

Delete edge(s) between exactly this pair, in whichever direction stored.

Added for TASK-2916 (Stage 2 orchestration): symmetric relations
are canonicalised ``src < dst`` on write, so the caller judging
one book against a candidate must be able to replace "its" row
regardless of which id ended up as ``src_book_id`` in storage —
without touching any *other* pair (spec §7: an edge judged
earlier from the *other* book's perspective must survive). Not
expressible with :meth:`delete_relations`, whose ``book_id``
filter matches either endpoint against every OTHER edge too.

`delete_relation_pair(src_book_id: str, dst_book_id: str, *, origin: Optional[str] = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `src_book_id` | `str` |  | One endpoint. |
| `dst_book_id` | `str` |  | The other endpoint. |
| `origin` | `Optional[str]` | `None` | Optional origin filter (e.g. ``"llm"``). |

Returns: `int` — Number of rows deleted (0 or 1 for symmetric rels; up to 2 if both directions happen to hold distinct ``rel`` values, e.g. a directed ``influenced_by`` plus a symmetric one).

### Method `CatalogStore.list_relations`

Edges touching ``book_id`` in either direction, optionally filtered by ``rel``.

`list_relations(book_id: str, rel: Optional[str] = None) -> list[BookRelation]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  |  |
| `rel` | `Optional[str]` | `None` |  |

Returns: `list[BookRelation]`

### Method `CatalogStore.record_judgements`

Log every candidate judged for ``src`` in this LLM call.

`record_judgements(src: str, judgements: list[RelationJudgement], model: str = '') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `src` | `str` |  | Source book id the judgements were requested for. |
| `judgements` | `list[RelationJudgement]` |  | One entry per candidate considered, including ``rel="none"`` verdicts. |
| `model` | `str` | `''` | Model identifier, for auditability. |

### Method `CatalogStore.judged_pairs`

Book ids already judged as a candidate for ``src``.

`judged_pairs(src: str) -> set[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `src` | `str` |  |  |

Returns: `set[str]`

### Method `CatalogStore.judgement_count`

Count judgement rows touching either endpoint, including ``rel='none'``.

`judgement_count(book_id: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  |  |

Returns: `int`

### Method `CatalogStore.delete_judgements`

Delete every judgement row touching ``book_id`` in either direction.

`delete_judgements(book_id: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  |  |

Returns: `int`

### Method `CatalogStore.upsert_communities`

Replace the entire partition with ``communities``.

The ``communities`` table holds one merged-graph partition at a
time — every Stage 3 run rewrites it from scratch.

`upsert_communities(communities: list[BookCommunity]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `communities` | `list[BookCommunity]` |  |  |

### Method `CatalogStore.list_communities`

All communities, largest first.

`list_communities() -> list[BookCommunity]`

Returns: `list[BookCommunity]`

### Method `CatalogStore.get_community`

Load one community by id, or ``None``.

`get_community(community_id: str) -> Optional[BookCommunity]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `community_id` | `str` |  |  |

Returns: `Optional[BookCommunity]`

### Method `CatalogStore.set_card_community`

Write back a card's community assignment (Stage 3 persistence).

`set_card_community(book_id: str, community_id: Optional[str], label: Optional[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  |  |
| `community_id` | `Optional[str]` |  |  |
| `label` | `Optional[str]` |  |  |

## Alias `RelationJudgement`

Re-exported from [`parrot.knowledge.bookstore.models.RelationJudgement`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `SYMMETRIC_RELS`

Re-exported from [`parrot.knowledge.bookstore.models.SYMMETRIC_RELS`](API-Reference-parrot.knowledge.bookstore.models).

## Attribute `logger`

## Function `merged_cards`

Merge listings from several catalogs; earlier scopes win collisions.

`merged_cards(stores: list[tuple[str, CatalogStore]]) -> list[BookCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `stores` | `list[tuple[str, CatalogStore]]` |  | Ordered ``(scope, store)`` pairs, project first. |

Returns: `list[BookCard]` — Cards with ``scope`` stamped, deduplicated by ``book_id``.

## Function `merged_communities`

Return the community partition from the first store that has one.

Communities are computed once over the merged project+global graph
and persisted to a single scope DB (project when present, else
global — spec §2 step 3); this returns whichever store actually
holds the rows, never merges partitions from multiple stores.

`merged_communities(stores: list[tuple[str, CatalogStore]]) -> list[BookCommunity]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `stores` | `list[tuple[str, CatalogStore]]` |  | Ordered ``(scope, store)`` pairs, project first. |

Returns: `list[BookCommunity]`

## Function `merged_relations`

Union relation edges across scopes, dropping dangling endpoints.

A global book may relate to books in several projects; each project
only ever sees edges whose *both* endpoints it can currently see
(spec §7 cross-scope dangling rule) — never raises on an unknown
endpoint, just silently filters it out.

`merged_relations(stores: list[tuple[str, CatalogStore]], visible_ids: set[str]) -> list[BookRelation]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `stores` | `list[tuple[str, CatalogStore]]` |  | Ordered ``(scope, store)`` pairs, project first. |
| `visible_ids` | `set[str]` |  | Book ids visible to the caller — typically ``{c.book_id for c in merged_cards(stores)}``. |

Returns: `list[BookRelation]` — Deduplicated edges; the earlier scope wins ``(src, dst, rel)`` collisions.

## Function `merged_search`

Search several catalogs and merge by score.

BM25 scores from different databases are not strictly comparable;
for a shortlist that is acceptable — ties break toward the earlier
(project) scope. Collisions on ``book_id`` keep the earlier scope's
card only.

`merged_search(stores: list[tuple[str, CatalogStore]], query: str, top_k: int = 8) -> list[BookCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `stores` | `list[tuple[str, CatalogStore]]` |  | Ordered ``(scope, store)`` pairs, project first. |
| `query` | `str` |  | Free-form topic query. |
| `top_k` | `int` | `8` | Maximum merged results. |

Returns: `list[BookCard]`

## Alias `slugify`

Re-exported from [`parrot.knowledge.bookstore.carding.slugify`](API-Reference-parrot.knowledge.bookstore.carding).
