# parrot.memory.lexical

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/memory/lexical.py)

Shared Unicode-aware lexical normalization for memory retrieval.

## Attribute `MIN_TERM_LENGTH`

## Function `query_terms`

Return distinct case-folded words of length at least three in first-seen order.

`query_terms(text: str) -> tuple[str, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `tuple[str, ...]`
