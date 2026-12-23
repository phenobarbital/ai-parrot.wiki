# parrot.knowledge.wiki.structural.service

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/structural/service.py)

``StructuralService`` — symbol lookup, code outline, blast radius.

The only component in the FEAT-498 structural plane that reads the
working tree: :meth:`StructuralService._ensure_fresh` hashes candidate
files, compares against the persisted ``content_hash`` (TASK-2747/2748),
and re-scans stale ones through the exact same code path as
``wikitoolkit upsert --changed`` (:func:`parrot.knowledge.wiki.cli._ingest_files`).
Everything else in this feature is a pure function over already-persisted
facts.

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Class `BlastRadiusOutput`

Result of :meth:`StructuralService.blast_radius`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `SymbolHit \| None` | `None` |  |
| `impacted` | `list[ImpactedSymbol]` |  |  |
| `files` | `list[str]` |  |  |
| `truncated` | `bool` | `False` |  |

## Class `CodeOutlineOutput`

Result of :meth:`StructuralService.outline`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `str` |  |  |
| `language` | `str` | `''` |  |
| `symbols` | `list[SymbolHit]` |  |  |
| `source` | `str \| None` | `None` |  |
| `truncated` | `bool` | `False` |  |

## Alias `DEFAULT_EXCLUDE_DIRS`

Re-exported from [`parrot.knowledge.wiki.repo_scan.DEFAULT_EXCLUDE_DIRS`](API-Reference-parrot.knowledge.wiki.repo_scan).

## Alias `FederatedWikiStore`

Re-exported from [`parrot.knowledge.wiki.federation.FederatedWikiStore`](API-Reference-parrot.knowledge.wiki.federation).

## Class `ImpactedSymbol`

One node reached while walking :meth:`StructuralService.blast_radius`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `symbol` | `SymbolHit` |  |  |
| `via` | `str` |  |  |
| `distance` | `int` |  |  |
| `provenance` | `str` |  |  |

## Class `StructuralService`

Read-only queries over the persisted symbol plane, with read-repair.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  | The local wiki retrieval-plane backend. |
| `root` | `Path` |  | Repository root the store's symbols/pages describe. |
| `config` | `WikiProjectConfig` |  | Effective project configuration (storage path, include/ exclude filters) — used only by :meth:`_ensure_fresh`. |
| `read_repair` | `bool` | `True` | When ``False`` the service is rootless: :meth:`_ensure_fresh` never touches the working tree or the store and source excerpts are never read (foreign namespaces, remote store-only servers). |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `read_repair` | `bool` | Whether this service may repair the structural plane while reading. |

### Method `StructuralService.lookup`

Find symbols by exact qualname, exact name, then lexical search.

`lookup(query: str, *, kind: SymbolKind | None = None, language: str | None = None, path_prefix: str | None = None, limit: int = 20) -> SymbolLookupOutput`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Symbol name or qualname to look up. |
| `kind` | `SymbolKind \| None` | `None` | Optional exact :class:`SymbolKind` filter. |
| `language` | `str \| None` | `None` | Optional exact scanner-name filter. |
| `path_prefix` | `str \| None` | `None` | Optional ``rel_path`` prefix filter. |
| `limit` | `int` | `20` | Maximum results. |

Returns: `SymbolLookupOutput` — Ranked hits (exact qualname > exact name > lexical match), refreshed via read-repair on the hit files first.

### Method `StructuralService.outline`

Symbol outline of one file (or the file owning a ``sym:`` id).

`outline(target: str, *, depth: int = 2, include_source: bool = False) -> CodeOutlineOutput`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `str` |  | A ``file:<rel>`` id, a ``sym:<rel>#<qualname>`` id, or a bare relative path. |
| `depth` | `int` | `2` | Maximum symbol nesting depth included. |
| `include_source` | `bool` | `False` | When ``True`` and ``target`` is a ``sym:`` id, include a capped (4 000 char) source excerpt. |

