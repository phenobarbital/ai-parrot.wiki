# parrot_pipelines.planogram.stages.compare

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-pipelines/src/parrot_pipelines/planogram/stages/compare.py)

Shared deterministic comparison stage for planogram observations.

## Alias `ComparisonResult`

Re-exported from [`parrot_pipelines.planogram.contracts.ComparisonResult`](ref:parrot_pipelines.planogram.contracts).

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

## Alias `PerceptionResult`

Re-exported from [`parrot_pipelines.planogram.contracts.PerceptionResult`](ref:parrot_pipelines.planogram.contracts).

## Attribute `REFERENCE_EVIDENCE_PREFIX`

## Attribute `SURPLUS_EVIDENCE`

## Alias `Shape`

Re-exported from [`parrot_pipelines.planogram.contracts.Shape`](ref:parrot_pipelines.planogram.contracts).

## Alias `Slot`

Re-exported from [`parrot_pipelines.planogram.contracts.Slot`](ref:parrot_pipelines.planogram.contracts).

## Alias `SlotsDefinition`

Re-exported from [`parrot_pipelines.planogram.comparison.definition.SlotsDefinition`](ref:parrot_pipelines.planogram.comparison.definition).

## Attribute `TEXT_EVIDENCE_PREFIX`

## Alias `build_slot_presence`

Re-exported from [`parrot_pipelines.planogram.comparison.presence.build_slot_presence`](ref:parrot_pipelines.planogram.comparison.presence).

## Function `canonicalise`

Canonicalize a read to one catalogue id, or retain unresolved candidates.

Printed text decides first; a matched reference image decides only what the text left open.

`canonicalise(identification: Identification, definition: SlotsDefinition, ctx: CycleContext) -> Identification`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `identification` | `Identification` |  |  |
| `definition` | `SlotsDefinition` |  |  |
| `ctx` | `CycleContext` |  |  |

Returns: `Identification`

## Function `compare_observations`

Canonicalize, register, merge, evaluate, score, summarize, and project observations.

`compare_observations(perceptions: Sequence[PerceptionResult], identifications: Sequence[IdentificationResult], ctx: CycleContext, description: PlanogramDescription) -> ComparisonResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `perceptions` | `Sequence[PerceptionResult]` |  |  |
| `identifications` | `Sequence[IdentificationResult]` |  |  |
| `ctx` | `CycleContext` |  |  |
| `description` | `PlanogramDescription` |  |  |

Returns: `ComparisonResult`

## Alias `effective_reporting`

Re-exported from [`parrot_pipelines.planogram.comparison.definition.effective_reporting`](ref:parrot_pipelines.planogram.comparison.definition).

## Alias `evaluate_rules`

Re-exported from [`parrot_pipelines.planogram.comparison.rules.evaluate_rules`](ref:parrot_pipelines.planogram.comparison.rules).

## Alias `finalize_comparison`

Re-exported from [`parrot_pipelines.planogram.comparison.projection.finalize_comparison`](ref:parrot_pipelines.planogram.comparison.projection).

## Attribute `logger`

## Alias `merge_positions`

Re-exported from [`parrot_pipelines.planogram.comparison.scoring.merge_positions`](ref:parrot_pipelines.planogram.comparison.scoring).

## Alias `names_product`

Re-exported from [`parrot_pipelines.planogram.comparison.identity.names_product`](ref:parrot_pipelines.planogram.comparison.identity).

## Alias `project_compliance`

Re-exported from [`parrot_pipelines.planogram.comparison.projection.project_compliance`](ref:parrot_pipelines.planogram.comparison.projection).

## Alias `register_image`

Re-exported from [`parrot_pipelines.planogram.comparison.registration.register_image`](ref:parrot_pipelines.planogram.comparison.registration).

## Function `registrable_slots`

Return on-fixture slots in rows carrying reliable evidence.

`registrable_slots(perception: PerceptionResult, added: Sequence[Shape], idents: Sequence[Identification], ctx: CycleContext) -> List[Slot]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `perception` | `PerceptionResult` |  |  |
| `added` | `Sequence[Shape]` |  |  |
| `idents` | `Sequence[Identification]` |  |  |
| `ctx` | `CycleContext` |  |  |

Returns: `List[Slot]`

## Alias `resolve_identity`

Re-exported from [`parrot_pipelines.planogram.comparison.identity.resolve_identity`](ref:parrot_pipelines.planogram.comparison.identity).

## Alias `score_shelves`

Re-exported from [`parrot_pipelines.planogram.comparison.scoring.score_shelves`](ref:parrot_pipelines.planogram.comparison.scoring).

## Alias `summarize`

Re-exported from [`parrot_pipelines.planogram.comparison.scoring.summarize`](ref:parrot_pipelines.planogram.comparison.scoring).
