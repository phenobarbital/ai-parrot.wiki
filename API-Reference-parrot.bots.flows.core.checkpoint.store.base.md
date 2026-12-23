# parrot.bots.flows.core.checkpoint.store.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/bots/flows/core/checkpoint/store/base.py)

CheckpointStore abstract base class (FEAT-399, TASK-2048).

The contract every checkpoint backend implements — ephemeral (Redis) or
durable (sqlite/postgres/mongodb). Pattern mirrors `ResultStorage`
(`core/storage/backends/base.py`, FEAT-147) but is a deliberately
separate family: checkpoints are recoverable *state* (latest-pointer +
bounded history + TTL + lease), not append-only audit *results*.

## Class `CheckpointStore`

Abstract pluggable backend for AgentsFlow checkpoint persistence.

Implementations must be async-safe and idempotent on ``close()``.
Lease methods (``acquire_lease``/``renew_lease``/``release_lease``)
implement the concurrent-resume protection described in spec §2/§7:
a second ``acquire_lease`` for a flow_id already held fails (returns
``False``); ``renew_lease``/``release_lease`` are holder-checked —
releasing/renewing someone else's lease is a no-op.

### Method `CheckpointStore.put`

Persist a checkpoint, updating the flow's latest pointer.

`put(checkpoint: FlowCheckpoint) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `checkpoint` | `FlowCheckpoint` |  | The `FlowCheckpoint` to store. |

### Method `CheckpointStore.latest`

Return the most recent checkpoint for a flow, if any.

`latest(flow_id: str) -> FlowCheckpoint | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_id` | `str` |  | Unique identifier of the flow run. |

Returns: `FlowCheckpoint | None` — The latest `FlowCheckpoint`, or ``None`` if none exists.

### Method `CheckpointStore.get`

Return a specific checkpoint by id (for re-fork/time-travel).

`get(flow_id: str, checkpoint_id: int) -> FlowCheckpoint | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_id` | `str` |  | Unique identifier of the flow run. |
| `checkpoint_id` | `int` |  | Monotonic checkpoint id within the flow. |

Returns: `FlowCheckpoint | None` — The matching `FlowCheckpoint`, or ``None`` if not found.

### Method `CheckpointStore.history`

Return the retained checkpoint history for a flow, newest first.

`history(flow_id: str, limit: int = 10) -> list[FlowCheckpoint]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_id` | `str` |  | Unique identifier of the flow run. |
| `limit` | `int` | `10` | Maximum number of checkpoints to return. |

Returns: `list[FlowCheckpoint]` — List of `FlowCheckpoint` instances, newest first.

### Method `CheckpointStore.list_flows`

List known flows, optionally filtered by status.

`list_flows(status: str | None = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `status` | `str \| None` | `None` | Optional status filter (``"running"``, ``"suspended"``, ``"completed"``, ``"failed"``). |

Returns: `list[dict[str, Any]]` — List of plain dicts describing each flow (at least ``flow_id``, ``flow_name``, ``status``, ``checkpoint_id``).

### Method `CheckpointStore.delete_flow`

Delete all checkpoints and metadata for a flow.

`delete_flow(flow_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_id` | `str` |  | Unique identifier of the flow run. |

### Method `CheckpointStore.acquire_lease`

Acquire the resume lease for a flow_id.

`acquire_lease(flow_id: str, holder: str, ttl: int = 60) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_id` | `str` |  | Unique identifier of the flow run. |
| `holder` | `str` |  | Opaque identifier of the lease holder (e.g. process id). |
| `ttl` | `int` | `60` | Lease time-to-live in seconds. |

Returns: `bool` — ``True`` if the lease was acquired, ``False`` if another holder already holds an active lease.

### Method `CheckpointStore.renew_lease`

Renew the resume lease for a flow_id (heartbeat).

`renew_lease(flow_id: str, holder: str, ttl: int = 60) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_id` | `str` |  | Unique identifier of the flow run. |
| `holder` | `str` |  | Opaque identifier of the lease holder; renewal only succeeds if this holder currently owns the lease. |
| `ttl` | `int` | `60` | New lease time-to-live in seconds. |

Returns: `bool` — ``True`` if renewed, ``False`` if this holder does not own the lease (expired or held by someone else).

### Method `CheckpointStore.release_lease`

Release the resume lease for a flow_id.

Releasing a lease not owned by ``holder`` is a no-op (logged as
a warning by implementations), never an error.

`release_lease(flow_id: str, holder: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_id` | `str` |  | Unique identifier of the flow run. |
| `holder` | `str` |  | Opaque identifier of the lease holder. |

### Method `CheckpointStore.close`

Release any underlying connection/pool. Safe to call multiple times.

`close() -> None`

## Alias `FlowCheckpoint`

Re-exported from [`parrot.bots.flows.core.checkpoint.model.FlowCheckpoint`](API-Reference-parrot.bots.flows.core.checkpoint.model).
