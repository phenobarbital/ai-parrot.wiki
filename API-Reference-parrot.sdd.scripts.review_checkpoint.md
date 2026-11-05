# parrot.sdd.scripts.review_checkpoint

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/sdd/scripts/review_checkpoint.py)

Prepare or validate the durable review handoff from authoritative local state.

Spec `sdd/specs/sdd-execution-optimization.spec.md` (FEAT-584), module M4
(R5 "Checkpoint antes del code reviewer"). Every fact this CLI reports comes
from durable, on-disk state (the settlement `end_execution` published, the
per-spec index/spec/convention files, and `git`) -- never from an in-memory
engine table, and never from a SHA the caller supplies: `prepare` always
resolves HEAD/branch/base SHA locally via `git`.

## Alias `CheckpointBusyError`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.checkpoint.CheckpointBusyError`](API-Reference-parrot.flows.dev_loop.sdd_coder.checkpoint).

## Alias `CheckpointError`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.checkpoint.CheckpointError`](API-Reference-parrot.flows.dev_loop.sdd_coder.checkpoint).

## Alias `CheckpointIncompleteError`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.checkpoint.CheckpointIncompleteError`](API-Reference-parrot.flows.dev_loop.sdd_coder.checkpoint).

## Alias `CheckpointStaleError`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.checkpoint.CheckpointStaleError`](API-Reference-parrot.flows.dev_loop.sdd_coder.checkpoint).

## Alias `ExecutionEvidenceStore`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.evidence.ExecutionEvidenceStore`](API-Reference-parrot.flows.dev_loop.sdd_coder.evidence).

## Alias `ReviewCheckpoint`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.optimization_models.ReviewCheckpoint`](API-Reference-parrot.flows.dev_loop.sdd_coder.optimization_models).

## Alias `load_review_checkpoint`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.checkpoint.load_review_checkpoint`](API-Reference-parrot.flows.dev_loop.sdd_coder.checkpoint).

## Function `main`

Prepare/validate: same codes and JSON output with a reference to the checkpoint.

Exit codes: 0 success, 1 operation error, 2 invalid input, 3 stale/busy.

`main(argv: list[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `list[str] \| None` | `None` |  |

Returns: `int`

## Alias `prepare_review_checkpoint`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.checkpoint.prepare_review_checkpoint`](API-Reference-parrot.flows.dev_loop.sdd_coder.checkpoint).

## Alias `resolve_durable_root`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.telemetry.resolve_durable_root`](API-Reference-parrot.flows.dev_loop.sdd_coder.telemetry).

## Alias `validate_review_checkpoint`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.checkpoint.validate_review_checkpoint`](API-Reference-parrot.flows.dev_loop.sdd_coder.checkpoint).
