# parrot.sdd.scripts.review_checkpoint

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/sdd/scripts/review_checkpoint.py)

Prepare, validate, or record the durable review handoff from authoritative local state.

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

## Alias `EvidenceCorruptionError`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.evidence.EvidenceCorruptionError`](API-Reference-parrot.flows.dev_loop.sdd_coder.evidence).

## Alias `ExecutionEvidenceStore`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.evidence.ExecutionEvidenceStore`](API-Reference-parrot.flows.dev_loop.sdd_coder.evidence).

## Alias `GIT_TIMEOUT_S`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.checkpoint.GIT_TIMEOUT_S`](API-Reference-parrot.flows.dev_loop.sdd_coder.checkpoint).

## Alias `ReviewArtifact`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.optimization_models.ReviewArtifact`](API-Reference-parrot.flows.dev_loop.sdd_coder.optimization_models).

## Alias `ReviewCheckpoint`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.optimization_models.ReviewCheckpoint`](API-Reference-parrot.flows.dev_loop.sdd_coder.optimization_models).

## Alias `git_env`

Re-exported from [`parrot.flows.dev_loop.procs.git_env`](API-Reference-parrot.flows.dev_loop.procs).

## Alias `load_review_checkpoint`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.checkpoint.load_review_checkpoint`](API-Reference-parrot.flows.dev_loop.sdd_coder.checkpoint).

## Function `main`

Prepare, validate, or record reviews with stable JSON output.

Exit codes: 0 success, 1 operation error, 2 invalid input, 3 stale/busy.

``record`` without ``--execution-id`` generates a fresh execution UUID; the
output reports it as ``execution_id`` with ``execution_id_generated: true``.

`main(argv: list[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `list[str] \| None` | `None` |  |

Returns: `int`

## Alias `prepare_review_checkpoint`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.checkpoint.prepare_review_checkpoint`](API-Reference-parrot.flows.dev_loop.sdd_coder.checkpoint).

## Alias `resolve_durable_root`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.telemetry.resolve_durable_root`](API-Reference-parrot.flows.dev_loop.sdd_coder.telemetry).

## Alias `resolve_index_path`

Re-exported from [`parrot.flows.dev_loop.task_scheduler.resolve_index_path`](API-Reference-parrot.flows.dev_loop.task_scheduler).

## Alias `run_bounded`

Re-exported from [`parrot.flows.dev_loop.procs.run_bounded`](API-Reference-parrot.flows.dev_loop.procs).

## Alias `validate_review_checkpoint`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.checkpoint.validate_review_checkpoint`](API-Reference-parrot.flows.dev_loop.sdd_coder.checkpoint).
