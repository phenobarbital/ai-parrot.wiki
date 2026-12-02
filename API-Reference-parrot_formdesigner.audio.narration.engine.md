# parrot_formdesigner.audio.narration.engine

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/parrot-formdesigner/src/parrot_formdesigner/audio/narration/engine.py)

Deterministic narration for audio forms (FEAT-649, Module 3).

## Alias `AudioQuestion`

Re-exported from [`parrot_formdesigner.audio.models.AudioQuestion`](API-Reference-parrot_formdesigner.audio.models).

## Alias `FieldType`

Re-exported from [`parrot_formdesigner.core.types.FieldType`](API-Reference-parrot_formdesigner.core.types).

## Alias `FieldVoiceMeta`

Re-exported from [`parrot_formdesigner.core.voice.FieldVoiceMeta`](API-Reference-parrot_formdesigner.core.voice).

## Attribute `NARRATION_KEYS`

Type: `frozenset[str]`

## Alias `NarrationPlan`

Re-exported from [`parrot_formdesigner.audio.models.NarrationPlan`](API-Reference-parrot_formdesigner.audio.models).

## Class `Narrator`

Render narration templates for one locale (sandboxed Jinja2, StrictUndefined).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `locale` | `str` |  |  |
| `templates_dir` | `Path \| None` | `None` |  |

### Method `Narrator.render`

Render one template key; raises KeyError for an unknown key.

`render(key: str, **ctx: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |
| `**ctx` | `Any` | `{}` |  |

Returns: `str`

### Method `Narrator.system_phrases`

``sys:*`` keys pre-synthesised at start_session.

`system_phrases() -> dict[str, str]`

Returns: `dict[str, str]`

### Method `Narrator.plan_question`

label → pause:<ms> → hint → options (single segment) | options_intro + opt:<n> with pauses.

`plan_question(q: AudioQuestion, cfg: VoiceFormConfig, meta: FieldVoiceMeta) -> NarrationPlan`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `q` | `AudioQuestion` |  |  |
| `cfg` | `VoiceFormConfig` |  |  |
| `meta` | `FieldVoiceMeta` |  |  |

Returns: `NarrationPlan`

### Method `Narrator.plan_review`

review_intro + one review_item / review_item_skipped per item (sensitive → "[hidden]").

`plan_review(items: list[ReviewItemData], cfg: VoiceFormConfig) -> NarrationPlan`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `items` | `list[ReviewItemData]` |  |  |
| `cfg` | `VoiceFormConfig` |  |  |

Returns: `NarrationPlan`

## Alias `ReviewItemData`

Re-exported from [`parrot_formdesigner.audio.models.ReviewItemData`](API-Reference-parrot_formdesigner.audio.models).

## Alias `VoiceFormConfig`

Re-exported from [`parrot_formdesigner.core.voice.VoiceFormConfig`](API-Reference-parrot_formdesigner.core.voice).

## Alias `locale_chain`

Re-exported from [`parrot_formdesigner.audio.narration.lexicon.locale_chain`](API-Reference-parrot_formdesigner.audio.narration.lexicon).

## Alias `locale_document_path`

Re-exported from [`parrot_formdesigner.audio.narration.lexicon.locale_document_path`](API-Reference-parrot_formdesigner.audio.narration.lexicon).

## Function `render_author_prompt`

Render an author prompt with ``str.format_map`` over a whitelist (never Jinja).

Unknown placeholders are rendered verbatim; malformed format strings return the prompt unchanged.

`render_author_prompt(prompt: str, *, label: str, hint: str, section: str, n: int, total: int) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `label` | `str` |  |  |
| `hint` | `str` |  |  |
| `section` | `str` |  |  |
| `n` | `int` |  |  |
| `total` | `int` |  |  |

Returns: `str`
