# parrot.knowledge.wiki.arango_store

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/arango_store.py)

ArangoDBWikiStore — ArangoDB-backed retrieval plane for the LLM Wiki.

Third :class:`~parrot.knowledge.wiki.store.BaseWikiStore` backend (FEAT-400),
alongside :class:`~parrot.knowledge.wiki.store.SQLiteWikiStore` and
:class:`~parrot.knowledge.wiki.file_store.InMemoryWikiStore`. Enables a
shared, server-hosted wiki: pages, edges, embeddings, sources, and metadata
each map to an ArangoDB document collection (prefixed ``wiki_``) in a
configurable database (default ``wiki_{wiki_name}``).

An ArangoSearch view (``{wiki_name}_pages_view``) provides BM25 lexical
search over ``title``/``summary``/``body``. Vector search uses the shared
:func:`~parrot.knowledge.wiki.store.rank_by_cosine` brute-force helper over
embeddings fetched from ``wiki_embeddings`` — matching the SQLite/in-memory
backends' contract rather than a native ArangoDB vector index (out of scope
for this feature, see the spec's Non-Goals).

Connection is via ``asyncdb``'s ArangoDB driver (``AsyncDB("arangodb", ...)``,
the same driver used by
:class:`~parrot.knowledge.ontology.graph_store.ArangoOntologyGraphStore`). The
constructor is synchronous — the connection, database, collections, and
view are created lazily by :meth:`ArangoDBWikiStore.initialize`, which every
public method calls through :meth:`ArangoDBWikiStore._ensure_init`.

## Class `ArangoDBWikiStore`

ArangoDB-backed wiki retrieval plane.

Uses ``asyncdb``'s ArangoDB driver for document CRUD (via AQL UPSERT)
and ArangoSearch views for BM25 full-text search. Vector search uses
the shared :func:`rank_by_cosine` helper over embeddings fetched from
the ``wiki_embeddings`` collection.

Example::

    store = ArangoDBWikiStore(
        {"host": "127.0.0.1", "port": 8529, "username": "root", "password": ""},
        wiki_name="my-wiki",
    )
    await store.initialize()
    await store.upsert_pages([WikiPageRecord(concept_id="intro", ...)])
    hits = await store.search_fts("neural networks", limit=5)
    await store.close()

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `arango_params` | `dict[str, Any]` |  | Connection params for ``AsyncDB("arangodb", ...)`` (``host``, ``port``, ``username``, ``password``, ...) — credentials are resolved by the caller from ``ARANGODB_*`` environment variables, never hardcoded here. |
| `database` | `str` | `''` | Target ArangoDB database name. Defaults to ``wiki_{wiki_name}``. |
| `wiki_name` | `str` | `''` | Wiki name, used for the default database name and the ArangoSearch view name (``{wiki_name}_pages_view``). |
| `text_analyzer` | `str` | `'text_en'` | ArangoSearch text analyzer(s) for the pages view. Accepts one name (``"text_en"``) or a comma-separated list (``"text_en,text_es"``) to index and search the same fields under several language analyzers at once — see :attr:`ArangoDBWikiStore.analyzers`. |
| `read_only` | `bool` | `False` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `database` | `str` | Name of the ArangoDB database this store connects to. |
| `read_only` | `bool` | Whether this store was opened strictly for reading. |
| `analyzers` | `list[str]` | The ArangoSearch analyzers this store indexes and searches with.  ``text_analyzer`` may name a single analyzer (``"text_en"``) or a comma-separated list (``"text_en,text_es"``). A list makes the pages view index ``title``/``summary``/``body`` under every listed analyzer, and makes :meth:`search_fts` match a query under each of them — so a Spanish query finds Spanish text and an English query finds English text, against one corpus.  Order is preserved and duplicates are dropped, so the view's link definition is stable across restarts (which is what :meth:`_create_pages_view` compares against to decide whether the view needs updating). |

### Method `ArangoDBWikiStore.initialize`

Connect to ArangoDB and create the database/collections/view.

