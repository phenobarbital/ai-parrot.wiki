# parrot.knowledge.wiki.languages.php

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/languages/php.py)

PHP plugin for the wiki repo scanner.

Deep extractor for ``.php`` files (FEAT-394): an API outline (classes,
interfaces, traits, enums, functions, methods, with their PHPDoc first
line) via tree-sitter when the optional ``ai-parrot[wiki-languages]``
extra is installed, or a bounded, line-safe regex heuristic otherwise.
Import extraction (``use`` statements and ``require``/``include`` paths)
is regex-based in both modes. Reference resolution understands two PHP
idioms: namespaced ``use`` targets (via a repo ``composer.json`` PSR-4
autoload map, falling back to namespace-tail ↔ path matching) and
``require``/``include`` paths resolved relative to the importing file.

.. note::
    The heuristic patterns below intentionally use a "not preceded by a
    word character" lookbehind rather than strict line-start anchoring
    (``^`` + ``re.MULTILINE``): PHP files may open with arbitrary HTML
    before the first ``<?php`` tag, so a declaration can legitimately
    share a line with other markup. The lookbehind still keeps every
    pattern bounded (fixed-width classes only, no nested quantifiers) —
    the property that actually prevents catastrophic backtracking.

## Alias `LanguageOutline`

Re-exported from [`parrot.knowledge.wiki.languages.base.LanguageOutline`](API-Reference-parrot.knowledge.wiki.languages.base).

## Alias `LanguageScanner`

Re-exported from [`parrot.knowledge.wiki.languages.base.LanguageScanner`](API-Reference-parrot.knowledge.wiki.languages.base).

## Class `PhpScanner`

Deep extractor for ``.php`` files.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `suffixes` | `frozenset[str]` |  |
| `mode` | `str` | Tier the NEXT file would be served by (predictive, FEAT-609).  ``"ast-grep"`` when the structural seam is enabled and available, else ``"tree-sitter"`` when the optional grammar loads, else ``"heuristic"``. |

### Method `PhpScanner.outline`

Extract summary, API outline, and raw imports from PHP source.

`outline(source: str, rel_path: str) -> LanguageOutline`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  | Raw PHP source text (may open with HTML before the first ``<?php`` tag). |
| `rel_path` | `str` |  | POSIX-style path relative to the repository root (unused by this scanner — kept for interface parity). |

Returns: `LanguageOutline` — The extracted :class:`LanguageOutline`. Any extraction failure degrades to an empty outline rather than raising.

### Method `PhpScanner.build_reference_index`

Build a ``(psr4_map, file_set)`` pair over the repo file list.

``psr4_map`` maps a PSR-4 namespace prefix to its directory
prefix, parsed from a ``composer.json`` in ``rel_paths`` when one
is present and readable; it is empty (never raises) when absent,
unreadable, or malformed — :meth:`resolve_import` then falls back
to namespace-tail matching.

`build_reference_index(rel_paths: Iterable[str]) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rel_paths` | `Iterable[str]` |  | POSIX-style relative paths of every scanned file. |

Returns: `Any` — Opaque ``(dict[str, str], frozenset[str])`` index.

### Method `PhpScanner.resolve_import`

Resolve a ``use`` namespace or a ``require``/``include`` path.

`resolve_import(spec: str, from_file: str, index: Any) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `str` |  | Raw import specifier from :meth:`outline` — either a namespaced ``use`` target (contains ``\``) or a bare ``require``/``include`` path. |
| `from_file` | `str` |  | POSIX-relative path of the importing file. |
| `index` | `Any` |  | The ``(psr4_map, file_set)`` pair from :meth:`build_reference_index`. |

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
