# parrot_formdesigner.audio.normalize.email

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/parrot-formdesigner/src/parrot_formdesigner/audio/normalize/email.py)

EMAIL post-processor: spoken or written email → lowercase address matching the submit gate (FEAT-653).

## Alias `EMAIL_PATTERN`

Re-exported from [`parrot_formdesigner.services.validators.EMAIL_PATTERN`](API-Reference-parrot_formdesigner.services.validators).

## Alias `NormalizeContext`

Re-exported from [`parrot_formdesigner.audio.normalize.base.NormalizeContext`](API-Reference-parrot_formdesigner.audio.normalize.base).

## Alias `NormalizeResult`

Re-exported from [`parrot_formdesigner.audio.normalize.base.NormalizeResult`](API-Reference-parrot_formdesigner.audio.normalize.base).

## Alias `SpokenLexicon`

Re-exported from [`parrot_formdesigner.audio.narration.lexicon.SpokenLexicon`](API-Reference-parrot_formdesigner.audio.narration.lexicon).

## Attribute `logger`

## Function `normalize_email`

Map email_symbols, join spelled letters, number words → digits, drop spaces, lowercase; accepted iff
EMAIL_PATTERN matches, else rejected (invalid_email) with the candidate.

`normalize_email(text: str, ctx: NormalizeContext) -> NormalizeResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `ctx` | `NormalizeContext` |  |  |

Returns: `NormalizeResult`

## Alias `parse_numbers`

Re-exported from [`parrot_formdesigner.audio.normalize.numbers.parse_numbers`](API-Reference-parrot_formdesigner.audio.normalize.numbers).

## Alias `tokenize`

Re-exported from [`parrot_formdesigner.audio.normalize.numbers.tokenize`](API-Reference-parrot_formdesigner.audio.normalize.numbers).
