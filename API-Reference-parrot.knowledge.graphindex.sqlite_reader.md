# parrot.knowledge.graphindex.sqlite_reader

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/graphindex/sqlite_reader.py)

SQLiteGraphReader — read side of the SQLite GraphIndex artefact (FEAT-240).

HOT: graph topology loaded into an in-memory rustworkx ``PyDiGraph`` for
instant, deterministic navigation after a single ``await reader.load()``
call.  All HOT navigation methods (``list_models``, ``children``,
``who_extends``, ``find_model``) are synchronous and O(degree) once loaded.

COLD: source bodies resolved on demand from disk via line spans stamped in
``domain_tags``, bounded by a configurable LRU cache.  Lexical search runs
over FTS5/BM25 through the open ``aiosqlite`` connection.

No embeddings or semantic similarity are involved in this component.

## Class `SQLiteGraphReader`

Read-only navigator over a per-tenant SQLite GraphIndex artefact.

Call ``await reader.load()`` once before using any navigation or search
method.  The HOT navigation methods are synchronous (pure in-memory graph
traversal) while COLD methods (``search_symbols``, ``get_source``) are
async because they touch SQLite or the filesystem.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `db_path` | `Path` |  | Path to the ``<tenant_id>.db`` artefact produced by ``SQLitePersistence``. |
| `repo_root` | `Optional[Path]` | `None` | Root directory to resolve ``source_uri`` paths for ``get_source``.  When ``None``, ``get_source`` falls back to returning the node's stored ``summary``. |
| `body_cache_size` | `int` | `256` | Maximum entries in the COLD source-body LRU cache. Older entries are evicted when the cache is full. |

### Method `SQLiteGraphReader.load`

Load topology (nodes + edges) into the in-memory rustworkx graph.

Opens the SQLite database in read-only mode.  Idempotent: subsequent
calls return immediately if already loaded.

`load() -> None`

Raises:

- `aiosqlite.OperationalError` — If the database file does not exist or
cannot be opened.

### Method `SQLiteGraphReader.close`

Close the underlying aiosqlite connection.

Safe to call multiple times.

`close() -> None`

### Method `SQLiteGraphReader.get_node`

Return the payload dict for a node by its ``node_id``.

`get_node(node_id: str) -> Optional[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  | The unique node identifier. |

Returns: `Optional[dict]` — Payload dict, or ``None`` if not found.

### Method `SQLiteGraphReader.list_models`

Return sorted list of canonical Odoo model names.

`list_models() -> list[str]`

Returns: `list[str]` — Sorted list of model technical names (e.g. ``["res.partner", ...]``).

Raises:

- `RuntimeError` — When called before ``load()``.

### Method `SQLiteGraphReader.children`

Return CONTAINS children of a node, optionally filtered by symbol_type.

Traverses ``out_edges`` of the given node and returns payloads of nodes
reachable via ``kind == "contains"`` edges.

`children(node_id: str, *, symbol_type: Optional[str] = None) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  | Source node id. |
| `symbol_type` | `Optional[str]` | `None` | When provided, only children whose ``domain_tags["symbol_type"]`` matches are returned. |

Returns: `list[dict]` — List of child payload dicts.

Raises:

- `RuntimeError` — When called before ``load()``.

### Method `SQLiteGraphReader.who_extends`

Return classes whose EXTENDS (and optionally DEFINES) point to the model.

`who_extends(model_name: str, *, include_definers: bool = False) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model_name` | `str` |  | Canonical Odoo model technical name. |
| `include_definers` | `bool` | `False` | When ``True``, also includes classes with a ``DEFINES`` edge to the canonical node. |

Returns: `list[dict]` — List of contributor payload dicts, each augmented with ``"relation"`` (edge kind) and ``"module"`` (top path segment).

Raises:

- `RuntimeError` — When called before ``load()``.

### Method `SQLiteGraphReader.find_model`

Aggregate view: canonical node + all contributors' fields + methods.

Combines ``who_extends(include_definers=True)`` with ``children()``
calls on each contributor to build a unified view of the model.

`find_model(model_name: str) -> Optional[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model_name` | `str` |  | Canonical Odoo model technical name. |

Returns: `Optional[dict]` — ``{"model_name", "canonical_id", "contributors", "fields", "methods"}`` or ``None`` if the model is not found.

Raises:

- `RuntimeError` — When called before ``load()``.

### Method `SQLiteGraphReader.search_symbols`

FTS5/BM25 lexical search over title + summary.

Automatically calls ``load()`` if not yet loaded.  BM25 scores from
SQLite FTS5 are negative; results are returned in ascending score order
(best matches first).

`search_symbols(query: str, *, limit: int = 20) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | FTS5 MATCH expression (e.g. ``"partner"`` or ``"res.partner"``). |
| `limit` | `int` | `20` | Maximum number of results to return. |

Returns: `list[dict]` — List of result dicts with keys ``"node_id"``, ``"kind"``, ``"title"``, ``"source_uri"``, ``"summary"``, ``"score"``, ``"domain_tags"``.

### Method `SQLiteGraphReader.get_source`

Resolve a symbol's source slice from disk (COLD), LRU-cached.

Uses ``domain_tags["lineno"]`` and ``domain_tags["end_lineno"]`` to
read the exact line range from ``repo_root / source_uri``.  Falls back
to the stored ``summary`` when ``repo_root`` is not configured or the
file cannot be read.

`get_source(node_id: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  | The node to resolve source for. |

Returns: `Optional[str]` — Source slice string, or ``None`` if the node is not found and no summary is available.

## Attribute `logger`
