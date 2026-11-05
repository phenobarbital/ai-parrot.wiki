# parrot.knowledge.wiki.repo_scan

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/repo_scan.py)

Deterministic codebase scanner for the LLM Wiki retrieval plane.

Turns a source-code repository into :class:`WikiPageRecord` rows and
typed edges for the machine-first WikiStore plane (FEAT-260) — fully
offline: no LLM, no embeddings, no *required* external parsers.

Page model produced per repository:

- one ``file:<relpath>`` page per scanned source file — title, an
  extracted summary (module docstring / first heading / first line),
  an API outline for files claimed by a registered
  :class:`~parrot.knowledge.wiki.languages.base.LanguageScanner`
  (classes, functions, docstrings — Python via :mod:`ast`; other
  languages via tree-sitter or a stdlib heuristic, FEAT-394), and the
  file content head for lexical (FTS5) search;
- one ``dir:<relpath>`` overview page per directory, whose body lists
  the children with their summaries;
- ``contains`` edges directory → child, and ``references`` edges
  between file pages derived from their import statements, resolved
  per-language via the scanner registry
  (:mod:`parrot.knowledge.wiki.languages`).

Used by the ``wikitoolkit build`` / ``parrot wiki build`` CLI
(:mod:`parrot.knowledge.wiki.cli`) and by the git ``post-commit``
auto-upsert installed by ``parrot claude install``.

## Alias `CODE_SUFFIXES`

Re-exported from [`parrot.knowledge.wiki.file_suffixes.CODE_SUFFIXES`](API-Reference-parrot.knowledge.wiki.file_suffixes).

## Attribute `CONFIG_SUFFIXES`

Type: `frozenset[str]`

## Attribute `DEFAULT_BODY_MAX_CHARS`

## Attribute `DEFAULT_EXCLUDE_DIRS`

Type: `frozenset[str]`

## Attribute `DEFAULT_EXCLUDE_NAMES`

Type: `frozenset[str]`

## Attribute `DEFAULT_MAX_FILE_BYTES`

## Attribute `DEFAULT_SUFFIXES`

Type: `frozenset[str]`

## Alias `DOC_SUFFIXES`

Re-exported from [`parrot.knowledge.wiki.file_suffixes.DOC_SUFFIXES`](API-Reference-parrot.knowledge.wiki.file_suffixes).

## Class `FileSlice`

Everything scanned from a single source file.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `rel_path` | `str` |  | POSIX-style path relative to the repository root. |
| `record` | `WikiPageRecord` |  | The wiki page record for the file (``source_id`` is filled in later by the build pipeline). |
| `imports` | `list[str]` |  | Raw, language-native import specifiers extracted by the file's :class:`~parrot.knowledge.wiki.languages.base.LanguageScanner` (dotted Python modules today; other languages' native import syntax once their plugin lands), used to derive cross-file ``references`` edges. |
| `language` | `str \| None` | `None` | Name of the :class:`LanguageScanner` that produced this slice's outline/imports (e.g. ``"python"``), or ``None`` when no scanner claims the file's suffix (shallow page only). |
| `symbols` | `list[SymbolRecord]` |  | Structural symbol records extracted for this file (FEAT-498), empty when the structural backend did not run. |
| `refs` | `list[SymbolRef]` |  | Unresolved symbol references extracted for this file (FEAT-498), empty when the structural backend did not run. |
| `external_edges` | `list[tuple[str, str, str]]` |  | Cross-plane reference edges (FEAT-532) — ``(src_concept_id, qualified_dst, rel)`` tuples pointing outside this repository's own file graph (e.g. a Luau file referencing the federated Roblox API plane). Deliberately a generic, language-agnostic carrier: empty for every language except where an opt-in enrichment step (e.g. :mod:`parrot.knowledge.wiki.roblox.enrichment`) attaches them. Kept entirely separate from :attr:`imports`/ ``build_import_edges()`` and from :attr:`refs` (the structural symbol resolver) — an external edge is never fed through :meth:`~parrot.knowledge.wiki.languages.base.LanguageScanner.resolve_import` and never wrapped in a local ``file:`` id. |

## Alias `PythonScanner`

Re-exported from [`parrot.knowledge.wiki.languages.python.PythonScanner`](API-Reference-parrot.knowledge.wiki.languages.python).

## Class `RepoScan`

