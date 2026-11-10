# parrot_formdesigner.audio.normalize.temporal

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/parrot-formdesigner/src/parrot_formdesigner/audio/normalize/temporal.py)

DATE / TIME / DATETIME post-processors: spoken or written → ISO strings in the client's timezone (FEAT-653).

## Alias `NormalizeContext`

Re-exported from [`parrot_formdesigner.audio.normalize.base.NormalizeContext`](API-Reference-parrot_formdesigner.audio.normalize.base).

## Alias `NormalizeResult`

Re-exported from [`parrot_formdesigner.audio.normalize.base.NormalizeResult`](API-Reference-parrot_formdesigner.audio.normalize.base).

## Alias `SpokenLexicon`

Re-exported from [`parrot_formdesigner.audio.narration.lexicon.SpokenLexicon`](API-Reference-parrot_formdesigner.audio.narration.lexicon).

## Attribute `logger`

## Function `normalize_date`

Spoken/written date → 'YYYY-MM-DD'.

`normalize_date(text: str, ctx: NormalizeContext) -> NormalizeResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `ctx` | `NormalizeContext` |  |  |

Returns: `NormalizeResult`

## Function `normalize_datetime`

Split into a date phrase and a time phrase ('tomorrow at three pm'); worst status of the two parts wins.

`normalize_datetime(text: str, ctx: NormalizeContext) -> NormalizeResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `ctx` | `NormalizeContext` |  |  |

Returns: `NormalizeResult`

## Function `normalize_time`

Spoken/written time → 'HH:MM' (24 h).

`normalize_time(text: str, ctx: NormalizeContext) -> NormalizeResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `ctx` | `NormalizeContext` |  |  |

Returns: `NormalizeResult`

## Alias `parse_numbers`

Re-exported from [`parrot_formdesigner.audio.normalize.numbers.parse_numbers`](API-Reference-parrot_formdesigner.audio.normalize.numbers).

## Alias `tokenize`

Re-exported from [`parrot_formdesigner.audio.normalize.numbers.tokenize`](API-Reference-parrot_formdesigner.audio.normalize.numbers).
