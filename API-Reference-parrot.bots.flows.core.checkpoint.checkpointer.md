# parrot.bots.flows.core.checkpoint.checkpointer

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/bots/flows/core/checkpoint/checkpointer.py)

FlowCheckpointer — event-driven snapshots, write-through, dump, lease
(FEAT-399, TASK-2051).

Subscribes to a running `AgentsFlow`'s node-event stream, assembles a
`FlowCheckpoint` after every node completion/failure, and writes it
fire-and-forget to the ephemeral store (and, in write-through mode, to
the durable store too). Owns `dump()` (ephemeral → durable, marking the
flow `suspended`) and the resume lease lifecycle (acquire/heartbeat/
release).

Checkpoint writes must NEVER propagate exceptions into the flow — the
fire-and-forget + pending-task-set discipline mirrors `PersistenceMixin`
(`core/storage/persistence.py`): tasks are tracked in ``_pending_tasks``
and awaited (with ``return_exceptions=True``) in ``aclose()``; write
failures are logged as warnings only.

Snapshot assembly delegates to `FlowContext.to_snapshot()` (added by
TASK-2052) — this module owns only the `FlowCheckpoint` wrapper
(checkpoint id/parent chain, definition, node states, memory refs).

## Alias `CheckpointInputMetadata`

Re-exported from [`parrot.bots.flows.core.checkpoint.model.CheckpointInputMetadata`](API-Reference-parrot.bots.flows.core.checkpoint.model).

## Alias `CheckpointPersistenceError`

Re-exported from [`parrot.bots.flows.core.checkpoint.errors.CheckpointPersistenceError`](API-Reference-parrot.bots.flows.core.checkpoint.errors).

## Alias `CheckpointStore`

Re-exported from [`parrot.bots.flows.core.checkpoint.store.base.CheckpointStore`](API-Reference-parrot.bots.flows.core.checkpoint.store.base).

## Alias `FLOW_CHECKPOINT_LEASE_TTL`

Re-exported from [`parrot.conf.FLOW_CHECKPOINT_LEASE_TTL`](API-Reference-parrot.conf).

## Alias `FlowCheckpoint`

Re-exported from [`parrot.bots.flows.core.checkpoint.model.FlowCheckpoint`](API-Reference-parrot.bots.flows.core.checkpoint.model).

## Class `FlowCheckpointer`

