# parrot.memory.dream.scheduler

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/memory/dream/scheduler.py)

DreamScheduler — one lease-guarded loop per agent over every tenant scope (FEAT-889 M4).

Exactly one process per agent — the holder of the ``SchedulerLease`` on ``<brain_root>/dream.lock``
— runs dream cycles; the others stay on standby and retry every ``lease_retry_seconds``. Each scope
(``tenants/<tenant_id>/``) keeps its own ``dream_state.json``; ``running`` / ``running_since`` stay
there as crash evidence only.

## Alias `BrainRegistry`

Re-exported from [`parrot.memory.dream.scope.BrainRegistry`](API-Reference-parrot.memory.dream.scope).

## Alias `DreamConfig`

Re-exported from [`parrot.memory.dream.models.DreamConfig`](API-Reference-parrot.memory.dream.models).

## Alias `DreamCycleReport`

Re-exported from [`parrot.memory.dream.models.DreamCycleReport`](API-Reference-parrot.memory.dream.models).

## Alias `DreamCycleRunner`

Re-exported from [`parrot.memory.dream.runner.DreamCycleRunner`](API-Reference-parrot.memory.dream.runner).

## Class `DreamScheduler`

Runs dream cycles for every scope of one agent, in the lease-holding process only.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `runner_factory` | `RunnerFactory` |  | Builds the cycle runner of one tenant scope. |
| `registry` | `BrainRegistry` |  | The agent's per-tenant brain stores. |
| `lease` | `SchedulerLease` |  | The agent-wide scheduler lease. |
| `interval_hours` | `float` | `24.0` | Hours between two cycles of one scope. |
| `config` | `DreamConfig \| None` | `None` | Dream tunables. |
| `drain` | `Callable[[], Awaitable[Any]] \| None` | `None` | Called under the cycle lock after every cycle and on every wake of the lease-holding loop (FEAT-889 R7: removing pages derived from forgotten episodes). |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `lease_held` | `bool` | True when this process holds the scheduler lease. |

### Method `DreamScheduler.state_path`

Return ``tenants/<tenant_id>/dream_state.json``.

`state_path(tenant_id: str) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |

Returns: `Path`

Raises:

- `ValueError` — If ``tenant_id`` is invalid.

### Method `DreamScheduler.read_state`

Load a scope's persisted state from disk without using the cache.

`read_state(tenant_id: str) -> DreamState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |

Returns: `DreamState`

### Method `DreamScheduler.start`

Start the loop or standby task without running a cycle inline.

`start() -> None`

### Method `DreamScheduler.stop`

Cancel the loop, persist held state, and release the lease.

`stop() -> None`

### Method `DreamScheduler.run_now`

Run one cycle per requested scope, or return lease-denied reports.

`run_now(tenant_id: str | None = None) -> list[DreamCycleReport]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str \| None` | `None` |  |

Returns: `list[DreamCycleReport]`

## Alias `DreamState`

Re-exported from [`parrot.memory.dream.models.DreamState`](API-Reference-parrot.memory.dream.models).

## Attribute `RunnerFactory`

## Alias `STATE_FILENAME`

Re-exported from [`parrot.memory.dream.scope.STATE_FILENAME`](API-Reference-parrot.memory.dream.scope).

## Alias `SchedulerLease`

Re-exported from [`parrot.memory.dream.lease.SchedulerLease`](API-Reference-parrot.memory.dream.lease).

## Alias `load_state`

Re-exported from [`parrot.memory.dream.models.load_state`](API-Reference-parrot.memory.dream.models).

## Attribute `logger`

## Alias `save_state`

Re-exported from [`parrot.memory.dream.models.save_state`](API-Reference-parrot.memory.dream.models).

## Alias `scope_dir`

Re-exported from [`parrot.memory.dream.scope.scope_dir`](API-Reference-parrot.memory.dream.scope).
