# parrot.knowledge.wiki.glossary.gaps

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/glossary/gaps.py)

Jargon-candidate extraction for the glossary gap queue (FEAT-917).

The filter is defence in depth, not a guarantee: a secret with no shape of its own and no credential word
near it (a lower-case password, a four-word passphrase in quotes) cannot be told from jargon. That is why
gap recording is off by default (``GlossaryMixin.glossary_record_gaps``).

## Attribute `GAP_RETENTION_DAYS`

## Attribute `MAX_CANDIDATE_CHARS`

## Attribute `MAX_DIGITS`

## Attribute `MAX_DIGIT_RUN`

## Attribute `MAX_GAPS_PER_TEXT`

## Attribute `MAX_QUOTED_CHARS`

## Attribute `MAX_QUOTED_WORDS`

## Attribute `MAX_TEXT_CHARS`

## Attribute `MIN_IBAN_DIGITS`

## Attribute `MIN_PASSWORD_CHARS`

## Attribute `MIN_RANDOM_CHARS`

## Attribute `MIN_SEGMENT_AVERAGE`

## Function `jargon_candidates`

Return candidate tokens in text order, de-duplicated and capped.

`jargon_candidates(text: str, consumed: Sequence[tuple[int, int]]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The original text that was matched. |
| `consumed` | `Sequence[tuple[int, int]]` |  | Character spans already covered by glossary matches. |

Returns: `list[str]`
