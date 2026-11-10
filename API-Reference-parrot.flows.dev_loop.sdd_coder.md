# parrot.flows.dev_loop.sdd_coder

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/sdd_coder/__init__.py)

`sdd_coder` — orchestration kernel behind the `parrot-sdd-coder` MCP server (FEAT-549).

Composes the FEAT-323 dev-loop primitives (TaskScheduler, SubWorktreeManager,
build_dispatcher) so the interactive `sdd-worker` can run one task per seat in
parallel. Import from submodules only (see agent_pool.py module docstring).

Public names are resolved lazily (PEP 562) so that importing one submodule (e.g. ``fidelity`` or
``checkpoint``) does not load the roster, the engine or navconfig (FEAT-633 R9).

## Alias `AttemptRecord`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.AttemptRecord`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `AttemptTelemetryCollector`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.engine.AttemptTelemetryCollector`](API-Reference-parrot.flows.dev_loop.sdd_coder.engine).

## Alias `ChunkAssigner`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.roster.ChunkAssigner`](API-Reference-parrot.flows.dev_loop.sdd_coder.roster).

## Alias `CleanupReport`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CleanupReport`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `CoderCleanupArgs`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderCleanupArgs`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `CoderError`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderError`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `CoderFailure`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.engine.CoderFailure`](API-Reference-parrot.flows.dev_loop.sdd_coder.engine).

## Alias `CoderJob`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderJob`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `CoderMergeArgs`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderMergeArgs`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `CoderPlan`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderPlan`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `CoderPlanArgs`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderPlanArgs`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `CoderPrepareNativeArgs`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderPrepareNativeArgs`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `CoderResult`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderResult`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `CoderRunChunkArgs`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderRunChunkArgs`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `CoderStatusArgs`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderStatusArgs`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `CoderWaitArgs`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderWaitArgs`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `ERROR_CODES`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.ERROR_CODES`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `NativePrep`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.NativePrep`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `OrphanBranch`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.OrphanBranch`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `PlanChunk`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.PlanChunk`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `PlannedTask`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.PlannedTask`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `RosterConfig`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.RosterConfig`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `RosterProbe`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.roster.RosterProbe`](API-Reference-parrot.flows.dev_loop.sdd_coder.roster).

## Alias `RosterSeat`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.RosterSeat`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `SddCoderEngine`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.engine.SddCoderEngine`](API-Reference-parrot.flows.dev_loop.sdd_coder.engine).

## Alias `SddCoderToolkit`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.toolkit.SddCoderToolkit`](API-Reference-parrot.flows.dev_loop.sdd_coder.toolkit).

## Alias `SeatKind`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.SeatKind`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `SeatProbeResult`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.SeatProbeResult`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `TaskOutcome`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.TaskOutcome`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `TaskResult`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.TaskResult`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `available_seats`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.roster.available_seats`](API-Reference-parrot.flows.dev_loop.sdd_coder.roster).
