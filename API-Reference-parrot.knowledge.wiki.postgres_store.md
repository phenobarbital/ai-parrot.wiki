# parrot.knowledge.wiki.postgres_store

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/postgres_store.py)

PostgresWikiStore — Postgres-backed retrieval plane for the LLM Wiki (FEAT-520 Module 5).

Fourth :class:`~parrot.knowledge.wiki.store.BaseWikiStore` backend
(alongside :class:`SQLiteWikiStore`, :class:`InMemoryWikiStore`,
:class:`ArangoDBWikiStore`), and the SECOND contract implemented over the
SAME ``graphindex.*`` schema as :class:`~parrot.knowledge.graphindex.
persist_postgres.PostgresPersistence` (spec U1 — one shared bitemporal
plane serves both the graph and wiki contracts).

Column mapping (spec §2 "The U1 mapping" is normative):

- ``nodes.concept_id`` — page identity (stable). ``nodes.namespace`` is
  used here as the wiki-instance scope (``wiki_name``): the shared schema
  can host multiple wikis, so every read in this store filters on
  ``namespace = wiki_name`` to keep them from bleeding into each other —
  this is a design decision this task had to make (the spec's mapping
  table calls ``namespace`` "domain/tenant" but does not fix its value
  per plane).
- ``nodes.node_id`` — the wiki's VOLATILE node id (secondary lookup only,
  never the primary key).
- ``node_versions.body`` — full markdown body IN THE DB (the wiki
  contract, unlike the graph plane's ``body_ref`` file pointer, which
  this store never sets).