Assembles and persists `FlowCheckpoint`s for one flow run.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_id` | `str` |  | Unique identifier of the flow run. |
| `flow_name` | `str` |  | Flow name (mirrored onto every checkpoint). |
| `definition` | `FlowDefinition` |  | The `FlowDefinition` graph snapshot embedded in every checkpoint (spec §2: checkpoints are self-contained). |
| `store` | `CheckpointStore` |  | The ephemeral `CheckpointStore` (always written to). |
| `durable_store` | `CheckpointStore \| None` | `None` | Optional durable `CheckpointStore`. Required for write-through mode and `dump()`. |
| `serializer` | `FlowStateSerializer \| None` | `None` | `FlowStateSerializer` instance (shared type registry). |
| `include_responses` | `bool` | `False` | When True, raw `FlowContext.responses` are included in the snapshot (heavy; opt-in, spec resolved OQ2). |
| `durable` | `bool` | `False` | When True, every `put()` write-throughs to both stores. |
| `history_limit` | `int` | `10` | Max checkpoints `dump()` copies from ephemeral to durable (mirrors `FLOW_CHECKPOINT_HISTORY`). |
| `memory_refs` | `MemoryRefs \| None` | `None` | References to conversational memory (not content). |
| `starting_checkpoint_id` | `int` | `0` | The last checkpoint id already written (e.g. loaded from a resumed run); the next write uses ``starting_checkpoint_id + 1``. Defaults to 0 (fresh run). |
| `shared_data_projector` | `Callable[[FlowContext], dict[str, Any]] \| None` | `None` | Optional ``(ctx) -> dict[str, Any]`` used instead of the raw ``ctx.shared_data`` mapping when building every checkpoint (spec §7: "never pass the complete live shared_data mapping to required persistence"). The projected dict is run through the same ``FlowStateSerializer`` type registry as node results — a registered type round-trips, an unregistered one degrades to a lossy repr rather than raising. ``None`` (default) keeps the historical behavior of embedding the full ``dict(ctx.shared_data)`` unmodified. |
| `input_metadata` | `CheckpointInputMetadata \| None` | `None` | Optional immutable input-fingerprint metadata (spec §2) embedded on every checkpoint this instance builds — both the fire-and-forget listener path and the awaited ``checkpoint()`` path. ``None`` (default, and the only value generic non-dev-workflow callers ever pass) leaves ``FlowCheckpoint.input_metadata`` unset. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `lease_lost` | `bool` | True if the background heartbeat lost or failed to renew the lease. |

### Method `FlowCheckpointer.raise_if_lease_lost`

Raise `CheckpointPersistenceError` if the heartbeat lost the lease.

Required mode calls this at every checkpoint barrier (spec §7); a
generic non-required caller never calls it, so the historical
logging-only heartbeat behavior is unchanged for them.

`raise_if_lease_lost() -> None`

Raises:

- `CheckpointPersistenceError` — If ``lease_lost`` is True.

### Method `FlowCheckpointer.checkpoint`

Build and synchronously persist one required checkpoint.

Unlike `make_listener()`'s fire-and-forget path — whose write
failures are logged as warnings and swallowed by design — this
method awaits the store write and propagates any encoding or
persistence failure as `CheckpointPersistenceError`. Required mode
exists precisely so a caller can refuse to route to a newly
eligible downstream node until Redis durably confirms the upstream
completion (spec §2 step 2 / step 6).

Checkpoint numbering is monotonic only on success (spec §7: "do not
advance the in-memory parent ID until the required store write
succeeds") — on any failure the in-memory ``last_checkpoint_id``/
``parent_checkpoint_id`` are rolled back to their pre-call values,
so a retried call reuses the same checkpoint id instead of
skipping ahead of a write that never landed.

`checkpoint(ctx: FlowContext, *, status: str = 'running') -> FlowCheckpoint`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `FlowContext` |  | The live `FlowContext` to snapshot. |
| `status` | `str` | `'running'` | Run status to embed (``running``/``suspended``/ ``completed``/``failed``). |

Returns: `FlowCheckpoint` — The `FlowCheckpoint` that was successfully persisted.

Raises:

- `CheckpointPersistenceError` — If assembling the snapshot or
writing it to the store (ephemeral, or durable in
write-through mode) fails for any reason, or if the resume
lease was already lost/failed to renew (spec §7 — a lost
lease means another process may already be resuming this
same flow, a split-brain risk this write must not paper
over).

### Method `FlowCheckpointer.make_listener`

Build a listener compatible with `AgentsFlow.add_node_event_listener()`.

`make_listener(ctx: FlowContext) -> Callable[[str, str, dict[str, Any]], None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `FlowContext` |  | The `FlowContext` this checkpointer snapshots from (read at each triggering event — always the live, current state). |

Returns: `Callable[[str, str, dict[str, Any]], None]` — A synchronous ``(event, node_id, info) -> None`` callback. Sync on purpose: `AgentsFlow._notify_node_event()` invokes listeners inline and only schedules a task itself when the callback *returns* a coroutine — this listener instead owns its own tracked pending-task set so `aclose()` can await it.

### Method `FlowCheckpointer.dump`

Copy retained ephemeral history to durable storage and suspend.

Writes every checkpoint in the ephemeral store's retained history
to the durable store, then assembles and writes (to both stores)
a final checkpoint with ``status="suspended"``.

`dump(ctx: FlowContext) -> FlowCheckpoint`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `FlowContext` |  | The live `FlowContext` to snapshot for the final checkpoint. |

Returns: `FlowCheckpoint` — The final ``status="suspended"`` `FlowCheckpoint`.

Raises:

- `ValueError` — If no durable store is configured.

### Method `FlowCheckpointer.acquire_lease`

Acquire the resume lease and start the heartbeat-renewal task.

`acquire_lease(holder: str, ttl: int | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `holder` | `str` |  | Opaque identifier of this lease holder. |
| `ttl` | `int \| None` | `None` | Lease TTL in seconds; defaults to `FLOW_CHECKPOINT_LEASE_TTL`. |

Raises:

- `FlowLockedError` — If another holder already holds the lease.

### Method `FlowCheckpointer.release_lease`

Stop the heartbeat task and release the lease (no-op if not held).

`release_lease() -> None`

### Method `FlowCheckpointer.aclose`

Await pending writes, then release the lease.

Idempotent: safe to call multiple times and before any write has
been scheduled. Does not close the stores it was given — it does
not own their lifecycle.

Order matters here: pending fire-and-forget checkpoint writes MUST
land before the lease is released. Releasing first would open a
window where a concurrent `resume()` (racing in right after the
lease frees up) could acquire the lease and read a checkpoint that
is missing the write still in flight — silently reintroducing the
double-execution the lease exists to prevent (code review finding,
FEAT-399).

`aclose() -> None`

## Alias `FlowContext`

Re-exported from [`parrot.bots.flows.core.context.FlowContext`](API-Reference-parrot.bots.flows.core.context).

## Alias `FlowDefinition`

Re-exported from [`parrot.bots.flows.flow.definition.FlowDefinition`](API-Reference-parrot.bots.flows.flow.definition).

## Alias `FlowLockedError`

Re-exported from [`parrot.bots.flows.core.checkpoint.errors.FlowLockedError`](API-Reference-parrot.bots.flows.core.checkpoint.errors).

## Alias `FlowStateSerializer`

Re-exported from [`parrot.bots.flows.core.checkpoint.serializer.FlowStateSerializer`](API-Reference-parrot.bots.flows.core.checkpoint.serializer).

## Alias `MemoryRefs`

Re-exported from [`parrot.bots.flows.core.checkpoint.model.MemoryRefs`](API-Reference-parrot.bots.flows.core.checkpoint.model).

## Alias `NodeStateSnapshot`

Re-exported from [`parrot.bots.flows.core.checkpoint.model.NodeStateSnapshot`](API-Reference-parrot.bots.flows.core.checkpoint.model).
