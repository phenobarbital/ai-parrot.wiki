# parrot.knowledge.wiki.languages.treesitter

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/languages/treesitter.py)

Cached, never-raising optional tree-sitter grammar loader.

Every non-Python :class:`~parrot.knowledge.wiki.languages.base.LanguageScanner`
plugin uses tree-sitter for accurate outlines when the optional
``ai-parrot[wiki-languages]`` extra is installed, and degrades to a
stdlib-only regex heuristic otherwise. This module is the single seam
that hides the optional dependency: :func:`get_parser` returns ``None``
whenever the grammar or the ``tree-sitter`` package itself is missing —
callers never need to catch an import error themselves.

## Function `get_parser`

Return a cached tree-sitter ``Parser`` for ``language``, or ``None``.

Never raises: missing ``tree-sitter``, a missing grammar wheel, or any
other load failure all degrade to ``None`` so callers can fall back to
a heuristic extractor unconditionally.

`get_parser(language: str) -> Parser | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `language` | `str` |  | Scanner-facing language name (e.g. ``"php"``, ``"rust"``). Unknown names also return ``None``. |

Returns: `Parser | None` — A configured ``tree_sitter.Parser``, or ``None`` when unavailable.

## Attribute `logger`
