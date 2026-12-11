# parrot.knowledge.wiki.file_store

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/wiki/file_store.py)

In-memory wiki retrieval plane persisted as an OKF markdown bundle.

The SQLite-free backend (``WikiConfig.storage_backend = "memory"``):
all retrieval runs against RAM indexes — page dicts, a node-id map, a
hierarchical concept-id prefix tree, in/out edge adjacency, TF-IDF term
postings, and an embeddings map — while durability comes from a plain
**directory of OKF v0.1 markdown files**::

    {storage_dir}/pages/
    ├── index.md                  # auto-generated catalog
    ├── .embeddings.json          # vector sidecar (machine-only)
    ├── summaries/<id>.md         # YAML frontmatter + body
    ├── entities/<id>.md
    └── <category-plural>/<id>.md

The directory is therefore a valid, browsable OKF bundle at all times:
frontmatter carries the OKF fields (``type``, ``title``, ``id``,
``tags``, ``timestamp``, ``summary``, ``relates_to``) plus the wiki's
machine fields (``node_id``, ``source_id``, ``token_count``) — OKF
consumers tolerate unknown keys.

Loading walks the bundle once (lazily, on first use) and rebuilds every
index; queries never re-read files.  Mutations rewrite only the
affected page files plus ``index.md``.

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Class `InMemoryWikiStore`

RAM-indexed wiki store persisted as an OKF markdown directory.

