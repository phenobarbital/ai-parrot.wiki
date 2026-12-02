# parrot.knowledge.wiki.glossary.gaps

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/wiki/glossary/gaps.py)

Jargon-candidate extraction for the glossary gap queue (FEAT-917).

## Attribute `GAP_RETENTION_DAYS`

## Attribute `MAX_CANDIDATE_CHARS`

## Attribute `MAX_GAPS_PER_TEXT`

## Attribute `MAX_QUOTED_WORDS`

## Function `jargon_candidates`

Return candidate tokens in text order, de-duplicated and capped.

`jargon_candidates(text: str, consumed: Sequence[tuple[int, int]]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The original text that was matched. |
| `consumed` | `Sequence[tuple[int, int]]` |  | Character spans already covered by glossary matches. |

Returns: `list[str]`
