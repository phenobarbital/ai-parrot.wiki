# parrot.memory.dream.scheduler

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/memory/dream/scheduler.py)

DreamScheduler — in-process periodic execution with catch-up (FEAT-390).

Asyncio background-task lifecycle for the dream cycle: persisted state
(JSON sidecar), catch-up at start when a scheduled run was missed, a
stale/fresh lock pair for crash detection (single-process assumption —
two live processes sharing one state file is unsupported, spec §7), and
failure backoff when a cycle aborts.

## Alias `DreamConfig`

Re-exported from [`parrot.memory.dream.models.DreamConfig`](API-Reference-parrot.memory.dream.models).

## Alias `DreamCycleReport`

Re-exported from [`parrot.memory.dream.models.DreamCycleReport`](API-Reference-parrot.memory.dream.models).

## Alias `DreamCycleRunner`

Re-exported from [`parrot.memory.dream.runner.DreamCycleRunner`](API-Reference-parrot.memory.dream.runner).

## Class `DreamScheduler`

Drives a ``DreamCycleRunner`` on a periodic, in-process schedule.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `runner` | `DreamCycleRunner` |  | The pipeline to invoke each cycle. |
| `state_path` | `Path` |  | Path to the ``DreamState`` JSON sidecar. |
| `interval_hours` | `float` | `24.0` | Interval between cycles (default 24h). |
| `config` | `DreamConfig \| None` | `None` | Tunables (jitter, failure backoff divisor); defaults to ``DreamConfig()``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `logger` |  | Standard module logger. |

### Method `DreamScheduler.start`

Load state, handle stale locks, catch up if overdue, start the loop.

- A stale lock (``running_since`` older than 2x interval) is
  cleared with a WARNING.
- A fresh lock means a cycle is genuinely in progress elsewhere
  in this process; ``start()`` persists state and returns without
  spawning a second loop.
- ``next_due is None`` (first run) schedules one interval out with
  no immediate cycle.
- ``next_due <= now`` runs one catch-up cycle (after a random
  0..``startup_jitter_seconds`` jitter) before scheduling the loop.

`start() -> None`

### Method `DreamScheduler.stop`

Cancel the loop task cleanly and persist the final state.

`stop() -> None`

### Method `DreamScheduler.run_now`

Explicitly trigger a cycle, respecting the lock.

Loads state on demand if ``start()`` was never called. Refuses to
run when a fresh (non-stale) lock is already held, returning an
aborted report instead of running concurrently.

`run_now() -> DreamCycleReport`

Returns: `DreamCycleReport` — The cycle's report (or an aborted stub report if refused).

## Alias `DreamState`

Re-exported from [`parrot.memory.dream.models.DreamState`](API-Reference-parrot.memory.dream.models).

## Alias `load_state`

Re-exported from [`parrot.memory.dream.models.load_state`](API-Reference-parrot.memory.dream.models).

## Attribute `logger`

## Alias `save_state`

Re-exported from [`parrot.memory.dream.models.save_state`](API-Reference-parrot.memory.dream.models).