- ``node_versions.origin``/``asserted_by``/``updated_at`` — wiki-only
  columns; ``provenance`` is left at its schema default (``'extracted'``)
  and never written here (U1 mapping rule 3 — provenance is graph-plane
  vocabulary, origin is wiki-plane vocabulary; neither plane writes the
  other's column). ``updated_at`` is caller-preserving (FEAT-461): a
  supplied ISO-8601 string is parsed and stored VERBATIM; ``None`` stamps
  ``now()``.

Writes are close-and-insert (never ``UPDATE`` content), the same
append-only discipline as the graph plane — even though ``SQLiteWikiStore``
itself has no temporal model, this backend's schema is shared and its
invariants (the EXCLUDE constraint) apply uniformly.

Two known, documented gaps versus the SQLite reference, both stemming from
the shared schema NOT modeling a wiki ``sources`` registry table (out of
this task's file scope — ``pg_schema.py`` DDL is TASK-2764's, already
closed per spec): :meth:`orphan_sources` always returns ``[]`` (there is
no registry to check "produced no pages" against), and :meth:`dump_edges`
is not namespace-scoped (``graphindex.edges`` has no ``namespace`` column
— same limitation the graph plane lives with).

FEAT-520 Module 6 (TASK-2769) upgrades :meth:`search_vector` from the
TASK-2768 interim (brute-force :func:`~parrot.knowledge.wiki.store.
rank_by_cosine`) to a native pgvector KNN query (``<=>`` cosine distance,
joined to CURRENT versions only), and adds a dimension guard to both
:meth:`upsert_embedding` and :meth:`search_vector`.

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Class `PostgresWikiStore`

Postgres-backed wiki retrieval plane over the shared ``graphindex.*`` schema.

Server-hosted like :class:`ArangoDBWikiStore` — the constructor takes
a DSN, not a ``storage_dir``. Connection/schema setup is lazy (see
:meth:`_ensure_pool`), mirroring ``PostgresPersistence``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `Optional[str]` | `None` | asyncpg-compatible DSN. Defaults to ``pg_schema.GRAPHINDEX_PG_DSN`` when not given via :func:`~parrot.knowledge.wiki.store.create_wiki_store`. |
| `wiki_name` | `str` | `''` | This wiki's namespace scope within the shared schema. |
| `schema` | `str` | `'graphindex'` | The Postgres schema name housing the GraphIndex tables. |
| `pool` | `Optional[asyncpg.Pool]` | `None` | An existing asyncpg pool to reuse instead of creating one. KNOWN LIMITATION (code-review finding): unlike a pool built by ``create_pg_pool``, an externally-supplied pool does NOT get the pgvector codec registered automatically — callers passing ``pool=`` must register it themselves (``pgvector.asyncpg. register_vector``) on that pool's own ``init`` callback, or embedding reads/writes through this instance will fail. |

### Method `PostgresWikiStore.close`

Close the pool if this instance created it.

`close() -> None`

### Method `PostgresWikiStore.get_meta`

Read one plane metadata value (FEAT-609 Q2).

`get_meta(key: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |

Returns: `str | None`

### Method `PostgresWikiStore.set_meta`

Upsert one plane metadata value (FEAT-609 Q2).

`set_meta(key: str, value: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |
| `value` | `str` |  |  |

### Method `PostgresWikiStore.upsert_pages`

Insert or update wiki pages (close-and-insert per U1 mapping).

`upsert_pages(pages: list[WikiPageRecord]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pages` | `list[WikiPageRecord]` |  | Page records to write. |

Returns: `int` — Number of pages written.

### Method `PostgresWikiStore.compare_and_swap_page`

Conditionally write one page against its open version row's hash.

See :meth:`BaseWikiStore.compare_and_swap_page` for the contract.
The compare and the close-and-insert share one transaction. ``FOR
UPDATE OF v`` alone only locks an *existing* ``node_versions`` row,
so it cannot serialize two concurrent insert-only CAS calls racing
on a page that is genuinely absent for both: the ``nodes`` table's
own ``ON CONFLICT`` upsert would still order their writes, but only
*after* both already read the (then-correct, now-stale) "absent"
precondition. A transaction-scoped advisory lock keyed on
``concept_id``, taken before the precondition read, forces the
second concurrent caller to block until the first's whole
transaction commits, so its own precondition read then correctly
observes the row the first caller just wrote.

`compare_and_swap_page(page: WikiPageRecord, expected_content_hash: Optional[str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `page` | `WikiPageRecord` |  |  |
| `expected_content_hash` | `Optional[str]` |  |  |

Returns: `bool`

### Method `PostgresWikiStore.add_edges`

Insert typed wiki edges (close-and-insert on provenance change).

`add_edges(edges: list[tuple]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `edges` | `list[tuple]` |  | ``(src, dst, rel)`` or ``(src, dst, rel, provenance)`` tuples; ``rel`` is an open string. Missing provenance defaults to ``'extracted'`` (SQLite parity). |

Returns: `int` — Number of edges written.

### Method `PostgresWikiStore.replace_source_slice`

Atomically replace all pages/edges derived from one source.

Closes existing version rows scoped by ``source_id`` WITHIN THIS
STORE'S NAMESPACE (joins through ``nodes`` and filters
``namespace = wiki_name`` — a shared schema can host multiple
wikis that happen to reuse the same ``source_id``; one wiki must
never close another wiki's pages), closes edges touching them,
clears stale native ``symbols`` rows for the same source (a
source that removes/renames symbols on re-scan must not leave
`find_symbols`/`search_symbols_fts` returning gone declarations),
then upserts the replacement slice — incoming edges from OTHER
sources whose target survives (same ``concept_id`` re-inserted)
are preserved, matching ``SQLiteWikiStore.replace_source_slice``.

`replace_source_slice(source_id: str, pages: list[WikiPageRecord], edges: Optional[list[tuple[str, str, str]]] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_id` | `str` |  | Source whose derived pages are being replaced. |
| `pages` | `list[WikiPageRecord]` |  | Replacement page records. |
| `edges` | `Optional[list[tuple[str, str, str]]]` | `None` | Optional replacement ``(src, dst, rel)`` edges. |

Returns: `dict[str, Any]` — ``{"pages_deleted": N, "pages_written": M, "edges_written": K}``

### Method `PostgresWikiStore.delete_page`

Close a page's current version and its current edges (tombstone-by-range).

Never physically deletes — the append-only invariant applies
schema-wide, so "delete" closes the ``validity`` range instead of
removing rows (history stays intact for TASK-2767 temporal reads).

`delete_page(concept_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  | Page identity to close. |

Returns: `bool` — ``True`` when an open version row was actually closed.

### Method `PostgresWikiStore.upsert_embedding`

Store (or replace) the embedding vector for a page's current version.

`upsert_embedding(concept_id: str, vector: list[float], model: str = '') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  | Page the vector belongs to. |
| `vector` | `list[float]` |  | Embedding as a list of floats. |
| `model` | `str` | `''` | Identifier of the embedding model used. |

Raises:

- `ValueError` — When ``len(vector)`` does not match
``GRAPHINDEX_EMBEDDING_DIM``.

### Method `PostgresWikiStore.get_page`

Fetch a single page by ``concept_id`` (falls back to ``node_id``).

`get_page(concept_id: str, include_body: bool = True) -> Optional[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  | Stable page identity — a volatile ``node_id`` is also accepted, matching the SQLite fallback lookup. |
| `include_body` | `bool` | `True` | When ``False`` the body column is omitted. |

Returns: `Optional[dict[str, Any]]` — The CURRENT version's page dict, or ``None`` when not found.

### Method `PostgresWikiStore.list_pages`

List CURRENT-version page stubs (no bodies), optionally filtered.

`list_pages(category: Optional[str] = None, limit: int = 100, origin: Optional[list[str]] = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `category` | `Optional[str]` | `None` | Exact category pre-filter. |
| `limit` | `int` | `100` | Maximum rows returned. |
| `origin` | `Optional[list[str]]` | `None` | Optional origin filter, e.g. ``["memory", "authored"]``. |

Returns: `list[dict[str, Any]]` — Stub dicts ordered by ``updated_at`` (newest first), scoped to this store's ``wiki_name`` namespace.

### Method `PostgresWikiStore.search_fts`

Lexical search over title/summary/body via the shared ``fts`` column.

`search_fts(query: str, category: Optional[str] = None, limit: int = 10) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Free-form natural-language query. |
| `category` | `Optional[str]` | `None` | Optional exact category pre-filter. When ``None``, ``"archive"``-category pages are excluded (FEAT-402 parity). |
| `limit` | `int` | `10` | Maximum results. |

Returns: `list[dict[str, Any]]` — Stub dicts with a ``score`` key (``ts_rank_cd``, higher is better), scoped to this store's namespace.

### Method `PostgresWikiStore.search_vector`

Cosine-similarity KNN search over stored page embeddings (pgvector).

Native ``<=>`` (cosine distance) ANN operator, joined to CURRENT
versions only (spec D3) — the KNN leg TASK-2769 lands, superseding
the brute-force :func:`~parrot.knowledge.wiki.store.rank_by_cosine`
path TASK-2768 shipped as an interim.

`search_vector(embedding: list[float], limit: int = 10) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `embedding` | `list[float]` |  | Query vector. |
| `limit` | `int` | `10` | Maximum results. |

Returns: `list[dict[str, Any]]` — Stub dicts with a ``score`` key in [-1, 1] (``1 - cosine distance``, matching :func:`rank_by_cosine`'s scale), nearest-first.

Raises:

- `ValueError` — When ``len(embedding)`` does not match
``GRAPHINDEX_EMBEDDING_DIM``.

### Method `PostgresWikiStore.neighbors`

Return edge-adjacent pages/targets of a concept.

`neighbors(concept_id: str, rel: Optional[str] = None, direction: str = 'both') -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  | Seed page identity. |
| `rel` | `Optional[str]` | `None` | Optional exact relation filter. |
| `direction` | `str` | `'both'` | ``"out"``, ``"in"``, or ``"both"``. |

Returns: `list[dict[str, Any]]` — Dicts with ``concept_id``, ``rel``, ``provenance``, ``direction`` and — when the target is a known CURRENT page — its ``title``/``category``/``summary``/``token_count`` stub.

### Method `PostgresWikiStore.dump_pages`

Return every CURRENT page row WITH bodies (bulk export path).

`dump_pages() -> list[dict[str, Any]]`

Returns: `list[dict[str, Any]]` — Full page dicts ordered by ``concept_id``, scoped to this store's namespace.

### Method `PostgresWikiStore.dump_edges`

Return every CURRENT edge row (bulk export path).

Not namespace-scoped — ``graphindex.edges`` has no ``namespace``
column (same limitation the graph plane lives with).

`dump_edges() -> list[dict[str, Any]]`

Returns: `list[dict[str, Any]]`

### Method `PostgresWikiStore.stats`

Aggregate counters for this wiki's namespace.

`stats() -> dict[str, Any]`

Returns: `dict[str, Any]` — ``{"pages": N, "edges": M, "sources": S, "embeddings": E, "symbols": 0, "total_tokens": T, "categories": {...}}`` (``symbols`` is always 0 until TASK-2772).

### Method `PostgresWikiStore.orphan_sources`

Always ``[]`` — the shared schema has no ``sources`` registry table.

See the module docstring for why: without a registry there is no
"produced no pages" set to compute against.

`orphan_sources() -> list[str]`

Returns: `list[str]`

### Method `PostgresWikiStore.broken_edges`

CURRENT edges whose destination is not a CURRENT page.

`broken_edges() -> list[dict[str, Any]]`

Returns: `list[dict[str, Any]]`

### Method `PostgresWikiStore.missing_bodies`

CURRENT pages (in this namespace) with an empty body.

`missing_bodies() -> list[str]`

Returns: `list[str]`

### Method `PostgresWikiStore.page_hashes`

Batch look-up of ``content_hash`` for the given ids (override for efficiency).

`page_hashes(concept_ids: list[str]) -> dict[str, Optional[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_ids` | `list[str]` |  | Page ids to look up. |

Returns: `dict[str, Optional[str]]` — ``{concept_id: content_hash_or_None}`` for every requested id.

### Method `PostgresWikiStore.upsert_symbols`

Insert or update rows in the native ``symbols`` table + FTS/trigram columns.

`upsert_symbols(symbols: list[SymbolRecord], source_id: Optional[str] = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `symbols` | `list[SymbolRecord]` |  | Symbol records to persist. |
| `source_id` | `Optional[str]` | `None` | Originating source id, stamped on every row. |

Returns: `int` — Number of symbols written.

### Method `PostgresWikiStore.symbols_for`

List every symbol row extracted from one file, ordered by ``start_line``.

`symbols_for(rel_path: str) -> list[SymbolRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rel_path` | `str` |  | POSIX path relative to the repository root. |

Returns: `list[SymbolRecord]` — class:`SymbolRecord` list.

### Method `PostgresWikiStore.find_symbols`

Find symbols in the native ``symbols`` table by filter.

`find_symbols(name: Optional[str] = None, qualname_prefix: Optional[str] = None, kind: Optional[str] = None, language: Optional[str] = None, path_prefix: Optional[str] = None, limit: int = 50) -> list[SymbolRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `Optional[str]` | `None` | Exact local-name filter. |
| `qualname_prefix` | `Optional[str]` | `None` | Qualname must start with this prefix. |
| `kind` | `Optional[str]` | `None` | Exact :class:`SymbolKind` value filter. |
| `language` | `Optional[str]` | `None` | Exact scanner-name filter. |
| `path_prefix` | `Optional[str]` | `None` | ``rel_path`` must start with this prefix. |
| `limit` | `int` | `50` | Maximum results. |

Returns: `list[SymbolRecord]` — Matching symbol records, ordered by ``rel_path``, ``qualname`` (SQLite-sibling parity).

### Method `PostgresWikiStore.search_symbols_fts`

Lexical + trigram search over symbols (D7: ``simple`` regconfig, never stemmed).

Combines a word-level ``simple``-regconfig ``tsvector`` match with
``pg_trgm`` similarity on ``name``/``qualname`` — identifier
fragments (e.g. partial camelCase/snake_case matches) are findable
without any language-stemming artifacts.

`search_symbols_fts(query: str, limit: int = 20) -> list[SymbolRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Free-form query text. |
| `limit` | `int` | `20` | Maximum results. |

Returns: `list[SymbolRecord]` — Symbol records ranked by the best of the two signals.

## Alias `SymbolKind`

Re-exported from [`parrot.knowledge.wiki.symbols.SymbolKind`](API-Reference-parrot.knowledge.wiki.symbols).

## Alias `SymbolRecord`

Re-exported from [`parrot.knowledge.wiki.symbols.SymbolRecord`](API-Reference-parrot.knowledge.wiki.symbols).

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Alias `create_pg_pool`

Re-exported from [`parrot.knowledge.graphindex.pg_schema.create_pg_pool`](API-Reference-parrot.knowledge.graphindex.pg_schema).

## Alias `ensure_schema`

Re-exported from [`parrot.knowledge.graphindex.pg_schema.ensure_schema`](API-Reference-parrot.knowledge.graphindex.pg_schema).

## Alias `estimate_tokens`

Re-exported from [`parrot.knowledge.wiki.store.estimate_tokens`](API-Reference-parrot.knowledge.wiki.store).

## Attribute `logger`

## Alias `resolve_regconfig`

Re-exported from [`parrot.knowledge.graphindex.pg_schema.resolve_regconfig`](API-Reference-parrot.knowledge.graphindex.pg_schema).

## Alias `sym_concept_id`

Re-exported from [`parrot.knowledge.wiki.symbols.sym_concept_id`](API-Reference-parrot.knowledge.wiki.symbols).

## Alias `validate_embedding_dim`

Re-exported from [`parrot.knowledge.graphindex.pg_schema.validate_embedding_dim`](API-Reference-parrot.knowledge.graphindex.pg_schema).
