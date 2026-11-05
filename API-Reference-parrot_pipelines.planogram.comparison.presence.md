# parrot_pipelines.planogram.comparison.presence

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-pipelines/src/parrot_pipelines/planogram/comparison/presence.py)

Pure reporting of expected model presence; scoring is intentionally unchanged.

## Alias `FacingDefinition`

Re-exported from [`parrot_pipelines.planogram.comparison.definition.FacingDefinition`](ref:parrot_pipelines.planogram.comparison.definition).

## Alias `FacingStatus`

Re-exported from [`parrot_pipelines.planogram.contracts.FacingStatus`](ref:parrot_pipelines.planogram.contracts).

## Alias `PositionResult`

Re-exported from [`parrot_pipelines.planogram.contracts.PositionResult`](ref:parrot_pipelines.planogram.contracts).

## Alias `ReportingPolicy`

Re-exported from [`parrot_pipelines.planogram.comparison.definition.ReportingPolicy`](ref:parrot_pipelines.planogram.comparison.definition).

## Alias `SlotPresence`

Re-exported from [`parrot_pipelines.planogram.contracts.SlotPresence`](ref:parrot_pipelines.planogram.contracts).

## Alias `SlotsDefinition`

Re-exported from [`parrot_pipelines.planogram.comparison.definition.SlotsDefinition`](ref:parrot_pipelines.planogram.comparison.definition).

## Function `build_slot_presence`

Group occupied-expected facings by shelf and position, preserving definition order.

`build_slot_presence(positions: Sequence[PositionResult], definition: SlotsDefinition, policy: ReportingPolicy) -> List[SlotPresence]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `positions` | `Sequence[PositionResult]` |  |  |
| `definition` | `SlotsDefinition` |  |  |
| `policy` | `ReportingPolicy` |  |  |

Returns: `List[SlotPresence]`

## Function `facing_presence`

Return found, misplaced and deciding confidence for one facing.

`facing_presence(position: Optional[PositionResult], policy: ReportingPolicy) -> Tuple[Optional[bool], bool, Optional[float]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `position` | `Optional[PositionResult]` |  |  |
| `policy` | `ReportingPolicy` |  |  |

Returns: `Tuple[Optional[bool], bool, Optional[float]]`
