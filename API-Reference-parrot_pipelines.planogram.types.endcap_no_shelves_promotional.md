# parrot_pipelines.planogram.types.endcap_no_shelves_promotional

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-pipelines/src/parrot_pipelines/planogram/types/endcap_no_shelves_promotional.py)

EndcapNoShelvesPromotional on the shared planogram cycle (FEAT-612).

Configured promotional zones are perceived, identified, and compared by the shared cycle stages.
This type supplies only provisional zone profiles and the compatibility defaults required by the
current orchestrator.

## Alias `AbstractPlanogramType`

Re-exported from [`parrot_pipelines.planogram.types.abstract.AbstractPlanogramType`](API-Reference-parrot_pipelines.planogram.types.abstract).

## Alias `AnchorRule`

Re-exported from [`parrot_pipelines.planogram.perception.slots.AnchorRule`](API-Reference-parrot_pipelines.planogram.perception.slots).

## Alias `ComparisonResult`

Re-exported from [`parrot_pipelines.planogram.contracts.ComparisonResult`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `CycleContext`

Re-exported from [`parrot_pipelines.planogram.contracts.CycleContext`](API-Reference-parrot_pipelines.planogram.contracts).

## Class `EndcapNoShelvesPromotional`

Shelf-less promotional endcap: configured zones, text, and illumination.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `requires_slots_definition` | `bool` |  |
| `uses_enhanced_image` | `bool` |  |
| `min_usable_shapes` | `int` |  |

### Method `EndcapNoShelvesPromotional.default_layout_profile`

Return fresh provisional zone defaults for full-image CV perception.

`default_layout_profile() -> LayoutProfile`

Returns: `LayoutProfile`

### Method `EndcapNoShelvesPromotional.perceive`

Delegate perception to the shared CV stage.

`perceive(image: Image.Image, image_id: str, ctx: CycleContext) -> PerceptionResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Image.Image` |  |  |
| `image_id` | `str` |  |  |
| `ctx` | `CycleContext` |  |  |

Returns: `PerceptionResult`

### Method `EndcapNoShelvesPromotional.identify`

Delegate OCR, vision identification, and neutral evidence collection.

`identify(image: Image.Image, perception: PerceptionResult, ctx: CycleContext) -> IdentificationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Image.Image` |  |  |
| `perception` | `PerceptionResult` |  |  |
| `ctx` | `CycleContext` |  |  |

Returns: `IdentificationResult`

### Method `EndcapNoShelvesPromotional.compare`

Delegate deterministic comparison without provider calls or I/O.

`compare(perceptions: Sequence[PerceptionResult], identifications: Sequence[IdentificationResult], ctx: CycleContext) -> ComparisonResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `perceptions` | `Sequence[PerceptionResult]` |  |  |
| `identifications` | `Sequence[IdentificationResult]` |  |  |
| `ctx` | `CycleContext` |  |  |

Returns: `ComparisonResult`

## Alias `IdentificationResult`

Re-exported from [`parrot_pipelines.planogram.contracts.IdentificationResult`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `IdentifyStrategy`

Re-exported from [`parrot_pipelines.planogram.contracts.IdentifyStrategy`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `LayoutProfile`

Re-exported from [`parrot_pipelines.planogram.layout.LayoutProfile`](API-Reference-parrot_pipelines.planogram.layout).

## Alias `PerceptionResult`

Re-exported from [`parrot_pipelines.planogram.contracts.PerceptionResult`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `ShapeKind`

Re-exported from [`parrot_pipelines.planogram.contracts.ShapeKind`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `ShapeProfile`

Re-exported from [`parrot_pipelines.planogram.perception.profiles.ShapeProfile`](API-Reference-parrot_pipelines.planogram.perception.profiles).

## Alias `compare_observations`

Re-exported from [`parrot_pipelines.planogram.stages.compare.compare_observations`](API-Reference-parrot_pipelines.planogram.stages.compare).

## Alias `identify_image`

Re-exported from [`parrot_pipelines.planogram.stages.identify.identify_image`](API-Reference-parrot_pipelines.planogram.stages.identify).

## Alias `perceive_image`

Re-exported from [`parrot_pipelines.planogram.stages.perceive.perceive_image`](API-Reference-parrot_pipelines.planogram.stages.perceive).