Returns: `CodeOutlineOutput` — The file's symbols (depth-filtered), refreshed via read-repair first. An out-of-root or excluded ``target`` yields an empty, unrepaired result rather than raising.

### Method `StructuralService.blast_radius`

Symbols that transitively depend on ``symbol`` (reverse BFS).

`blast_radius(symbol: str, *, relations: list[str] | None = None, depth: int = 2, include_inferred: bool = True, include_tests: bool = True) -> BlastRadiusOutput`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `symbol` | `str` |  | A ``sym:`` id or an exact qualname. |
| `relations` | `list[str] \| None` | `None` | Edge relations to follow (default: ``calls``, ``extends``, ``implements``, ``uses``). |
| `depth` | `int` | `2` | Maximum BFS depth. |
| `include_inferred` | `bool` | `True` | Whether to follow ``provenance="inferred"`` edges (globally-unique-name resolutions). |
| `include_tests` | `bool` | `True` | Whether to include symbols under a ``tests/`` path prefix/segment. |

Returns: `BlastRadiusOutput` — The root symbol, every impacted symbol reached, the sorted unique set of their files, and whether the node cap (:data:`_BLAST_RADIUS_NODE_CAP`) was hit.

## Class `SymbolHit`

One symbol result row (lookup / outline / blast radius).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `symbol_id` | `str` |  |  |
| `rel_path` | `str` |  |  |
| `qualname` | `str` |  |  |
| `kind` | `SymbolKind` |  |  |
| `signature` | `str` | `''` |  |
| `doc` | `str` | `''` |  |
| `start_line` | `int` |  |  |
| `end_line` | `int` |  |  |
| `exported` | `bool` | `False` |  |
| `score` | `float` | `0.0` |  |
| `stale` | `bool` | `False` |  |
| `namespace` | `str \| None` | `None` |  |

## Alias `SymbolKind`

Re-exported from [`parrot.knowledge.wiki.symbols.SymbolKind`](API-Reference-parrot.knowledge.wiki.symbols).

## Class `SymbolLookupOutput`

Result of :meth:`StructuralService.lookup`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `hits` | `list[SymbolHit]` |  |  |
| `total` | `int` | `0` |  |
| `repaired_files` | `list[str]` |  |  |

## Alias `SymbolRecord`

Re-exported from [`parrot.knowledge.wiki.symbols.SymbolRecord`](API-Reference-parrot.knowledge.wiki.symbols).

## Alias `WikiProjectConfig`

Re-exported from [`parrot.knowledge.wiki.project.WikiProjectConfig`](API-Reference-parrot.knowledge.wiki.project).

## Alias `file_concept_id`

Re-exported from [`parrot.knowledge.wiki.repo_scan.file_concept_id`](API-Reference-parrot.knowledge.wiki.repo_scan).

## Attribute `logger`

## Alias `parse_sym_id`

Re-exported from [`parrot.knowledge.wiki.symbols.parse_sym_id`](API-Reference-parrot.knowledge.wiki.symbols).

## Alias `qualify_id`

Re-exported from [`parrot.knowledge.wiki.context.qualify_id`](API-Reference-parrot.knowledge.wiki.context).

## Alias `scan_repository`

Re-exported from [`parrot.knowledge.wiki.repo_scan.scan_repository`](API-Reference-parrot.knowledge.wiki.repo_scan).

## Alias `split_namespaced_id`

Re-exported from [`parrot.knowledge.wiki.context.split_namespaced_id`](API-Reference-parrot.knowledge.wiki.context).

## Alias `sym_concept_id`

Re-exported from [`parrot.knowledge.wiki.symbols.sym_concept_id`](API-Reference-parrot.knowledge.wiki.symbols).

## Alias `symbol_from_page`

Re-exported from [`parrot.knowledge.wiki.symbols.symbol_from_page`](API-Reference-parrot.knowledge.wiki.symbols).

## Alias `wiki_write_lock`

Re-exported from [`parrot.knowledge.wiki.project.wiki_write_lock`](API-Reference-parrot.knowledge.wiki.project).
