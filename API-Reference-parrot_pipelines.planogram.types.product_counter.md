# parrot_pipelines.planogram.types.product_counter

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-pipelines/src/parrot_pipelines/planogram/types/product_counter.py)

ProductCounter — product-on-counter displays on the shared cycle (FEAT-612).

Products are expected facings; the promotional background and the information label are configured zones.
Scores use the shared product/text/visual weighting with the configured ``ShelfConfig`` weights.

## Alias `AbstractPlanogramType`

Re-exported from [`parrot_pipelines.planogram.types.abstract.AbstractPlanogramType`](API-Reference-parrot_pipelines.planogram.types.abstract).

## Alias `AnchorRule`

Re-exported from [`parrot_pipelines.planogram.perception.slots.AnchorRule`](API-Reference-parrot_pipelines.planogram.perception.slots).

## Alias `ComparisonResult`

Re-exported from [`parrot_pipelines.planogram.contracts.ComparisonResult`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `CycleContext`

Re-exported from [`parrot_pipelines.planogram.contracts.CycleContext`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `IdentificationResult`

Re-exported from [`parrot_pipelines.planogram.contracts.IdentificationResult`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `IdentifyStrategy`

Re-exported from [`parrot_pipelines.planogram.contracts.IdentifyStrategy`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `LayoutProfile`

Re-exported from [`parrot_pipelines.planogram.layout.LayoutProfile`](API-Reference-parrot_pipelines.planogram.layout).

## Alias `PerceptionResult`

Re-exported from [`parrot_pipelines.planogram.contracts.PerceptionResult`](API-Reference-parrot_pipelines.planogram.contracts).

## Class `ProductCounter`

Counter/podium display: products as facings, background and information label as zones.

Legacy ``planogram_config["scoring_weights"]`` is accepted and ignored; the config converter maps it to
``ShelfConfig`` weights, which the shared scorer applies.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `requires_slots_definition` | `bool` |  |
| `uses_enhanced_image` | `bool` |  |
| `min_usable_shapes` | `int` |  |

### Method `ProductCounter.default_layout_profile`

Body + zone profiles, shape-is-slot, full image, CV first, threshold 1 (spec §2 defaults table).

`default_layout_profile() -> LayoutProfile`

Returns: `LayoutProfile` — A fresh profile with a neutral, non-mandatory descriptor vocabulary.

### Method `ProductCounter.perceive`

Shared CV perception (product bodies + zones) with ``ctx.layout``.

`perceive(image: Image.Image, image_id: str, ctx: CycleContext) -> PerceptionResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Image.Image` |  |  |
| `image_id` | `str` |  |  |
| `ctx` | `CycleContext` |  |  |

Returns: `PerceptionResult`

### Method `ProductCounter.identify`

Shared OCR/vision identification plus neutral zone evidence.

`identify(image: Image.Image, perception: PerceptionResult, ctx: CycleContext) -> IdentificationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Image.Image` |  |  |
| `perception` | `PerceptionResult` |  |  |
| `ctx` | `CycleContext` |  |  |

Returns: `IdentificationResult`

### Method `ProductCounter.compare`

Deterministic facing + zone comparison with configured weights; no provider call.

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

## Alias `compare_observations`

Re-exported from [`parrot_pipelines.planogram.stages.compare.compare_observations`](API-Reference-parrot_pipelines.planogram.stages.compare).

## Alias `identify_image`

Re-exported from [`parrot_pipelines.planogram.stages.identify.identify_image`](API-Reference-parrot_pipelines.planogram.stages.identify).

## Alias `perceive_image`

Re-exported from [`parrot_pipelines.planogram.stages.perceive.perceive_image`](API-Reference-parrot_pipelines.planogram.stages.perceive).

## Alias `resolve_layout_profile`

Re-exported from [`parrot_pipelines.planogram.layout.resolve_layout_profile`](API-Reference-parrot_pipelines.planogram.layout).
