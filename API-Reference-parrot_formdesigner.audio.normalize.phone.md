# parrot_formdesigner.audio.normalize.phone

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/parrot-formdesigner/src/parrot_formdesigner/audio/normalize/phone.py)

PHONE post-processor: spoken or written phone → '+'? digits, valid for the submit gate (FEAT-653).

## Alias `NormalizeContext`

Re-exported from [`parrot_formdesigner.audio.normalize.base.NormalizeContext`](API-Reference-parrot_formdesigner.audio.normalize.base).

## Alias `NormalizeResult`

Re-exported from [`parrot_formdesigner.audio.normalize.base.NormalizeResult`](API-Reference-parrot_formdesigner.audio.normalize.base).

## Alias `PHONE_PATTERN`

Re-exported from [`parrot_formdesigner.services.validators.PHONE_PATTERN`](API-Reference-parrot_formdesigner.services.validators).

## Alias `SpokenLexicon`

Re-exported from [`parrot_formdesigner.audio.narration.lexicon.SpokenLexicon`](API-Reference-parrot_formdesigner.audio.narration.lexicon).

## Attribute `logger`

## Function `normalize_phone`

Leading plus word/'+' kept; digit words, digit_aliases, repeat_words, compound tens ('fifty five'→'55');
every separator (space , . - ( )) dropped; accepted iff PHONE_PATTERN matches, else rejected (too_short).

`normalize_phone(text: str, ctx: NormalizeContext) -> NormalizeResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `ctx` | `NormalizeContext` |  |  |

Returns: `NormalizeResult`

## Alias `parse_numbers`

Re-exported from [`parrot_formdesigner.audio.normalize.numbers.parse_numbers`](API-Reference-parrot_formdesigner.audio.normalize.numbers).

## Alias `tokenize`

Re-exported from [`parrot_formdesigner.audio.normalize.numbers.tokenize`](API-Reference-parrot_formdesigner.audio.normalize.numbers).