Full result of scanning a repository.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Absolute repository root that was scanned. |
| `files` | `list[FileSlice]` |  | One :class:`FileSlice` per scanned file, sorted by path. |
| `dir_records` | `list[WikiPageRecord]` |  | Directory overview pages (``dir:`` concept ids). |
| `dir_edges` | `list[tuple[str, str, str]]` |  | ``contains`` edges (dir → child dir/file pages). |
| `import_edges` | `list[tuple[str, str, str]]` |  | ``references`` edges between ``file:`` pages. |
| `skipped` | `list[str]` |  | Relative paths skipped (too large / binary / unreadable). |
| `symbol_records` | `list[WikiPageRecord]` |  | ``sym:`` page records derived from every file's symbols (FEAT-498), populated by the ingest pipeline. |
| `symbol_edges` | `list[tuple[str, str, str, str]]` |  | ``(src, dst, rel, provenance)`` edges between symbols (FEAT-498), e.g. ``defines``/``contains``/``calls``. |

## Alias `SCAN_EXCLUDE_DIRS`

Re-exported from [`parrot.knowledge.scan_excludes.SCAN_EXCLUDE_DIRS`](API-Reference-parrot.knowledge.scan_excludes).

## Alias `SymbolRecord`

Re-exported from [`parrot.knowledge.wiki.symbols.SymbolRecord`](API-Reference-parrot.knowledge.wiki.symbols).

## Alias `SymbolRef`

Re-exported from [`parrot.knowledge.wiki.symbols.SymbolRef`](API-Reference-parrot.knowledge.wiki.symbols).

## Class `SymbolResolver`

Resolves :class:`SymbolRef` targets to ``calls``/``extends``/
``implements`` edges, deterministically, in three steps (spec §3
Module 6, §9 "no LLM anywhere in extraction or resolution"):

1. Same file, by qualname or (if unique in-file) bare name.
2. A file reachable from the ref's file via a ``references`` edge,
   by (if unique in that file) bare name.
3. Globally unique bare name across the whole scan.

An ambiguous or unmatched target produces no edge.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `files` | `list[FileSlice]` |  |  |
| `reference_edges` | `list[tuple[str, str, str]]` |  |  |

### Method `SymbolResolver.resolve`

Resolve every file's refs into edges.

`resolve() -> list[tuple[str, str, str, str]]`

Returns: `list[tuple[str, str, str, str]]` — ``(src_concept, dst_concept, rel, provenance)`` edges — ``provenance`` is ``"extracted"`` for steps 1-2, ``"inferred"`` for step 3.

## Attribute `WIKI_BUNDLE_MARKER`

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Alias `all_scanners`

Re-exported from [`parrot.knowledge.wiki.languages.all_scanners`](API-Reference-parrot.knowledge.wiki.languages).

## Function `build_dir_pages`

Derive directory overview pages and ``contains`` edges.

`build_dir_pages(files: list[FileSlice]) -> tuple[list[WikiPageRecord], list[tuple[str, str, str]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `files` | `list[FileSlice]` |  | Scanned file slices. |

Returns: `tuple[list[WikiPageRecord], list[tuple[str, str, str]]]` — Tuple ``(dir_records, edges)``; edges connect each directory page to its child directory/file pages.

## Function `build_file_slice`

Build the wiki page record for a single repository file.

`build_file_slice(root: Path, rel_path: str, body_max_chars: int = DEFAULT_BODY_MAX_CHARS, max_file_bytes: int = DEFAULT_MAX_FILE_BYTES, symbol_depth: int = 2) -> FileSlice | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root. |
| `rel_path` | `str` |  | POSIX relative path of the file. |
| `body_max_chars` | `int` | `DEFAULT_BODY_MAX_CHARS` | Cap on the stored page body length. |
| `max_file_bytes` | `int` | `DEFAULT_MAX_FILE_BYTES` | Files larger than this are skipped. |
| `symbol_depth` | `int` | `2` | Maximum symbol nesting depth kept in :attr:`FileSlice.symbols` (FEAT-498) — ``1`` = top-level declarations only, ``2`` (default) = direct members too. Symbols the language scanner already emits above this depth are dropped here too, so a caller-supplied depth is always honoured regardless of what the scanner's own default did. |

Returns: `FileSlice | None` — class:`FileSlice`, or ``None`` when the file is missing, binary, or oversized.

## Function `build_import_edges`

Derive ``references`` edges between file pages from their imports.

Files are grouped by :attr:`FileSlice.language`; each language's
reference index is built once (via its scanner's
:meth:`~parrot.knowledge.wiki.languages.base.LanguageScanner.build_reference_index`)
over the full repository file list, then each file's raw imports are
resolved through that same scanner's
:meth:`~parrot.knowledge.wiki.languages.base.LanguageScanner.resolve_import`.
Files with no language (unscanned suffixes) carry no imports and
contribute no edges. Unresolvable specifiers are silently dropped —
no dangling edges — and a PHP ``require`` (say) can never resolve
into a JS/TS file's reference index since each language's index is
built and searched independently.

