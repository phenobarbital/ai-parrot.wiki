# parrot_pipelines.planogram.comparison.tags

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-pipelines/src/parrot_pipelines/planogram/comparison/tags.py)

Fact/price tag helpers shared by type hooks and rule evaluation (FEAT-624).

## Alias `Identification`

Re-exported from [`parrot_pipelines.planogram.contracts.Identification`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `Shape`

Re-exported from [`parrot_pipelines.planogram.contracts.Shape`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `Slot`

Re-exported from [`parrot_pipelines.planogram.contracts.Slot`](API-Reference-parrot_pipelines.planogram.contracts).

## Function `slot_above`

Return the slot whose lower area is labelled by a tag, or None.

`slot_above(tag: Shape, slots: Sequence[Slot]) -> Optional[Slot]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tag` | `Shape` |  |  |
| `slots` | `Sequence[Slot]` |  |  |

Returns: `Optional[Slot]`

## Function `tag_price`

First ``12.99`` / ``12,99`` amount in a text, else the last superscript-cents run (``149999``); or None.

`tag_price(text: Optional[str]) -> Optional[float]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `Optional[str]` |  |  |

Returns: `Optional[float]`

## Function `tag_text`

Return own-box OCR of a tag, falling back to shape or vision text; None when blank.

`tag_text(tag: Shape, readings: Mapping[str, object], reads: Mapping[str, Identification]) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tag` | `Shape` |  |  |
| `readings` | `Mapping[str, object]` |  |  |
| `reads` | `Mapping[str, Identification]` |  |  |

Returns: `Optional[str]`
