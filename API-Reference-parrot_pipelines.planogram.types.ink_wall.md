# parrot_pipelines.planogram.types.ink_wall

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-pipelines/src/parrot_pipelines/planogram/types/ink_wall.py)

InkWall — price-tag anchored planogram type composed from the shared cycle stages (FEAT-574, FEAT-612).

## Class `InkWall`

Price-tag anchored type: shared perceive/identify/compare plus ink price notes and verify pass.

### Method `InkWall.default_layout_profile`

Return a fresh ink-wall profile; never retailer product names, counts or shared mutable defaults.

`default_layout_profile() -> LayoutProfile`

Returns: `LayoutProfile`

### Method `InkWall.perceive`

Compose shared perception and type-specific observed geometry only.

`perceive(image: Image.Image, image_id: str, ctx: CycleContext) -> PerceptionResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Image.Image` |  |  |
| `image_id` | `str` |  |  |
| `ctx` | `CycleContext` |  |  |

Returns: `PerceptionResult`

### Method `InkWall.identify`

Compose shared OCR/vision/evidence collection, the neighbour-spill guard, then the optional verify pass.

`identify(image: Image.Image, perception: PerceptionResult, ctx: CycleContext) -> IdentificationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Image.Image` |  |  |
| `perception` | `PerceptionResult` |  |  |
| `ctx` | `CycleContext` |  |  |

Returns: `IdentificationResult`

### Method `InkWall.compare`

Run deterministic comparison on registrable ink slots, then append price notes (no I/O).

`compare(perceptions: Sequence[PerceptionResult], identifications: Sequence[IdentificationResult], ctx: CycleContext) -> ComparisonResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `perceptions` | `Sequence[PerceptionResult]` |  |  |
| `identifications` | `Sequence[IdentificationResult]` |  |  |
| `ctx` | `CycleContext` |  |  |

Returns: `ComparisonResult`

## Alias `resolve_identity`

Re-exported from [`parrot_pipelines.planogram.comparison.identity.resolve_identity`](API-Reference-parrot_pipelines.planogram.comparison.identity).
