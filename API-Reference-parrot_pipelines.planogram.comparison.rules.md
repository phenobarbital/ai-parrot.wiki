# parrot_pipelines.planogram.comparison.rules

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-pipelines/src/parrot_pipelines/planogram/comparison/rules.py)

Evidence-only evaluation of bound planogram rules.

## Alias `APPEARANCE_UNDETERMINED`

Re-exported from [`parrot_pipelines.planogram.contracts.APPEARANCE_UNDETERMINED`](ref:parrot_pipelines.planogram.contracts).

## Alias `CycleContext`

Re-exported from [`parrot_pipelines.planogram.contracts.CycleContext`](ref:parrot_pipelines.planogram.contracts).

## Alias `FixtureMembership`

Re-exported from [`parrot_pipelines.planogram.contracts.FixtureMembership`](ref:parrot_pipelines.planogram.contracts).

## Alias `Identification`

Re-exported from [`parrot_pipelines.planogram.contracts.Identification`](ref:parrot_pipelines.planogram.contracts).

## Alias `IdentificationResult`

Re-exported from [`parrot_pipelines.planogram.contracts.IdentificationResult`](ref:parrot_pipelines.planogram.contracts).

## Alias `ImageRegistration`

Re-exported from [`parrot_pipelines.planogram.comparison.registration.ImageRegistration`](ref:parrot_pipelines.planogram.comparison.registration).

## Alias `ObservationRef`

Re-exported from [`parrot_pipelines.planogram.contracts.ObservationRef`](ref:parrot_pipelines.planogram.contracts).

## Alias `ObservationSource`

Re-exported from [`parrot_pipelines.planogram.contracts.ObservationSource`](ref:parrot_pipelines.planogram.contracts).

## Alias `PerceptionResult`

Re-exported from [`parrot_pipelines.planogram.contracts.PerceptionResult`](ref:parrot_pipelines.planogram.contracts).

## Alias `RuleBinding`

Re-exported from [`parrot_pipelines.planogram.comparison.definition.RuleBinding`](ref:parrot_pipelines.planogram.comparison.definition).

## Alias `RuleObservation`

Re-exported from [`parrot_pipelines.planogram.contracts.RuleObservation`](ref:parrot_pipelines.planogram.contracts).

## Alias `RuleOutcome`

Re-exported from [`parrot_pipelines.planogram.contracts.RuleOutcome`](ref:parrot_pipelines.planogram.contracts).

## Alias `Shape`

Re-exported from [`parrot_pipelines.planogram.contracts.Shape`](ref:parrot_pipelines.planogram.contracts).

## Alias `ShapeKind`

Re-exported from [`parrot_pipelines.planogram.contracts.ShapeKind`](ref:parrot_pipelines.planogram.contracts).

## Alias `Slot`

Re-exported from [`parrot_pipelines.planogram.contracts.Slot`](ref:parrot_pipelines.planogram.contracts).

## Alias `SlotsDefinition`

Re-exported from [`parrot_pipelines.planogram.comparison.definition.SlotsDefinition`](ref:parrot_pipelines.planogram.comparison.definition).

## Attribute `ZONE_REGION_TARGET`

## Alias `ZoneDefinition`

Re-exported from [`parrot_pipelines.planogram.comparison.definition.ZoneDefinition`](ref:parrot_pipelines.planogram.comparison.definition).

## Alias `banded_zones`

Re-exported from [`parrot_pipelines.planogram.perception.bands.banded_zones`](ref:parrot_pipelines.planogram.perception.bands).

## Function `evaluate_rules`

Evaluate every bound rule from collected evidence only.

`evaluate_rules(perceptions: Sequence[PerceptionResult], identifications: Sequence[IdentificationResult], registrations: Sequence[ImageRegistration], ctx: CycleContext) -> Dict[str, RuleOutcome]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `perceptions` | `Sequence[PerceptionResult]` |  |  |
| `identifications` | `Sequence[IdentificationResult]` |  |  |
| `registrations` | `Sequence[ImageRegistration]` |  |  |
| `ctx` | `CycleContext` |  |  |

Returns: `Dict[str, RuleOutcome]`

## Attribute `logger`

## Function `match_zone`

Match one definition zone to at most one observed zone in one image.

`match_zone(zone: ZoneDefinition, perception: PerceptionResult, definition: SlotsDefinition, selectors: Sequence[object]) -> Tuple[Optional[Shape], str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `zone` | `ZoneDefinition` |  |  |
| `perception` | `PerceptionResult` |  |  |
| `definition` | `SlotsDefinition` |  |  |
| `selectors` | `Sequence[object]` |  |  |

Returns: `Tuple[Optional[Shape], str]`

## Function `normalize_text`

Normalize OCR text using the ProductOnShelves comparison semantics.

`normalize_text(text: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `str`

## Alias `slot_above`

Re-exported from [`parrot_pipelines.planogram.comparison.tags.slot_above`](ref:parrot_pipelines.planogram.comparison.tags).

## Alias `tag_price`

Re-exported from [`parrot_pipelines.planogram.comparison.tags.tag_price`](ref:parrot_pipelines.planogram.comparison.tags).

## Alias `tag_text`

Re-exported from [`parrot_pipelines.planogram.comparison.tags.tag_text`](ref:parrot_pipelines.planogram.comparison.tags).

## Function `visual_feature_match`

Calculate visual-feature similarity using the ProductOnShelves semantics.

`visual_feature_match(expected: Sequence[str], detected: Sequence[str]) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `expected` | `Sequence[str]` |  |  |
| `detected` | `Sequence[str]` |  |  |

Returns: `float`
