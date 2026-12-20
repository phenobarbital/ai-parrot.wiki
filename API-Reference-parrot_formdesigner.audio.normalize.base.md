# parrot_formdesigner.audio.normalize.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/parrot-formdesigner/src/parrot_formdesigner/audio/normalize/base.py)

Result and context types for spoken-value post-processors (FEAT-653).

## Alias `FieldType`

Re-exported from [`parrot_formdesigner.core.types.FieldType`](API-Reference-parrot_formdesigner.core.types).

## Alias `Lexicon`

Re-exported from [`parrot_formdesigner.audio.narration.lexicon.Lexicon`](API-Reference-parrot_formdesigner.audio.narration.lexicon).

## Class `NormalizeContext`

What a normalizer may read: the locale lexicon and a tz-aware 'now' in the client timezone.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `lexicon` | `Lexicon` |  |  |
| `now` | `datetime` |  |  |
| `timezone_known` | `bool` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `lexicon` | `Lexicon` |  |  |
| `now` | `datetime` |  |  |
| `timezone_known` | `bool` |  |  |

## Class `NormalizeResult`

Outcome of one post-processor.

``accepted``: valid canonical value. ``confirm``: valid canonical value whose reading is
uncertain (reason: ambiguous_order | needs_timezone | ambiguous_meridiem). ``rejected``: no
valid value (reason: invalid_email | too_short | no_parse | multiple_values | non_integral |
out_of_range); ``value`` is a best-effort candidate or None.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` | `None` |  |
| `status` | `Status` |  |  |
| `reason` | `str \| None` | `None` |  |

### Method `NormalizeResult.accepted`

Build an ``accepted`` result.

`accepted(value: Any) -> 'NormalizeResult'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` |  |  |

Returns: `'NormalizeResult'`

### Method `NormalizeResult.confirm`

Build a ``confirm`` result (valid but uncertain reading).

`confirm(value: Any, reason: str) -> 'NormalizeResult'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` |  |  |
| `reason` | `str` |  |  |

Returns: `'NormalizeResult'`

### Method `NormalizeResult.rejected`

Build a ``rejected`` result with an optional best-effort candidate.

`rejected(reason: str, value: Any = None) -> 'NormalizeResult'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reason` | `str` |  |  |
| `value` | `Any` | `None` |  |

Returns: `'NormalizeResult'`

## Attribute `REFINABLE_TYPES`

Type: `frozenset[FieldType]`

## Attribute `Status`
