# parrot_formdesigner.audio.option_refiner

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/parrot-formdesigner/src/parrot_formdesigner/audio/option_refiner.py)

Opt-in LLM option refiner (FEAT-649, Module 4) — results always go through confirm_request.

## Class `LLMOptionRefiner`

`OptionRefiner` backed by ``AbstractClient.ask(structured_output=...)``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `'AbstractClient'` |  |  |
| `timeout_s` | `float` | `5.0` |  |

### Method `LLMOptionRefiner.refine`

Structured output {value, confidence}; result ALWAYS surfaces as confirm_request (method="llm").

`refine(transcript: str, options: list[dict], *, locale: str) -> OptionMatch | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `transcript` | `str` |  |  |
| `options` | `list[dict]` |  |  |
| `locale` | `str` |  |  |

Returns: `OptionMatch | None`

## Alias `OptionMatch`

Re-exported from [`parrot_formdesigner.audio.models.OptionMatch`](API-Reference-parrot_formdesigner.audio.models).

## Class `OptionRefiner`

Refine an unmatched transcript to one option (never auto-accepted).

### Method `OptionRefiner.refine`

Return a suggested match or ``None``.

`refine(transcript: str, options: list[dict], *, locale: str) -> OptionMatch | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `transcript` | `str` |  |  |
| `options` | `list[dict]` |  |  |
| `locale` | `str` |  |  |

Returns: `OptionMatch | None`

## Class `RefinedOption`

Structured-output schema the LLM must return.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `str \| None` | `None` |  |
| `confidence` | `float` | `0.0` |  |
