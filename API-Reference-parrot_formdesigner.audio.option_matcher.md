# parrot_formdesigner.audio.option_matcher

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/parrot-formdesigner/src/parrot_formdesigner/audio/option_matcher.py)

Deterministic transcript → option matching (FEAT-649, Module 4).

## Alias `FieldType`

Re-exported from [`parrot_formdesigner.core.types.FieldType`](ref:parrot_formdesigner.core.types).

## Alias `Lexicon`

Re-exported from [`parrot_formdesigner.audio.narration.lexicon.Lexicon`](ref:parrot_formdesigner.audio.narration.lexicon).

## Class `MatchOutcome`

Result of matching one transcript against a question's options.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `status` | `Literal['accepted', 'confirm', 'no_match']` |  |  |
| `match` | `OptionMatch \| None` | `None` |  |
| `alternatives` | `list[OptionMatch]` |  |  |
| `matches` | `list[OptionMatch]` |  |  |

## Alias `OptionMatch`

Re-exported from [`parrot_formdesigner.audio.models.OptionMatch`](ref:parrot_formdesigner.audio.models).

## Alias `ReviewItemData`

Re-exported from [`parrot_formdesigner.audio.models.ReviewItemData`](ref:parrot_formdesigner.audio.models).

## Function `match_option`

exact → ordinal → yes/no → numeric → unique contains → fuzzy; disabled options never match; ties → confirm.

`match_option(transcript: str, options: list[dict], *, field_type: FieldType, lexicon: Lexicon, threshold: float = 0.8, confirm_floor: float = 0.6, stt_confidence: float | None = None, multi: bool = False) -> MatchOutcome`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `transcript` | `str` |  |  |
| `options` | `list[dict]` |  |  |
| `field_type` | `FieldType` |  |  |
| `lexicon` | `Lexicon` |  |  |
| `threshold` | `float` | `0.8` |  |
| `confirm_floor` | `float` | `0.6` |  |
| `stt_confidence` | `float \| None` | `None` |  |
| `multi` | `bool` | `False` |  |

Returns: `MatchOutcome`

## Function `match_review_item`

'cambiar la N' / label match → item position; None when not a change request.

`match_review_item(transcript: str, items: list[ReviewItemData], lexicon: Lexicon) -> int | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `transcript` | `str` |  |  |
| `items` | `list[ReviewItemData]` |  |  |
| `lexicon` | `Lexicon` |  |  |

Returns: `int | None`

## Alias `normalize`

Re-exported from [`parrot_formdesigner.audio.narration.lexicon.normalize`](ref:parrot_formdesigner.audio.narration.lexicon).
