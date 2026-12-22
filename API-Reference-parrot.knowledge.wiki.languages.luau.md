# parrot.knowledge.wiki.languages.luau

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/languages/luau.py)

Luau/Lua plugin for the wiki repo scanner (FEAT-532 TASK-2899).

Deep extractor for ``.lua``/``.luau`` files: leading comments, named/local
functions, colon methods, exported/non-exported type declarations, and
assignments to a returned module table, via tree-sitter when the optional
``tree-sitter-luau`` grammar is installed, or a bounded, comment/string-masked
regex heuristic otherwise (spec §"Local scanning and resolution").

Always returns empty ``symbols``/``refs`` (no ``sym:`` structural plane for
Luau — settled in spec §8: ast-grep cannot register Luau from the wheel).
Require resolution is delegated entirely to
:mod:`parrot.knowledge.wiki.roblox.project` (TASK-2898); this module owns
only syntax extraction, raw require-argument text extraction, and the
combined TASK-2896 resource guards (:mod:`parrot.knowledge.wiki.languages.luau_guard`).

## Alias `LanguageOutline`

Re-exported from [`parrot.knowledge.wiki.languages.base.LanguageOutline`](API-Reference-parrot.knowledge.wiki.languages.base).

## Alias `LanguageScanner`

Re-exported from [`parrot.knowledge.wiki.languages.base.LanguageScanner`](API-Reference-parrot.knowledge.wiki.languages.base).

## Class `LuauScanner`

Deep extractor for ``.lua``/``.luau`` (Roblox Luau) files.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `suffixes` | `frozenset[str]` |  |
| `mode` | `str` | ``"tree-sitter"`` when the optional grammar loads, else ``"heuristic"``. |

### Method `LuauScanner.outline`

Extract summary, API outline, and raw require specifiers.

Never raises: any admission rejection, guard timeout, or
unexpected exception degrades to an empty
:class:`LanguageOutline`. ``symbols``/``refs`` are always empty
(spec §8: no Luau ``sym:`` structural plane in v1).

`outline(source: str, rel_path: str) -> LanguageOutline`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  | Raw Luau/Lua source text. |
| `rel_path` | `str` |  | POSIX-style path relative to the repository root (unused — kept for interface parity). |

Returns: `LanguageOutline` — The extracted :class:`LanguageOutline`.

### Method `LuauScanner.build_reference_index`

Build ``(RobloxInstanceIndex, discovered_set)`` over the repo file list.

Delegates all mapping construction to
:func:`parrot.knowledge.wiki.roblox.project.build_instance_index`
— this scanner owns syntax extraction only, never mapping logic.

`build_reference_index(rel_paths: Iterable[str]) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rel_paths` | `Iterable[str]` |  | POSIX-style relative paths of every scanned file. |

Returns: `Any` — Opaque ``(RobloxInstanceIndex, frozenset[str])`` index.

### Method `LuauScanner.resolve_import`

Resolve one raw require specifier via TASK-2898's resolver.

`resolve_import(spec: str, from_file: str, index: Any) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `str` |  | Raw require argument text from :meth:`outline`. |
| `from_file` | `str` |  | POSIX-relative path of the requiring file. |
| `index` | `Any` |  | The ``(RobloxInstanceIndex, discovered_set)`` pair from :meth:`build_reference_index`. |

Returns: `str | None` — The resolved rel path, or ``None`` when unresolved.

## Attribute `logger`

## Alias `luau_guard`

Re-exported from [`parrot.knowledge.wiki.languages.luau_guard`](API-Reference-parrot.knowledge.wiki.languages).

## Alias `treesitter`

Re-exported from [`parrot.knowledge.wiki.languages.treesitter`](API-Reference-parrot.knowledge.wiki.languages).
