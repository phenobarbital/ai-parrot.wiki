# parrot.knowledge.wiki.languages.render

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/languages/render.py)

Byte-parity ``## API outline`` projection from structural symbols.

:func:`render_outline` turns the symbols the ast-grep seam extracted
(:mod:`parrot.knowledge.wiki.languages.astgrep`) back into the exact
``outline`` lines each language's tree-sitter walker already emits, so
switching a scanner onto the seam changes *nothing* about the rendered
page — only ``symbols``/``refs`` gain new, additive data.

The walkers are the oracle: every string here is copied verbatim from
the corresponding emit site (see the module docstring of each renderer
function for its source), never "improved" or normalised. Symbols the
walkers never rendered (JS/TS class methods, PHP namespaces, anything
past the depth a walker shows) are silently skipped.

Convention (this feature only — no existing code depends on it):
:attr:`~parrot.knowledge.wiki.symbols.SymbolRecord.signature` holds the
raw parameter list **without** surrounding parentheses, mirroring every
walker's own ``params = <node text>.strip("()")`` step; renderers that
need parentheses add them back explicitly.

## Alias `SymbolKind`

Re-exported from [`parrot.knowledge.wiki.symbols.SymbolKind`](API-Reference-parrot.knowledge.wiki.symbols).

## Alias `SymbolRecord`

Re-exported from [`parrot.knowledge.wiki.symbols.SymbolRecord`](API-Reference-parrot.knowledge.wiki.symbols).

## Function `render_outline`

Project ``symbols`` into today's ``## API outline`` lines.

`render_outline(symbols: list[SymbolRecord], language: str) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `symbols` | `list[SymbolRecord]` |  | Symbols extracted for one file, in any order. |
| `language` | `str` |  | Scanner name (``"php"``, ``"rust"``, ``"javascript"``, ``"typescript"``, ``"perl"``). Unknown languages render no lines. |

Returns: `list[str]` — Rendered outline lines, in source order (ascending ``start_byte``), byte-identical to the corresponding tree-sitter walker's own output.

## Function `set_structural_enabled`

Enable or disable the ast-grep structural seam for every scanner.

`set_structural_enabled(enabled: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` |  | New value, normally ``WikiProjectConfig.structural_backend``. |

## Function `structural_enabled`

Return whether scanners should try the ast-grep seam first.

`structural_enabled() -> bool`

Returns: `bool` — ``True`` by default; ``False`` after :func:`set_structural_enabled` was called with ``False`` (the config kill switch).