Idempotent — safe to call multiple times (guarded by an
``asyncio.Lock`` plus an ``_initialized`` flag). The target
database is created automatically by the driver's own
``connection()`` on first connect.

With ``read_only=True`` (a federated namespace, FEAT-450) this
**verifies instead of provisioning**: nothing is created, and a
database or page collection that does not exist raises
:class:`FileNotFoundError` so the caller can report the
namespace as unbuilt rather than silently standing up an empty
one on someone else's server.

`initialize() -> None`

Raises:

- `FileNotFoundError` — ``read_only`` and the plane does not exist.

### Method `ArangoDBWikiStore.close`

Close the underlying ArangoDB connection.

`close() -> None`

### Method `ArangoDBWikiStore.get_meta`

Read one plane metadata value from ``wiki_meta`` (FEAT-609 Q2).

`get_meta(key: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |

Returns: `str | None`

### Method `ArangoDBWikiStore.set_meta`

Upsert one plane metadata value into ``wiki_meta``.

`set_meta(key: str, value: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |
| `value` | `str` |  |  |

Raises:

- `PermissionError` — When the store is read-only.

### Method `ArangoDBWikiStore.upsert_pages`

Insert or update wiki pages via AQL UPSERT.

`upsert_pages(pages: list[WikiPageRecord]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pages` | `list[WikiPageRecord]` |  | Page records to write. |

Returns: `int` — Number of pages written.

### Method `ArangoDBWikiStore.compare_and_swap_page`

Conditionally write one page with a document revision precondition.

See :meth:`BaseWikiStore.compare_and_swap_page` for the contract.
Executed as ONE server-side operation — an unlocked read followed by
a write would reintroduce exactly the race this primitive closes.

`compare_and_swap_page(page: WikiPageRecord, expected_content_hash: Optional[str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `page` | `WikiPageRecord` |  |  |
| `expected_content_hash` | `Optional[str]` |  |  |

Returns: `bool`

### Method `ArangoDBWikiStore.add_edges`

Insert typed edges via AQL UPSERT.

`add_edges(edges: list[tuple]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `edges` | `list[tuple]` |  | ``(src, dst, rel)`` or ``(src, dst, rel, provenance)`` tuples; a missing provenance defaults to ``'extracted'``. |

Returns: `int` — Number of edges written.

### Method `ArangoDBWikiStore.replace_source_slice`

Atomically replace all pages/edges derived from one source.

Deletes existing pages whose ``source_id`` matches (plus their
embeddings and any edges touching them), then inserts the
replacements. Incoming edges from OTHER sources are preserved
when the replacement re-inserts the same stable ``concept_id`` —
matching :meth:`SQLiteWikiStore.replace_source_slice`'s contract.

`replace_source_slice(source_id: str, pages: list[WikiPageRecord], edges: Optional[list[tuple[str, str, str]]] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_id` | `str` |  | Source whose derived pages are being replaced. |
| `pages` | `list[WikiPageRecord]` |  | Replacement page records. |
| `edges` | `Optional[list[tuple[str, str, str]]]` | `None` | Optional replacement ``(src, dst, rel)`` edges. |

Returns: `dict[str, Any]` — ``{"pages_deleted": N, "pages_written": M, "edges_written": K}``

### Method `ArangoDBWikiStore.upsert_symbols`

Persist symbols with optional source-slice replacement semantics.

`upsert_symbols(symbols: list[SymbolRecord], source_id: Optional[str] = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `symbols` | `list[SymbolRecord]` |  |  |
| `source_id` | `Optional[str]` | `None` |  |

Returns: `int`

### Method `ArangoDBWikiStore.symbols_for`

Return every symbol for a file, ordered by source line.

`symbols_for(rel_path: str) -> list[SymbolRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rel_path` | `str` |  |  |

Returns: `list[SymbolRecord]`

### Method `ArangoDBWikiStore.find_symbols`

Find symbols using exact and prefix filters.

`find_symbols(name: Optional[str] = None, *, qualname_prefix: Optional[str] = None, kind: Optional[str] = None, language: Optional[str] = None, path_prefix: Optional[str] = None, limit: int = 50) -> list[SymbolRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `Optional[str]` | `None` |  |
| `qualname_prefix` | `Optional[str]` | `None` |  |
| `kind` | `Optional[str]` | `None` |  |
| `language` | `Optional[str]` | `None` |  |
| `path_prefix` | `Optional[str]` | `None` |  |
| `limit` | `int` | `50` |  |

Returns: `list[SymbolRecord]`

### Method `ArangoDBWikiStore.search_symbols_fts`

Search symbol names and documentation through the ArangoSearch view.

`search_symbols_fts(query: str, limit: int = 20) -> list[SymbolRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `limit` | `int` | `20` |  |

Returns: `list[SymbolRecord]`

### Method `ArangoDBWikiStore.delete_page`

Delete a page and its embeddings/edges.

`delete_page(concept_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  | Page identity to delete. |

Returns: `bool` — ``True`` when a page document was actually deleted.

### Method `ArangoDBWikiStore.upsert_embedding`

Store (or replace) the embedding vector for a page.

`upsert_embedding(concept_id: str, vector: list[float], model: str = '') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  | Page the vector belongs to. |
| `vector` | `list[float]` |  | Embedding as a list of floats. |
| `model` | `str` | `''` | Identifier of the embedding model used. |

### Method `ArangoDBWikiStore.get_page`

Fetch a single page by ``concept_id`` (falls back to ``node_id``).

`get_page(concept_id: str, include_body: bool = True) -> Optional[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  | Stable page identity — a volatile PageIndex ``node_id`` is also accepted, for parity with the other backends. |
| `include_body` | `bool` | `True` | When ``False`` the body field is omitted. |

Returns: `Optional[dict[str, Any]]` — Page dict, or ``None`` when not found.

### Method `ArangoDBWikiStore.list_pages`

List page stubs (no bodies), optionally filtered.

`list_pages(category: Optional[str] = None, limit: int = 100, origin: Optional[list[str]] = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `category` | `Optional[str]` | `None` | Exact category pre-filter. |
| `limit` | `int` | `100` | Maximum rows returned. |
| `origin` | `Optional[list[str]]` | `None` | Optional origin filter, e.g. ``["memory", "authored"]``. |

Returns: `list[dict[str, Any]]` — Stub dicts ordered by ``updated_at`` (newest first).

### Method `ArangoDBWikiStore.search_fts`

BM25 lexical search over title/summary/body via ArangoSearch.

Matches the query under every analyzer in :attr:`analyzers`, so a
store configured with ``"text_en,text_es"`` answers Spanish and
English queries against the same corpus.

`search_fts(query: str, category: Optional[str] = None, limit: int = 10) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Free-form natural-language query. |
| `category` | `Optional[str]` | `None` | Optional exact category pre-filter. |
| `limit` | `int` | `10` | Maximum results. |

Returns: `list[dict[str, Any]]` — Stub dicts with a ``score`` key (BM25, higher is better).

### Method `ArangoDBWikiStore.search_vector`

Cosine-similarity search over stored page embeddings.

Fetches every embedding + its page stub via AQL, then delegates
ranking to the shared :func:`rank_by_cosine` helper (brute-force
in-process scan — appropriate at wiki scale, and keeps parity
with the SQLite/in-memory backends rather than a native ArangoDB
vector index).

`search_vector(embedding: list[float], limit: int = 10) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `embedding` | `list[float]` |  | Query vector. |
| `limit` | `int` | `10` | Maximum results. |

Returns: `list[dict[str, Any]]` — Stub dicts with a ``score`` key in [-1, 1] (cosine).

### Method `ArangoDBWikiStore.neighbors`

Return edge-adjacent pages/targets of a concept.

`neighbors(concept_id: str, rel: Optional[str] = None, direction: str = 'both') -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  | Seed page identity. |
| `rel` | `Optional[str]` | `None` | Optional exact relation filter. |
| `direction` | `str` | `'both'` | ``"out"``, ``"in"``, or ``"both"``. |

Returns: `list[dict[str, Any]]` — Dicts with ``concept_id``, ``rel``, ``direction`` and — when the target is a known page — its stub fields.

### Method `ArangoDBWikiStore.dump_pages`

Return every page row WITH bodies (bulk export path).

`dump_pages() -> list[dict[str, Any]]`

Returns: `list[dict[str, Any]]`

### Method `ArangoDBWikiStore.dump_edges`

Return every edge row (bulk export path).

`dump_edges() -> list[dict[str, Any]]`

Returns: `list[dict[str, Any]]`

### Method `ArangoDBWikiStore.stats`

Aggregate counters for the wiki.

`stats() -> dict[str, Any]`

Returns: `dict[str, Any]` — ``{"pages": N, "edges": M, "sources": S, "embeddings": E, "total_tokens": T, "categories": {...}}``

### Method `ArangoDBWikiStore.orphan_sources`

Sources that produced no pages (zero matching rows in pages).

`orphan_sources() -> list[str]`

Returns: `list[str]`

### Method `ArangoDBWikiStore.broken_edges`

Edges whose destination is neither a page nor a source.

`broken_edges() -> list[dict[str, Any]]`

Returns: `list[dict[str, Any]]`

### Method `ArangoDBWikiStore.missing_bodies`

Pages with an empty body (stub rows without content).

`missing_bodies() -> list[str]`

Returns: `list[str]`

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Attribute `EDGES_COLLECTION`

## Attribute `EMBEDDINGS_COLLECTION`

## Attribute `META_COLLECTION`

## Attribute `PAGES_COLLECTION`

## Attribute `SOURCES_COLLECTION`

## Attribute `SYMBOLS_COLLECTION`

## Alias `SymbolRecord`

Re-exported from [`parrot.knowledge.wiki.symbols.SymbolRecord`](API-Reference-parrot.knowledge.wiki.symbols).

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Function `document_key`

Derive a valid ArangoDB ``_key`` from a wiki identity string.

Wiki identities are path-shaped (``file:src/main.py``,
``dir:packages/ai-parrot``) and ArangoDB rejects ``/`` — and every
other character outside :data:`_KEY_SAFE` — in a ``_key``. Keys are
therefore percent-encoded, which is reversible, collision-free, and
keeps them human-readable in the ArangoDB web UI. ``%`` is itself a
legal ``_key`` character, so the encoding needs no second escape.

Identities whose encoding would exceed :data:`_KEY_MAX_BYTES` are
truncated and suffixed with a SHA-1 digest of the *original*
identity, so long paths stay unique.

The raw identity is always stored in a regular field
(``concept_id`` / ``src`` / ``dst``), so nothing downstream has to
decode a key to recover it.

`document_key(identity: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `identity` | `str` |  | Raw identity string (e.g. a page ``concept_id``). |

Returns: `str` — A string usable directly as an ArangoDB ``_key``.

## Function `edge_key`

Derive a valid ArangoDB ``_key`` for a typed edge.

Same contract as :func:`document_key`, applied to the composite
``src__dst__rel`` edge identity (which is very likely to exceed the
key length limit, since it concatenates two page paths).

`edge_key(src: str, dst: str, rel: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `src` | `str` |  | Source page ``concept_id``. |
| `dst` | `str` |  | Target page ``concept_id``. |
| `rel` | `str` |  | Edge relation (e.g. ``contains``, ``references``). |

Returns: `str` — A string usable directly as an ArangoDB ``_key``.

## Alias `estimate_tokens`

Re-exported from [`parrot.knowledge.wiki.store.estimate_tokens`](API-Reference-parrot.knowledge.wiki.store).

## Attribute `logger`

## Alias `rank_by_cosine`

Re-exported from [`parrot.knowledge.wiki.store.rank_by_cosine`](API-Reference-parrot.knowledge.wiki.store).

## Alias `sym_concept_id`

Re-exported from [`parrot.knowledge.wiki.symbols.sym_concept_id`](API-Reference-parrot.knowledge.wiki.symbols).
