# parrot_formdesigner.tools.voice_optimizer

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/parrot-formdesigner/src/parrot_formdesigner/tools/voice_optimizer.py)

Design-time voice optimiser (FEAT-649): proposes hints/prompts, never writes.

## Alias `AudioFormRenderer`

Re-exported from [`parrot_formdesigner.renderers.audio.AudioFormRenderer`](API-Reference-parrot_formdesigner.renderers.audio).

## Alias `FieldType`

Re-exported from [`parrot_formdesigner.core.types.FieldType`](API-Reference-parrot_formdesigner.core.types).

## Alias `FormField`

Re-exported from [`parrot_formdesigner.core.schema.FormField`](API-Reference-parrot_formdesigner.core.schema).

## Alias `FormSchema`

Re-exported from [`parrot_formdesigner.core.schema.FormSchema`](API-Reference-parrot_formdesigner.core.schema).

## Alias `Lexicon`

Re-exported from [`parrot_formdesigner.audio.narration.lexicon.Lexicon`](API-Reference-parrot_formdesigner.audio.narration.lexicon).

## Alias `Narrator`

Re-exported from [`parrot_formdesigner.audio.narration.engine.Narrator`](API-Reference-parrot_formdesigner.audio.narration.engine).

## Alias `VoiceFormConfig`

Re-exported from [`parrot_formdesigner.core.voice.VoiceFormConfig`](API-Reference-parrot_formdesigner.core.voice).

## Class `VoiceHintProposal`

One proposal for one field (staging only).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `field_uid` | `uuid.UUID` |  |  |
| `hint` | `dict[str, str]` |  |  |
| `prompt` | `str \| None` | `None` |  |
| `enumerate` | `str` | `'auto'` |  |
| `llm_validation` | `bool \| None` | `None` |  |
| `rationale` | `str` | `''` |  |
| `warnings` | `list[str]` |  |  |

## Class `VoiceOptimizer`

Proposes voice metadata with one structured-output LLM call; never mutates the form.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `'AbstractClient'` |  |  |
| `narrator_factory` | `Callable[[str], Narrator]` |  |  |

### Method `VoiceOptimizer.propose`

Return (proposals, narration_preview keyed by field_id). NEVER writes (owner decision).

`propose(form: FormSchema, *, locale: str, fields: set[str] | None, style: str, max_hint_words: int) -> tuple[list[VoiceHintProposal], dict[str, str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form` | `FormSchema` |  |  |
| `locale` | `str` |  |  |
| `fields` | `set[str] \| None` |  |  |
| `style` | `str` |  |  |
| `max_hint_words` | `int` |  |  |

Returns: `tuple[list[VoiceHintProposal], dict[str, str]]`

### Method `VoiceOptimizer.self_test`

Deterministic, no LLM: option-label fuzzy collisions (>= 0.8) and option-vs-command collisions.

`self_test(form: FormSchema, lexicon: Lexicon) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form` | `FormSchema` |  |  |
| `lexicon` | `Lexicon` |  |  |

Returns: `list[str]`

## Alias `command_option_collisions`

Re-exported from [`parrot_formdesigner.audio.commands.command_option_collisions`](API-Reference-parrot_formdesigner.audio.commands).

## Attribute `logger`

## Alias `normalize`

Re-exported from [`parrot_formdesigner.audio.narration.lexicon.normalize`](API-Reference-parrot_formdesigner.audio.narration.lexicon).
