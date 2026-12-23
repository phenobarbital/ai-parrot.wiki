# parrot.knowledge.wiki.glossary.view

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/glossary/view.py)

Merged, refreshing glossary view over one or more planes (FEAT-917).

## Alias `BANK_NAME`

Re-exported from [`parrot.knowledge.wiki.glossary.bank.BANK_NAME`](API-Reference-parrot.knowledge.wiki.glossary.bank).

## Alias `GlossaryMatcher`

Re-exported from [`parrot.knowledge.wiki.glossary.matcher.GlossaryMatcher`](API-Reference-parrot.knowledge.wiki.glossary.matcher).

## Class `GlossaryView`

Compose layer banks (highest precedence first) and match text against the result.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `layers` | `Sequence[tuple[str, Path]]` |  |  |
| `fuzzy` | `bool` | `True` |  |
| `refresh_seconds` | `float` | `30.0` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `bank` | `Mapping[str, Any]` | Return the current merged bank, refreshing it when due. |
| `layers` | `list[tuple[str, Path]]` | Return the ``(layer_name, plane_dir)`` pairs, highest precedence first. |

### Method `GlossaryView.resolve`

Return matches for ``text`` against the merged bank, or an empty list for no bank.

`resolve(text: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `list[dict[str, Any]]`

### Method `GlossaryView.render`

Render ``matches`` with a duck-typed GlossaryBudget.

`render(matches: Sequence[Mapping[str, Any]], budget: Any, *, tool_hint: str | None = 'define_term') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `matches` | `Sequence[Mapping[str, Any]]` |  |  |
| `budget` | `Any` |  |  |
| `tool_hint` | `str \| None` | `'define_term'` |  |

Returns: `str`

### Method `GlossaryView.lookup`

Return entries whose id, normalized name, or alias equals ``ref`` in bank order.

`lookup(ref: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `str` |  |  |

Returns: `list[dict[str, Any]]`

## Alias `load_bank`

Re-exported from [`parrot.knowledge.wiki.glossary.bank.load_bank`](API-Reference-parrot.knowledge.wiki.glossary.bank).

## Attribute `logger`

## Alias `merge_banks`

Re-exported from [`parrot.knowledge.wiki.glossary.bank.merge_banks`](API-Reference-parrot.knowledge.wiki.glossary.bank).

## Alias `normalize_text`

Re-exported from [`parrot.knowledge.wiki.glossary.matcher.normalize_text`](API-Reference-parrot.knowledge.wiki.glossary.matcher).

## Alias `render_glossary_block`

Re-exported from [`parrot.knowledge.wiki.glossary.render.render_glossary_block`](API-Reference-parrot.knowledge.wiki.glossary.render).
