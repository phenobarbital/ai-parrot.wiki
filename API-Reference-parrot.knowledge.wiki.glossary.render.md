# parrot.knowledge.wiki.glossary.render

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/glossary/render.py)

Render glossary matches into a prompt block within a budget (FEAT-917). Standard library only.

## Attribute `HEADER`

## Attribute `LAYER_ORDER`

## Attribute `MAX_ALIASES_SHOWN`

## Function `estimate_tokens`

Return a cheap token estimate using ``len(text) // 4`` with a minimum of one.

`estimate_tokens(text: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `int`

## Function `render_glossary_block`

Return the ``<glossary>`` block, or an empty string when nothing can be rendered.

`render_glossary_block(matches: Sequence[Mapping[str, Any]], bank: Mapping[str, Any], *, max_terms: int = 12, max_tokens: int = 600, max_expansion: int = 3, tool_hint: str | None = 'define_term') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `matches` | `Sequence[Mapping[str, Any]]` |  |  |
| `bank` | `Mapping[str, Any]` |  |  |
| `max_terms` | `int` | `12` |  |
| `max_tokens` | `int` | `600` |  |
| `max_expansion` | `int` | `3` |  |
| `tool_hint` | `str \| None` | `'define_term'` |  |

Returns: `str`
