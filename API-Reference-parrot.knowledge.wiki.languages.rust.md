# parrot.knowledge.wiki.languages.rust

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/languages/rust.py)

Rust plugin for the wiki repo scanner.

Deep extractor for ``.rs`` files (FEAT-394): an API outline (``pub``
structs, enums, traits, fns, mods, and ``impl`` blocks with their ``pub``
methods, each with its ``///`` doc-comment first line) via tree-sitter
when the optional ``ai-parrot[wiki-languages]`` extra is installed, or a
bounded, line-anchored regex heuristic otherwise. Import extraction
(``use crate::``/``use super::``/``use self::`` and ``mod foo;``
declarations) is regex-based in both modes. Reference resolution follows
Rust's crate-layout conventions: ``mod foo;`` resolves to ``foo.rs`` or
``foo/mod.rs`` relative to the declaring file's directory; ``use
crate::a::b`` resolves ``a/b.rs`` or ``a/b/mod.rs`` relative to the
nearest ancestor directory holding a ``src/lib.rs``/``src/main.rs`` crate
root.

## Alias `LanguageOutline`

Re-exported from [`parrot.knowledge.wiki.languages.base.LanguageOutline`](API-Reference-parrot.knowledge.wiki.languages.base).

## Alias `LanguageScanner`

Re-exported from [`parrot.knowledge.wiki.languages.base.LanguageScanner`](API-Reference-parrot.knowledge.wiki.languages.base).

## Class `RustScanner`

Deep extractor for ``.rs`` files.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `suffixes` | `frozenset[str]` |  |
| `mode` | `str` | Tier the NEXT file would be served by (predictive, FEAT-609).  ``"ast-grep"`` when the structural seam is enabled and available, else ``"tree-sitter"`` when the optional grammar loads, else ``"heuristic"``. |

### Method `RustScanner.outline`

Extract summary, API outline, and raw imports from Rust source.

`outline(source: str, rel_path: str) -> LanguageOutline`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  | Raw Rust source text. |
| `rel_path` | `str` |  | POSIX-style path relative to the repository root (unused by this scanner — kept for interface parity). |

Returns: `LanguageOutline` — The extracted :class:`LanguageOutline`. Any extraction failure degrades to an empty outline rather than raising.

### Method `RustScanner.build_reference_index`

Build a ``(file_set, crate_roots)`` pair over the repo file list.

``crate_roots`` maps a directory (POSIX string, ``""`` for the
repository root) to the ``lib.rs``/``main.rs`` file that makes it
a crate root.

`build_reference_index(rel_paths: Iterable[str]) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rel_paths` | `Iterable[str]` |  | POSIX-style relative paths of every scanned file. |

Returns: `Any` — Opaque ``(frozenset[str], dict[str, str])`` index.

### Method `RustScanner.resolve_import`

Resolve a ``mod:``-prefixed or ``crate``/``super``/``self``
specifier via Rust crate-layout conventions.

`resolve_import(spec: str, from_file: str, index: Any) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `str` |  | Raw import specifier from :meth:`outline` — either ``mod:<name>`` (from a ``mod foo;`` declaration) or a ``crate::``/``super::``/``self::`` path. |
| `from_file` | `str` |  | POSIX-relative path of the importing file. |
| `index` | `Any` |  | The ``(file_set, crate_roots)`` pair from :meth:`build_reference_index`. |

Returns: `str | None` — The resolved rel path, or ``None`` when unresolved.

## Alias `astgrep`

Re-exported from [`parrot.knowledge.wiki.languages.astgrep`](API-Reference-parrot.knowledge.wiki.languages).

## Attribute `logger`

## Alias `render_outline`

Re-exported from [`parrot.knowledge.wiki.languages.render.render_outline`](API-Reference-parrot.knowledge.wiki.languages.render).

## Alias `structural_enabled`

Re-exported from [`parrot.knowledge.wiki.languages.render.structural_enabled`](API-Reference-parrot.knowledge.wiki.languages.render).

## Alias `treesitter`

Re-exported from [`parrot.knowledge.wiki.languages.treesitter`](API-Reference-parrot.knowledge.wiki.languages).
