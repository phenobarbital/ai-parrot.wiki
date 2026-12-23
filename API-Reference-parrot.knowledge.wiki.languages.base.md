# parrot.knowledge.wiki.languages.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/languages/base.py)

Pluggable per-language scanner interface for the wiki repo scanner.

:mod:`parrot.knowledge.wiki.repo_scan` gives every file whose suffix is in
``DEFAULT_SUFFIXES`` a shallow ``file:`` page, but only files claimed by a
registered :class:`LanguageScanner` get a deep API outline and
cross-file ``references`` edges. Each scanner declares the suffixes it
claims, how to render a single file's outline, and how to resolve its raw
import specifiers to other repository files — all deterministic and
offline (FEAT-394).

## Class `LanguageOutline`

Result of deep-scanning one source file.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `summary` | `str` | `''` | Short summary line for the page (module docstring, leading doc-comment, etc.), or ``""`` when none was found. |
| `outline` | `list[str]` |  | Rendered ``## API outline`` lines (classes, functions, docstrings) in the same style as the existing Python outline. |
| `imports` | `list[str]` |  | Raw language-native import specifiers as they appear in the source (e.g. dotted Python modules, PHP ``use`` targets, relative JS/TS specifiers) — resolved later by :meth:`LanguageScanner.resolve_import`. |
| `symbols` | `list[SymbolRecord]` |  | Structural symbol records extracted for this file (FEAT-498), empty when the structural backend did not run. |
| `refs` | `list[SymbolRef]` |  | Unresolved symbol references extracted for this file (FEAT-498), empty when the structural backend did not run. |

## Class `LanguageScanner`

One language's deep extractor for the wiki repo scanner.

Subclasses register themselves (explicitly, in
``languages/__init__.py`` — no discovery magic) against the suffixes
they claim. ``repo_scan.build_file_slice()`` consults the registry to
render an outline instead of falling back to the shallow content-head
page; ``repo_scan.build_import_edges()`` groups files by scanner and
resolves each file's raw imports through
:meth:`build_reference_index` / :meth:`resolve_import`.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `suffixes` | `frozenset[str]` |  |
| `mode` | `str` | Active extraction mode: ``"ast" \| "ast-grep" \| "tree-sitter" \| "heuristic"``. |

### Method `LanguageScanner.outline`

Deep-scan one file's source into a summary/outline/imports.

Must never raise: on any parse failure, return a
:class:`LanguageOutline` with empty fields so the caller degrades
to the shallow page.

`outline(source: str, rel_path: str) -> LanguageOutline`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  | Raw file content (already decoded to text). |
| `rel_path` | `str` |  | POSIX-style path relative to the repository root. |

Returns: `LanguageOutline` — The extracted :class:`LanguageOutline`.

### Method `LanguageScanner.build_reference_index`

Build an opaque per-language index over the full repo file list.

Called once per scan over every scanned path (not just this
scanner's own files) so imports can resolve to targets outside
the subset currently being scanned.

`build_reference_index(rel_paths: Iterable[str]) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rel_paths` | `Iterable[str]` |  | POSIX-style relative paths of every scanned file in the repository. |

Returns: `Any` — An opaque index object passed back into :meth:`resolve_import`.

### Method `LanguageScanner.resolve_import`

Resolve one raw import specifier to a repository-relative path.

`resolve_import(spec: str, from_file: str, index: Any) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `str` |  | A raw import specifier as returned in :attr:`LanguageOutline.imports`. |
| `from_file` | `str` |  | POSIX-style relative path of the importing file. |
| `index` | `Any` |  | The opaque index built by :meth:`build_reference_index`. |

Returns: `str | None` — The target file's POSIX-relative path, or ``None`` when the specifier does not resolve to a file in this repository (the edge is then dropped rather than left dangling).

## Alias `SymbolRecord`

Re-exported from [`parrot.knowledge.wiki.symbols.SymbolRecord`](API-Reference-parrot.knowledge.wiki.symbols).

## Alias `SymbolRef`

Re-exported from [`parrot.knowledge.wiki.symbols.SymbolRef`](API-Reference-parrot.knowledge.wiki.symbols).
