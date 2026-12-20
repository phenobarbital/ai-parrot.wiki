# parrot_formdesigner.audio.value_refiner

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/parrot-formdesigner/src/parrot_formdesigner/audio/value_refiner.py)

Opt-in LLM post-processor for spoken typed answers (FEAT-653). Output is always re-normalized by the engine.

## Alias `FieldType`

Re-exported from [`parrot_formdesigner.core.types.FieldType`](API-Reference-parrot_formdesigner.core.types).

## Class `LLMValueRefiner`

`ValueRefiner` over ``AbstractClient.ask(structured_output=RefinedValue)``; never raises, None on any failure.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `'AbstractClient'` |  |  |

### Method `LLMValueRefiner.refine`

Ask the LLM; parse structured output; clamp confidence; None on failure or unparsable output.

`refine(*, transcript: str, candidate: Any, field_type: FieldType, label: str, locale: str, today: str, timezone: str | None) -> RefinedValue | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `transcript` | `str` |  |  |
| `candidate` | `Any` |  |  |
| `field_type` | `FieldType` |  |  |
| `label` | `str` |  |  |
| `locale` | `str` |  |  |
| `today` | `str` |  |  |
| `timezone` | `str \| None` |  |  |

Returns: `RefinedValue | None`

## Class `RefinedValue`

Structured output the LLM must return.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `str \| None` | `None` |  |
| `confidence` | `float` | `0.0` |  |

## Class `ValueRefiner`

Correct one spoken value; None when no suggestion.

### Method `ValueRefiner.refine`

Return a suggestion or ``None``.

`refine(*, transcript: str, candidate: Any, field_type: FieldType, label: str, locale: str, today: str, timezone: str | None) -> RefinedValue | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `transcript` | `str` |  |  |
| `candidate` | `Any` |  |  |
| `field_type` | `FieldType` |  |  |
| `label` | `str` |  |  |
| `locale` | `str` |  |  |
| `today` | `str` |  |  |
| `timezone` | `str \| None` |  |  |

Returns: `RefinedValue | None`