`build_import_edges(files: list[FileSlice], index_paths: Iterable[str] | None = None) -> list[tuple[str, str, str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `files` | `list[FileSlice]` |  | Scanned file slices (edge sources). |
| `index_paths` | `Iterable[str] \| None` | `None` | Relative paths used to build the import-target index; defaults to the scanned files themselves.  Pass the full repository file list on partial scans so imports still resolve to files outside the scanned subset. |

Returns: `list[tuple[str, str, str]]` — Deduplicated ``(src_concept, dst_concept, "references")`` edges.

## Function `build_symbol_edges`

Resolve ``calls``/``extends``/``implements`` edges via :class:`SymbolResolver`.

`build_symbol_edges(files: list[FileSlice], import_edges: list[tuple[str, str, str]]) -> list[tuple[str, str, str, str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `files` | `list[FileSlice]` |  | Every scanned file's slice. |
| `import_edges` | `list[tuple[str, str, str]]` |  | File-level ``references`` edges (see :func:`build_import_edges`), used for step 2 resolution. |

Returns: `list[tuple[str, str, str, str]]` — ``(src_concept, dst_concept, rel, provenance)`` edges.

## Function `build_symbol_pages`

Build ``sym:`` page records and ``defines``/``contains`` edges.

Reads the file's raw bytes itself (rather than requiring the caller
to thread them through) so the ``sym:`` page body can embed a
``start_byte:end_byte`` source excerpt (spec §7 "sym: page body").

`build_symbol_pages(root: Path, slice: FileSlice) -> tuple[list[WikiPageRecord], list[tuple[str, str, str, str]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root (used to re-read the file's bytes). |
| `slice` | `FileSlice` |  | A scanned file's :class:`FileSlice` (``.symbols`` already depth-filtered by :func:`build_file_slice`). |

Returns: `tuple[list[WikiPageRecord], list[tuple[str, str, str, str]]]` — ``(records, edges)`` — one :class:`WikiPageRecord` per symbol (``category="symbol"``) and ``(src, dst, rel, provenance)`` ``defines`` (file → symbol) and ``contains`` (parent symbol → member symbol), both ``provenance="extracted"``.

## Function `dir_concept_id`

Return the stable concept id for a directory overview page.

`dir_concept_id(rel_path: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rel_path` | `str` |  |  |

Returns: `str`

## Function `discover_repo_files`

Enumerate candidate source files under ``root``.

Prefers ``git ls-files`` (tracked + untracked-but-not-ignored, so
``.gitignore`` is respected) and falls back to a filesystem walk
with :data:`DEFAULT_EXCLUDE_DIRS` pruning when ``root`` is not a
git repository.

`discover_repo_files(root: Path, suffixes: Iterable[str] | None = None, exclude_dirs: Iterable[str] | None = None, use_git: bool = True) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root directory. |
| `suffixes` | `Iterable[str] \| None` | `None` | File suffixes to keep (defaults to :data:`DEFAULT_SUFFIXES`). |
| `exclude_dirs` | `Iterable[str] \| None` | `None` | Directory names to prune (merged with defaults). |
| `use_git` | `bool` | `True` | Set ``False`` to force the filesystem walk. |

Returns: `list[str]` — Sorted list of POSIX-style relative paths.

## Alias `estimate_tokens`

Re-exported from [`parrot.knowledge.wiki.store.estimate_tokens`](API-Reference-parrot.knowledge.wiki.store).

## Function `file_concept_id`

Return the stable concept id for a file page.

`file_concept_id(rel_path: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rel_path` | `str` |  |  |

Returns: `str`

## Function `find_wiki_bundle_dirs`

Locate exported wiki bundles nested inside ``root``.

A wiki must never ingest another wiki's export: those pages mirror
the repository's own files, so indexing them fills every result set
with near-duplicates of their own sources and buries the originals.
Bundles are recognised by the :data:`WIKI_BUNDLE_MARKER` build
report that ``build`` writes at the root of each export.

The build already excludes the export directory it is *currently*
configured to write; this finds the ones it is not — a bundle left
behind by an earlier configuration, or one vendored in from another
project.

A marker at ``root`` itself is ignored: the repository being scanned
may legitimately be a bundle, and pruning it would discover nothing.

`find_wiki_bundle_dirs(root: Path, exclude_dirs: Iterable[str] | None = None) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root directory. |
| `exclude_dirs` | `Iterable[str] \| None` | `None` | Directory names pruned during the walk (merged with :data:`DEFAULT_EXCLUDE_DIRS`); path-prefix entries containing ``/`` are ignored here. |

Returns: `list[str]` — Sorted root-relative POSIX paths of the bundle directories.

## Function `is_inside_wiki_bundle`

Whether ``rel_path`` sits inside a nested exported wiki bundle.

The ancestor-walk counterpart to :func:`find_wiki_bundle_dirs`, for
the incremental path. It answers the question for one file in
O(path depth) rather than O(repository), so the git post-commit
hook keeps its docs-only fast path instead of scanning the whole
tree on every commit.

A marker at ``root`` itself is ignored, matching
:func:`find_wiki_bundle_dirs`.

`is_inside_wiki_bundle(root: Path, rel_path: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root directory. |
| `rel_path` | `str` |  | POSIX-style path relative to ``root``. |

Returns: `bool` — ``True`` when any ancestor directory below ``root`` carries the data:`WIKI_BUNDLE_MARKER`.

## Function `is_wiki_relevant`

Whether a repository-relative path is in wiki scope.

Single source of truth for the selection filter, shared by full
discovery (:func:`discover_repo_files`) and incremental upserts so
the two paths can never disagree about what belongs in the wiki.

`is_wiki_relevant(rel_path: str, suffixes: Iterable[str] | None = None, exclude_dirs: Iterable[str] | None = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rel_path` | `str` |  | POSIX-style path relative to the repository root. |
| `suffixes` | `Iterable[str] \| None` | `None` | File suffixes to keep (defaults to :data:`DEFAULT_SUFFIXES`). |
| `exclude_dirs` | `Iterable[str] \| None` | `None` | Extra exclusions (merged with :data:`DEFAULT_EXCLUDE_DIRS`): a bare name (``"vendor"``) prunes any directory of that name; an entry containing ``/`` (``"docs/wiki"``) prunes that root-relative path prefix only. |

Returns: `bool` — ``True`` when the file should be scanned into the wiki.

## Attribute `logger`

## Function `scan_repository`

Scan a repository into wiki page records and edges.

`scan_repository(root: Path, suffixes: Iterable[str] | None = None, exclude_dirs: Iterable[str] | None = None, body_max_chars: int = DEFAULT_BODY_MAX_CHARS, max_file_bytes: int = DEFAULT_MAX_FILE_BYTES, use_git: bool = True, rel_paths: Iterable[str] | None = None, symbol_depth: int = 2) -> RepoScan`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root directory. |
| `suffixes` | `Iterable[str] \| None` | `None` | File suffixes to include (defaults to :data:`DEFAULT_SUFFIXES`). |
| `exclude_dirs` | `Iterable[str] \| None` | `None` | Extra directory names to prune. |
| `body_max_chars` | `int` | `DEFAULT_BODY_MAX_CHARS` | Cap on stored page body length. |
| `max_file_bytes` | `int` | `DEFAULT_MAX_FILE_BYTES` | Skip files larger than this. |
| `use_git` | `bool` | `True` | Prefer ``git ls-files`` for discovery. |
| `rel_paths` | `Iterable[str] \| None` | `None` | Explicit relative paths to scan instead of running discovery (used for incremental upserts). |
| `symbol_depth` | `int` | `2` | Maximum symbol nesting depth kept per file (FEAT-498), forwarded to :func:`build_file_slice`. |

Returns: `RepoScan` — A fully populated :class:`RepoScan`.

## Alias `scanned_suffixes`

Re-exported from [`parrot.knowledge.wiki.languages.scanned_suffixes`](API-Reference-parrot.knowledge.wiki.languages).

## Alias `scanner_for`

Re-exported from [`parrot.knowledge.wiki.languages.scanner_for`](API-Reference-parrot.knowledge.wiki.languages).

## Alias `set_scan_root`

Re-exported from [`parrot.knowledge.wiki.languages.set_scan_root`](API-Reference-parrot.knowledge.wiki.languages).

## Alias `sym_concept_id`

Re-exported from [`parrot.knowledge.wiki.symbols.sym_concept_id`](API-Reference-parrot.knowledge.wiki.symbols).

## Alias `symbol_to_page_fields`

Re-exported from [`parrot.knowledge.wiki.symbols.symbol_to_page_fields`](API-Reference-parrot.knowledge.wiki.symbols).
