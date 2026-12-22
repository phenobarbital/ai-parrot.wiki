# parrot_pipelines.planogram.types.product_on_shelves

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-pipelines/src/parrot_pipelines/planogram/types/product_on_shelves.py)

ProductOnShelves — shelved-product planogram type composed from the shared cycle stages (FEAT-574, FEAT-612).

Perception, identification and comparison come from ``planogram/stages``; this type contributes its
provisional CV defaults and fact-tag corroboration of observed, occupied slots.

## Alias `AbstractPlanogramType`

Re-exported from [`parrot_pipelines.planogram.types.abstract.AbstractPlanogramType`](API-Reference-parrot_pipelines.planogram.types.abstract).

## Alias `AnchorRule`

Re-exported from [`parrot_pipelines.planogram.perception.slots.AnchorRule`](API-Reference-parrot_pipelines.planogram.perception.slots).

## Alias `ComparisonResult`

Re-exported from [`parrot_pipelines.planogram.contracts.ComparisonResult`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `CycleContext`

Re-exported from [`parrot_pipelines.planogram.contracts.CycleContext`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `FixtureMembership`

Re-exported from [`parrot_pipelines.planogram.contracts.FixtureMembership`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `Identification`

Re-exported from [`parrot_pipelines.planogram.contracts.Identification`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `IdentificationResult`

Re-exported from [`parrot_pipelines.planogram.contracts.IdentificationResult`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `IdentifyStrategy`

Re-exported from [`parrot_pipelines.planogram.contracts.IdentifyStrategy`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `LayoutProfile`

Re-exported from [`parrot_pipelines.planogram.layout.LayoutProfile`](API-Reference-parrot_pipelines.planogram.layout).

## Alias `PerceptionResult`

Re-exported from [`parrot_pipelines.planogram.contracts.PerceptionResult`](API-Reference-parrot_pipelines.planogram.contracts).

## Class `ProductOnShelves`

Shelved products: shared perceive/identify/compare plus fact-tag corroboration.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `identify_strategy` | `IdentifyStrategy` |  |
| `requires_slots_definition` | `bool` |  |
| `min_usable_shapes` | `int` |  |
| `uses_enhanced_image` | `bool` |  |

### Method `ProductOnShelves.default_layout_profile`

Return a fresh profile with no retailer-specific expectations.

`default_layout_profile() -> LayoutProfile`

Returns: `LayoutProfile`

### Method `ProductOnShelves.perceive`

Compose shared perception with the resolved type profile.

`perceive(image: Image.Image, image_id: str, ctx: CycleContext) -> PerceptionResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Image.Image` |  |  |
| `image_id` | `str` |  |  |
| `ctx` | `CycleContext` |  |  |

Returns: `PerceptionResult`

### Method `ProductOnShelves.identify`

Compose shared OCR, vision and rule-evidence collection.

`identify(image: Image.Image, perception: PerceptionResult, ctx: CycleContext) -> IdentificationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Image.Image` |  |  |
| `perception` | `PerceptionResult` |  |  |
| `ctx` | `CycleContext` |  |  |

Returns: `IdentificationResult`

### Method `ProductOnShelves.compare`

Run deterministic comparison after fact-tag evidence corroboration.

`compare(perceptions: Sequence[PerceptionResult], identifications: Sequence[IdentificationResult], ctx: CycleContext) -> ComparisonResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `perceptions` | `Sequence[PerceptionResult]` |  |  |
| `identifications` | `Sequence[IdentificationResult]` |  |  |
| `ctx` | `CycleContext` |  |  |

Returns: `ComparisonResult`

## Alias `ReportingPolicy`

Re-exported from [`parrot_pipelines.planogram.comparison.definition.ReportingPolicy`](API-Reference-parrot_pipelines.planogram.comparison.definition).

## Alias `ShapeKind`

Re-exported from [`parrot_pipelines.planogram.contracts.ShapeKind`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `ShapeProfile`

Re-exported from [`parrot_pipelines.planogram.perception.profiles.ShapeProfile`](API-Reference-parrot_pipelines.planogram.perception.profiles).

## Alias `Slot`

Re-exported from [`parrot_pipelines.planogram.contracts.Slot`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `SlotsDefinition`

Re-exported from [`parrot_pipelines.planogram.comparison.definition.SlotsDefinition`](API-Reference-parrot_pipelines.planogram.comparison.definition).

## Alias `compare_observations`

Re-exported from [`parrot_pipelines.planogram.stages.compare.compare_observations`](API-Reference-parrot_pipelines.planogram.stages.compare).

## Alias `identify_image`

Re-exported from [`parrot_pipelines.planogram.stages.identify.identify_image`](API-Reference-parrot_pipelines.planogram.stages.identify).

## Alias `perceive_image`

Re-exported from [`parrot_pipelines.planogram.stages.perceive.perceive_image`](API-Reference-parrot_pipelines.planogram.stages.perceive).

## Alias `resolve_layout_profile`

Re-exported from [`parrot_pipelines.planogram.layout.resolve_layout_profile`](API-Reference-parrot_pipelines.planogram.layout).

## Alias `slot_above`

Re-exported from [`parrot_pipelines.planogram.comparison.tags.slot_above`](API-Reference-parrot_pipelines.planogram.comparison.tags).

## Alias `tag_text`

Re-exported from [`parrot_pipelines.planogram.comparison.tags.tag_text`](API-Reference-parrot_pipelines.planogram.comparison.tags).
