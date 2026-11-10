# parrot_pipelines.planogram.types.endcap_backlit_multitier

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-pipelines/src/parrot_pipelines/planogram/types/endcap_backlit_multitier.py)

EndcapBacklitMultitier — backlit header + product shelves composed from the shared cycle stages (FEAT-612).

Perception, identification and comparison come from ``planogram/stages``; this type contributes its
defaults and keeps fact tags out of product counts. Header backlight and campaign text are bound rules
decided from rule evidence, never from an LLM call during comparison.

## Alias `AbstractPlanogramType`

Re-exported from [`parrot_pipelines.planogram.types.abstract.AbstractPlanogramType`](API-Reference-parrot_pipelines.planogram.types.abstract).

## Alias `AnchorRule`

Re-exported from [`parrot_pipelines.planogram.perception.slots.AnchorRule`](API-Reference-parrot_pipelines.planogram.perception.slots).

## Alias `ComparisonResult`

Re-exported from [`parrot_pipelines.planogram.contracts.ComparisonResult`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `CycleContext`

Re-exported from [`parrot_pipelines.planogram.contracts.CycleContext`](API-Reference-parrot_pipelines.planogram.contracts).

## Class `EndcapBacklitMultitier`

Backlit header + product shelves: shared perceive/identify/compare; fact tags never count as products.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `identify_strategy` | `IdentifyStrategy` |  |
| `requires_slots_definition` | `bool` |  |
| `min_usable_shapes` | `int` |  |
| `uses_enhanced_image` | `bool` |  |

### Method `EndcapBacklitMultitier.default_layout_profile`

Return a fresh profile; never retailer product names, expected counts or shared mutable defaults.

`default_layout_profile() -> LayoutProfile`

Returns: `LayoutProfile`

### Method `EndcapBacklitMultitier.perceive`

Compose shared perception and type-specific observed geometry only.

`perceive(image: Image.Image, image_id: str, ctx: CycleContext) -> PerceptionResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Image.Image` |  |  |
| `image_id` | `str` |  |  |
| `ctx` | `CycleContext` |  |  |

Returns: `PerceptionResult`

### Method `EndcapBacklitMultitier.identify`

Compose shared OCR/vision/evidence collection; drop any claim on a fact tag.

`identify(image: Image.Image, perception: PerceptionResult, ctx: CycleContext) -> IdentificationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Image.Image` |  |  |
| `perception` | `PerceptionResult` |  |  |
| `ctx` | `CycleContext` |  |  |

Returns: `IdentificationResult`

### Method `EndcapBacklitMultitier.compare`

Run deterministic comparison and the type's evidence-based rule projection.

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

## Alias `ReportingPolicy`

Re-exported from [`parrot_pipelines.planogram.comparison.definition.ReportingPolicy`](API-Reference-parrot_pipelines.planogram.comparison.definition).

## Alias `Shape`

Re-exported from [`parrot_pipelines.planogram.contracts.Shape`](API-Reference-parrot_pipelines.planogram.contracts).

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

## Alias `rebuild_geometry`

Re-exported from [`parrot_pipelines.planogram.stages.perceive.rebuild_geometry`](API-Reference-parrot_pipelines.planogram.stages.perceive).

## Alias `resolve_layout_profile`

Re-exported from [`parrot_pipelines.planogram.layout.resolve_layout_profile`](API-Reference-parrot_pipelines.planogram.layout).
