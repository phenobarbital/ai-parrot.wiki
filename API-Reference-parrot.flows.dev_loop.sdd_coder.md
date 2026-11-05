# parrot.flows.dev_loop.sdd_coder

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/sdd_coder/__init__.py)

`sdd_coder` — orchestration kernel behind the `parrot-sdd-coder` MCP server (FEAT-549).

Composes the FEAT-323 dev-loop primitives (TaskScheduler, SubWorktreeManager,
build_dispatcher) so the interactive `sdd-worker` can run one task per seat in
parallel. Import from submodules only (see agent_pool.py module docstring).

Public names are resolved lazily (PEP 562) so that importing one submodule (e.g. ``fidelity`` or
``checkpoint``) does not load the roster, the engine or navconfig (FEAT-633 R9).

## Alias `AttemptRecord`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.AttemptRecord`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `AttemptTelemetryCollector`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.engine.AttemptTelemetryCollector`](ref:parrot.flows.dev_loop.sdd_coder.engine).

## Alias `ChunkAssigner`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.roster.ChunkAssigner`](ref:parrot.flows.dev_loop.sdd_coder.roster).

## Alias `CleanupReport`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CleanupReport`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `CoderCleanupArgs`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderCleanupArgs`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `CoderError`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderError`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `CoderFailure`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.engine.CoderFailure`](ref:parrot.flows.dev_loop.sdd_coder.engine).

## Alias `CoderJob`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderJob`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `CoderMergeArgs`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderMergeArgs`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `CoderPlan`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderPlan`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `CoderPlanArgs`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderPlanArgs`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `CoderPrepareNativeArgs`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderPrepareNativeArgs`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `CoderResult`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderResult`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `CoderRunChunkArgs`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderRunChunkArgs`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `CoderStatusArgs`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderStatusArgs`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `CoderWaitArgs`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderWaitArgs`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `ERROR_CODES`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.ERROR_CODES`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `NativePrep`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.NativePrep`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `OrphanBranch`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.OrphanBranch`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `PlanChunk`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.PlanChunk`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `PlannedTask`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.PlannedTask`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `RosterConfig`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.RosterConfig`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `RosterProbe`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.roster.RosterProbe`](ref:parrot.flows.dev_loop.sdd_coder.roster).

## Alias `RosterSeat`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.RosterSeat`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `SddCoderEngine`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.engine.SddCoderEngine`](ref:parrot.flows.dev_loop.sdd_coder.engine).

## Alias `SddCoderToolkit`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.toolkit.SddCoderToolkit`](ref:parrot.flows.dev_loop.sdd_coder.toolkit).

## Alias `SeatKind`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.SeatKind`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `SeatProbeResult`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.SeatProbeResult`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `TaskOutcome`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.TaskOutcome`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `TaskResult`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.TaskResult`](ref:parrot.flows.dev_loop.sdd_coder.models).

## Alias `available_seats`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.roster.available_seats`](ref:parrot.flows.dev_loop.sdd_coder.roster).
