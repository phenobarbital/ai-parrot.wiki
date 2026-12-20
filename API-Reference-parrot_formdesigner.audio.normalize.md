# parrot_formdesigner.audio.normalize

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/parrot-formdesigner/src/parrot_formdesigner/audio/normalize/__init__.py)

Typed post-processors for spoken form answers (FEAT-653).

``normalize_spoken`` turns a transcript into the canonical value its field type expects. It is
pure and sync (the audio engine never awaits) and never raises.

## Alias `NormalizeContext`

Re-exported from [`parrot_formdesigner.audio.normalize.base.NormalizeContext`](API-Reference-parrot_formdesigner.audio.normalize.base).

## Alias `NormalizeResult`

Re-exported from [`parrot_formdesigner.audio.normalize.base.NormalizeResult`](API-Reference-parrot_formdesigner.audio.normalize.base).

## Alias `REFINABLE_TYPES`

Re-exported from [`parrot_formdesigner.audio.normalize.base.REFINABLE_TYPES`](API-Reference-parrot_formdesigner.audio.normalize.base).

## Function `normalize_spoken`

Dispatch to the family normalizer; None when the type is not handled (caller keeps the raw text). Never raises.

`normalize_spoken(field_type: FieldType, text: str, *, ctx: NormalizeContext) -> NormalizeResult | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `field_type` | `FieldType` |  |  |
| `text` | `str` |  |  |
| `ctx` | `NormalizeContext` |  |  |

Returns: `NormalizeResult | None`

## Function `validate_typed`

Typed-answer check: 'INVALID_EMAIL' for a non-empty EMAIL value failing EMAIL_PATTERN; else None.

`validate_typed(field_type: FieldType, value: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `field_type` | `FieldType` |  |  |
| `value` | `str` |  |  |

Returns: `str | None`
