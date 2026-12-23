# parrot.experts.lease_store

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/experts/lease_store.py)

Lease-capable SQLite checkpoint store for local expert runs (FEAT-890).

``DurableCheckpointStore`` deliberately is not the lease authority: the
``FlowCheckpointer`` always takes the resume lease on the main store, so a
durable backend alone cannot checkpoint an ``AgentsFlow`` run. That forces
Redis on a laptop-only ``parrot experts run``. This subclass keeps the durable
SQLite storage for checkpoints and adds the three lease methods on a small
sibling SQLite file, so concurrent ``resume`` of one run is still refused —
across processes — without any server.

## Alias `DurableCheckpointStore`

Re-exported from [`parrot.bots.flows.core.checkpoint.store.durable.DurableCheckpointStore`](API-Reference-parrot.bots.flows.core.checkpoint.store.durable).

## Class `LeaseDurableCheckpointStore`

SQLite checkpoint store that also owns the resume lease (single machine).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  | SQLite file for the checkpoints. Leases live in ``<path>.leases``. |

### Method `LeaseDurableCheckpointStore.acquire_lease`

Take the lease unless another holder owns an unexpired one.

`acquire_lease(flow_id: str, holder: str, ttl: int = 60) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_id` | `str` |  |  |
| `holder` | `str` |  |  |
| `ttl` | `int` | `60` |  |

Returns: `bool`

### Method `LeaseDurableCheckpointStore.renew_lease`

Extend the lease only when ``holder`` owns an unexpired one.

`renew_lease(flow_id: str, holder: str, ttl: int = 60) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_id` | `str` |  |  |
| `holder` | `str` |  |  |
| `ttl` | `int` | `60` |  |

Returns: `bool`

### Method `LeaseDurableCheckpointStore.release_lease`

Drop the lease; releasing someone else's lease is a no-op.

`release_lease(flow_id: str, holder: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_id` | `str` |  |  |
| `holder` | `str` |  |  |