Example::

    store = InMemoryWikiStore(storage_dir / "pages", wiki_name="my-wiki")
    await store.upsert_pages([WikiPageRecord(concept_id="intro", ...)])
    hits = await store.search_fts("neural networks", limit=5)

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bundle_dir` | `str \| Path` |  | Root of the OKF bundle (typically ``{storage_dir}/pages`` — created automatically). |
| `wiki_name` | `str` | `''` | Wiki name used in the bundle ``index.md`` header. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `supports_attrs` | `bool` |  |
| `bundle_dir` | `Path` | Root directory of the OKF bundle. |

### Method `InMemoryWikiStore.upsert_pages`

Insert or update wiki pages (RAM indexes + bundle files).

`upsert_pages(pages: list[WikiPageRecord]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pages` | `list[WikiPageRecord]` |  |  |

Returns: `int`

### Method `InMemoryWikiStore.compare_and_swap_page`

Conditionally write one page against the bundle file's current hash.

See :meth:`BaseWikiStore.compare_and_swap_page` for the contract.
The precondition is evaluated against the **persisted file**, not the
RAM snapshot, so a peer process's write is never silently clobbered.

`compare_and_swap_page(page: WikiPageRecord, expected_content_hash: str | None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `page` | `WikiPageRecord` |  |  |
| `expected_content_hash` | `str \| None` |  |  |

Returns: `bool`

### Method `InMemoryWikiStore.add_edges`

Insert typed edges and re-persist affected source pages.

Accepts ``(src, dst, rel)`` and ``(src, dst, rel, provenance)``
tuples; the in-memory index keeps only the typed triple.

`add_edges(edges: list[tuple]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `edges` | `list[tuple]` |  |  |

Returns: `int`

### Method `InMemoryWikiStore.replace_source_slice`

Atomically replace all pages/edges derived from one source.

Incoming edges from other sources are preserved when the
replacement re-inserts the same stable ``concept_id`` (matching
the SQLite backend's contract).

`replace_source_slice(source_id: str, pages: list[WikiPageRecord], edges: list[tuple[str, str, str]] | None = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_id` | `str` |  |  |
| `pages` | `list[WikiPageRecord]` |  |  |
| `edges` | `list[tuple[str, str, str]] \| None` | `None` |  |

Returns: `dict[str, Any]`

### Method `InMemoryWikiStore.delete_page`

Delete a page: RAM indexes, edges, embedding, bundle file.

`delete_page(concept_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  |  |

Returns: `bool`

### Method `InMemoryWikiStore.upsert_embedding`

Store (or replace) the embedding vector for a page.

`upsert_embedding(concept_id: str, vector: list[float], model: str = '') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  |  |
| `vector` | `list[float]` |  |  |
| `model` | `str` | `''` |  |

### Method `InMemoryWikiStore.get_attrs`

Return a defensive copy of attrs for an existing page.

`get_attrs(concept_id: str) -> dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  | Page identity to look up. |

Returns: `dict[str, str]` — Stored attribute mapping, or an empty mapping for an unknown page.

### Method `InMemoryWikiStore.list_by_attrs`

List attr-bearing page stubs matching AND/IN/date predicates.

`list_by_attrs(filters: Mapping[str, str | Sequence[str]], *, date_key: str | None = None, since: str | None = None, until: str | None = None, limit: int = 200) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `filters` | `Mapping[str, str \| Sequence[str]]` |  | Attribute keys and expected values. Keys are ANDed and sequences are matched with IN semantics. |
| `date_key` | `str \| None` | `None` | Attribute key used for inclusive date bounds. |
| `since` | `str \| None` | `None` | Inclusive lower ISO-date bound. |
| `until` | `str \| None` | `None` | Inclusive upper ISO-date bound. |
| `limit` | `int` | `200` | Maximum rows, ordered newest first. |

Returns: `list[dict[str, Any]]` — Matching stubs with defensive attrs mappings and no bodies.

Raises:

- `ValueError` — If a date bound is supplied without ``date_key``.

### Method `InMemoryWikiStore.upsert_attrs`

Persist attrs for an existing page and rewrite its bundle file.

`upsert_attrs(concept_id: str, attrs: Mapping[str, str], *, replace: bool = True) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  | Existing page identity. |
| `attrs` | `Mapping[str, str]` |  | Attribute mapping to merge or replace. |
| `replace` | `bool` | `True` | Whether to replace the full attrs mapping. |

Returns: `int` — Number of supplied attrs written, or zero for an unknown page.

### Method `InMemoryWikiStore.get_page`

Fetch a page by ``concept_id`` (falls back to ``node_id``).

`get_page(concept_id: str, include_body: bool = True) -> dict[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  |  |
| `include_body` | `bool` | `True` |  |

Returns: `dict[str, Any] | None`

### Method `InMemoryWikiStore.list_pages`

List page stubs, optionally filtered by category/origin.

`list_pages(category: str | None = None, limit: int = 100, origin: list[str] | None = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `category` | `str \| None` | `None` |  |
| `limit` | `int` | `100` |  |
| `origin` | `list[str] \| None` | `None` |  |

Returns: `list[dict[str, Any]]`

### Method `InMemoryWikiStore.search_fts`

TF-IDF lexical search over title/summary/body postings.

Raw (unnormalised) scores — callers normalise per group, same
contract as the SQLite backend's ``-bm25`` scores.

`search_fts(query: str, category: str | None = None, limit: int = 10) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `category` | `str \| None` | `None` |  |
| `limit` | `int` | `10` |  |

Returns: `list[dict[str, Any]]`

### Method `InMemoryWikiStore.search_vector`

Cosine-similarity search over the embeddings map.

`search_vector(embedding: list[float], limit: int = 10) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `embedding` | `list[float]` |  |  |
| `limit` | `int` | `10` |  |

Returns: `list[dict[str, Any]]`

### Method `InMemoryWikiStore.neighbors`

Return edge-adjacent pages/targets of a concept.

`neighbors(concept_id: str, rel: str | None = None, direction: str = 'both') -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  |  |
| `rel` | `str \| None` | `None` |  |
| `direction` | `str` | `'both'` |  |

Returns: `list[dict[str, Any]]`

### Method `InMemoryWikiStore.dump_pages`

Return every page row WITH bodies (bulk export path).

`dump_pages() -> list[dict[str, Any]]`

Returns: `list[dict[str, Any]]`

### Method `InMemoryWikiStore.dump_edges`

Return every edge row (bulk export path).

`dump_edges() -> list[dict[str, Any]]`

Returns: `list[dict[str, Any]]`

### Method `InMemoryWikiStore.stats`

Aggregate counters for the wiki.

`stats() -> dict[str, Any]`

Returns: `dict[str, Any]`

### Method `InMemoryWikiStore.get_meta`

Read one metadata value persisted next to the bundle.

`get_meta(key: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |

Returns: `str | None`

### Method `InMemoryWikiStore.set_meta`

Persist one metadata value next to the bundle (atomic replace).

`set_meta(key: str, value: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |
| `value` | `str` |  |  |

### Method `InMemoryWikiStore.orphan_sources`

Sources (from the JSON manifest) that produced no pages.

`orphan_sources() -> list[str]`

Returns: `list[str]`

### Method `InMemoryWikiStore.broken_edges`

Edges whose destination is neither a page nor a source.

`broken_edges() -> list[dict[str, Any]]`

Returns: `list[dict[str, Any]]`

### Method `InMemoryWikiStore.missing_bodies`

Pages with an empty body.

`missing_bodies() -> list[str]`

Returns: `list[str]`

## Alias `OKF_TYPE_TO_CATEGORY`

Re-exported from [`parrot.knowledge.wiki.export.OKF_TYPE_TO_CATEGORY`](API-Reference-parrot.knowledge.wiki.export).

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Alias `category_dir`

Re-exported from [`parrot.knowledge.wiki.export.category_dir`](API-Reference-parrot.knowledge.wiki.export).

## Alias `estimate_tokens`

Re-exported from [`parrot.knowledge.wiki.store.estimate_tokens`](API-Reference-parrot.knowledge.wiki.store).

## Alias `flatten_concept_id_for_filename`

Re-exported from [`parrot.knowledge.okf.utils.flatten_concept_id_for_filename`](API-Reference-parrot.knowledge.okf.utils).

## Alias `generate_index`

Re-exported from [`parrot.knowledge.wiki.export.generate_index`](API-Reference-parrot.knowledge.wiki.export).

## Attribute `logger`

## Alias `page_frontmatter`

Re-exported from [`parrot.knowledge.wiki.export.page_frontmatter`](API-Reference-parrot.knowledge.wiki.export).

## Alias `rank_by_cosine`

Re-exported from [`parrot.knowledge.wiki.store.rank_by_cosine`](API-Reference-parrot.knowledge.wiki.store).
