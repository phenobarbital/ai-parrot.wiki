# parrot_pipelines.planogram.comparison.rules

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-pipelines/src/parrot_pipelines/planogram/comparison/rules.py)

Evidence-only evaluation of bound planogram rules.

## Alias `APPEARANCE_UNDETERMINED`

Re-exported from [`parrot_pipelines.planogram.contracts.APPEARANCE_UNDETERMINED`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `CycleContext`

Re-exported from [`parrot_pipelines.planogram.contracts.CycleContext`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `FixtureMembership`

Re-exported from [`parrot_pipelines.planogram.contracts.FixtureMembership`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `Identification`

Re-exported from [`parrot_pipelines.planogram.contracts.Identification`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `IdentificationResult`

Re-exported from [`parrot_pipelines.planogram.contracts.IdentificationResult`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `ImageRegistration`

Re-exported from [`parrot_pipelines.planogram.comparison.registration.ImageRegistration`](API-Reference-parrot_pipelines.planogram.comparison.registration).

## Alias `ObservationRef`

Re-exported from [`parrot_pipelines.planogram.contracts.ObservationRef`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `ObservationSource`

Re-exported from [`parrot_pipelines.planogram.contracts.ObservationSource`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `PerceptionResult`

Re-exported from [`parrot_pipelines.planogram.contracts.PerceptionResult`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `RuleBinding`

Re-exported from [`parrot_pipelines.planogram.comparison.definition.RuleBinding`](API-Reference-parrot_pipelines.planogram.comparison.definition).

## Alias `RuleObservation`

Re-exported from [`parrot_pipelines.planogram.contracts.RuleObservation`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `RuleOutcome`

Re-exported from [`parrot_pipelines.planogram.contracts.RuleOutcome`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `Shape`

Re-exported from [`parrot_pipelines.planogram.contracts.Shape`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `ShapeKind`

Re-exported from [`parrot_pipelines.planogram.contracts.ShapeKind`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `Slot`

Re-exported from [`parrot_pipelines.planogram.contracts.Slot`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `SlotsDefinition`

Re-exported from [`parrot_pipelines.planogram.comparison.definition.SlotsDefinition`](API-Reference-parrot_pipelines.planogram.comparison.definition).

## Attribute `ZONE_REGION_TARGET`

## Alias `ZoneDefinition`

Re-exported from [`parrot_pipelines.planogram.comparison.definition.ZoneDefinition`](API-Reference-parrot_pipelines.planogram.comparison.definition).

## Alias `banded_zones`

Re-exported from [`parrot_pipelines.planogram.perception.bands.banded_zones`](API-Reference-parrot_pipelines.planogram.perception.bands).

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

Re-exported from [`parrot_pipelines.planogram.comparison.tags.slot_above`](API-Reference-parrot_pipelines.planogram.comparison.tags).

## Alias `tag_price`

Re-exported from [`parrot_pipelines.planogram.comparison.tags.tag_price`](API-Reference-parrot_pipelines.planogram.comparison.tags).

## Alias `tag_text`

Re-exported from [`parrot_pipelines.planogram.comparison.tags.tag_text`](API-Reference-parrot_pipelines.planogram.comparison.tags).

## Function `visual_feature_match`

Calculate visual-feature similarity using the ProductOnShelves semantics.

`visual_feature_match(expected: Sequence[str], detected: Sequence[str]) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `expected` | `Sequence[str]` |  |  |
| `detected` | `Sequence[str]` |  |  |

Returns: `float`
