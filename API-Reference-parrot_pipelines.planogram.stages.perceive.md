# parrot_pipelines.planogram.stages.perceive

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-pipelines/src/parrot_pipelines/planogram/stages/perceive.py)

Stage 1: configured perception and the shared geometry tail reused by the fallback (FEAT-612).

## Alias `AnchorRule`

Re-exported from [`parrot_pipelines.planogram.perception.slots.AnchorRule`](API-Reference-parrot_pipelines.planogram.perception.slots).

## Alias `CycleContext`

Re-exported from [`parrot_pipelines.planogram.contracts.CycleContext`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `FixtureMembership`

Re-exported from [`parrot_pipelines.planogram.contracts.FixtureMembership`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `GENERIC_DETECTION_PROMPT`

Re-exported from [`parrot_pipelines.planogram.identification.detector.GENERIC_DETECTION_PROMPT`](API-Reference-parrot_pipelines.planogram.identification.detector).

## Alias `LayoutProfile`

Re-exported from [`parrot_pipelines.planogram.layout.LayoutProfile`](API-Reference-parrot_pipelines.planogram.layout).

## Alias `OUTSIDE_FIXTURE_EVIDENCE`

Re-exported from [`parrot_pipelines.planogram.perception.bands.OUTSIDE_FIXTURE_EVIDENCE`](API-Reference-parrot_pipelines.planogram.perception.bands).

## Alias `ObservationSource`

Re-exported from [`parrot_pipelines.planogram.contracts.ObservationSource`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `PerceptionResult`

Re-exported from [`parrot_pipelines.planogram.contracts.PerceptionResult`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `SELECTOR_EVIDENCE_PREFIX`

Re-exported from [`parrot_pipelines.planogram.perception.bands.SELECTOR_EVIDENCE_PREFIX`](API-Reference-parrot_pipelines.planogram.perception.bands).

## Alias `Shape`

Re-exported from [`parrot_pipelines.planogram.contracts.Shape`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `ShapeCandidate`

Re-exported from [`parrot_pipelines.planogram.perception.profiles.ShapeCandidate`](API-Reference-parrot_pipelines.planogram.perception.profiles).

## Alias `ShapeKind`

Re-exported from [`parrot_pipelines.planogram.contracts.ShapeKind`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `ShapeProfile`

Re-exported from [`parrot_pipelines.planogram.perception.profiles.ShapeProfile`](API-Reference-parrot_pipelines.planogram.perception.profiles).

## Alias `ZoneSelector`

Re-exported from [`parrot_pipelines.planogram.layout.ZoneSelector`](API-Reference-parrot_pipelines.planogram.layout).

## Alias `assign_bands`

Re-exported from [`parrot_pipelines.planogram.perception.bands.assign_bands`](API-Reference-parrot_pipelines.planogram.perception.bands).

## Alias `assign_membership`

Re-exported from [`parrot_pipelines.planogram.perception.membership.assign_membership`](API-Reference-parrot_pipelines.planogram.perception.membership).

## Alias `build_slots`

Re-exported from [`parrot_pipelines.planogram.perception.slots.build_slots`](API-Reference-parrot_pipelines.planogram.perception.slots).

## Alias `candidate_shape_id`

Re-exported from [`parrot_pipelines.planogram.perception.slots.candidate_shape_id`](API-Reference-parrot_pipelines.planogram.perception.slots).

## Alias `centre_bands`

Re-exported from [`parrot_pipelines.planogram.perception.shelf_rows.centre_bands`](API-Reference-parrot_pipelines.planogram.perception.shelf_rows).

## Function `count_usable_targets`

Count only on-fixture targets relevant to the anchor or zone strategy.

`count_usable_targets(perception: PerceptionResult, profile: LayoutProfile) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `perception` | `PerceptionResult` |  |  |
| `profile` | `LayoutProfile` |  |  |

Returns: `int`

## Alias `dedupe_anchors`

Re-exported from [`parrot_pipelines.planogram.perception.shelf_rows.dedupe_anchors`](API-Reference-parrot_pipelines.planogram.perception.shelf_rows).

## Alias `detect_shelf_edges`

Re-exported from [`parrot_pipelines.planogram.perception.rows.detect_shelf_edges`](API-Reference-parrot_pipelines.planogram.perception.rows).

## Alias `fit_rows`

Re-exported from [`parrot_pipelines.planogram.perception.shelf_rows.fit_rows`](API-Reference-parrot_pipelines.planogram.perception.shelf_rows).

## Alias `group_rows`

Re-exported from [`parrot_pipelines.planogram.perception.rows.group_rows`](API-Reference-parrot_pipelines.planogram.perception.rows).

## Alias `llm_detect_shapes`

Re-exported from [`parrot_pipelines.planogram.identification.detector.llm_detect_shapes`](API-Reference-parrot_pipelines.planogram.identification.detector).

## Attribute `logger`

## Function `perceive_image`

Run configured perception only; automatic fallback remains orchestrator-owned.

`perceive_image(image: Image.Image, image_id: str, ctx: CycleContext) -> PerceptionResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Image.Image` |  |  |
| `image_id` | `str` |  |  |
| `ctx` | `CycleContext` |  |  |

Returns: `PerceptionResult`

## Alias `propose_shapes`

Re-exported from [`parrot_pipelines.planogram.perception.shapes.propose_shapes`](API-Reference-parrot_pipelines.planogram.perception.shapes).

## Function `rebuild_geometry`

Rebuild rows, slots, zones and membership from replacement source-pixel shapes.

`rebuild_geometry(image: Image.Image, shapes: Sequence[Shape], image_id: str, ctx: CycleContext, *, detection_source: str) -> PerceptionResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Image.Image` |  |  |
| `shapes` | `Sequence[Shape]` |  |  |
| `image_id` | `str` |  |  |
| `ctx` | `CycleContext` |  |  |
| `detection_source` | `str` |  |  |

Returns: `PerceptionResult`

## Alias `usable_shapes`

Re-exported from [`parrot_pipelines.planogram.perception.membership.usable_shapes`](API-Reference-parrot_pipelines.planogram.perception.membership).
