# parrot.knowledge.wiki.languages.python

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/languages/python.py)

Python plugin for the wiki repo scanner.

Relocates the pre-existing ``ast``-based outline/import extraction from
``repo_scan.py`` behind the :class:`LanguageScanner` ABC (FEAT-394). The
logic is moved verbatim — including its ``rstrip(": ")`` quirk — so
output stays byte-identical to the legacy ``_python_outline``/
``_module_index`` functions that still live in ``repo_scan.py`` until
TASK-2012 wires this plugin in.

## Alias `LanguageOutline`

Re-exported from [`parrot.knowledge.wiki.languages.base.LanguageOutline`](API-Reference-parrot.knowledge.wiki.languages.base).

## Alias `LanguageScanner`

Re-exported from [`parrot.knowledge.wiki.languages.base.LanguageScanner`](API-Reference-parrot.knowledge.wiki.languages.base).

## Class `PythonScanner`

Deep extractor for ``.py``/``.pyi`` files using stdlib ``ast``.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `suffixes` | `frozenset[str]` |  |
| `mode` | `str` | Always ``"ast"`` — Python never uses tree-sitter or heuristics. |

### Method `PythonScanner.outline`

Extract summary, API outline, and imports from Python source.

`outline(source: str, rel_path: str) -> LanguageOutline`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  | Raw Python source text. |
| `rel_path` | `str` |  | POSIX-style path relative to the repository root (unused by this scanner — kept for interface parity). |

Returns: `LanguageOutline` — The extracted :class:`LanguageOutline`. On a syntax error every field degrades to empty.

### Method `PythonScanner.build_reference_index`

Map importable dotted module names to relative file paths.

Handles both flat layouts (``pkg/mod.py`` -> ``pkg.mod``) and src
layouts (``packages/x/src/pkg/mod.py`` -> ``pkg.mod`` — everything
up to and including a ``src`` component is stripped).

`build_reference_index(rel_paths: Iterable[str]) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rel_paths` | `Iterable[str]` |  | POSIX-style relative paths of every scanned file. |

Returns: `Any` — A ``dict[str, str]`` mapping dotted module name to rel path.

### Method `PythonScanner.resolve_import`

Resolve a dotted module specifier via dotted-prefix matching.

`resolve_import(spec: str, from_file: str, index: Any) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `str` |  | Dotted module name (e.g. ``"pkg.mod"``). |
| `from_file` | `str` |  | POSIX-relative path of the importing file (edges to self are dropped). |
| `index` | `Any` |  | The ``dict[str, str]`` built by :meth:`build_reference_index`. |

Returns: `str | None` — The resolved rel path, or ``None`` when unresolved or when the only match is the importing file itself.

## Alias `SymbolKind`

Re-exported from [`parrot.knowledge.wiki.symbols.SymbolKind`](API-Reference-parrot.knowledge.wiki.symbols).

## Alias `SymbolRecord`

Re-exported from [`parrot.knowledge.wiki.symbols.SymbolRecord`](API-Reference-parrot.knowledge.wiki.symbols).

## Alias `SymbolRef`

Re-exported from [`parrot.knowledge.wiki.symbols.SymbolRef`](API-Reference-parrot.knowledge.wiki.symbols).

## Alias `astgrep`

Re-exported from [`parrot.knowledge.wiki.languages.astgrep`](API-Reference-parrot.knowledge.wiki.languages).

## Function `get_symbol_depth`

Return the maximum symbol nesting depth for Python (FEAT-498).

`get_symbol_depth() -> int`

Returns: `int` — ``2`` by default, or the value set by :func:`set_symbol_depth`.

## Function `set_symbol_depth`

Set the maximum symbol nesting depth for Python (FEAT-498).

`set_symbol_depth(depth: int) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `depth` | `int` |  | New value, normally ``WikiProjectConfig.symbol_depth``. |

## Alias `sha1_of_text`

Re-exported from [`parrot.knowledge.wiki.symbols.sha1_of_text`](API-Reference-parrot.knowledge.wiki.symbols).

## Alias `structural_enabled`

Re-exported from [`parrot.knowledge.wiki.languages.render.structural_enabled`](API-Reference-parrot.knowledge.wiki.languages.render).
