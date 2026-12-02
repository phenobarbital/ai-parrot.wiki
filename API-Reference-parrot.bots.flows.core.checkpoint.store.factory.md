# parrot.bots.flows.core.checkpoint.store.factory

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/bots/flows/core/checkpoint/store/factory.py)

Factory for resolving CheckpointStore backends (FEAT-399, TASK-2048).

Pattern mirrors `get_result_storage()`
(`core/storage/backends/factory.py`, FEAT-147): resolution precedence is
instance > explicit name arg > env var `FLOW_CHECKPOINT_STORE` > default
`"redis"`. Concrete backend classes are imported lazily inside the
function body so missing drivers only fail when that backend is
actually selected.

## Alias `CheckpointStore`

Re-exported from [`parrot.bots.flows.core.checkpoint.store.base.CheckpointStore`](API-Reference-parrot.bots.flows.core.checkpoint.store.base).

## Alias `FLOW_CHECKPOINT_STORE`

Re-exported from [`parrot.conf.FLOW_CHECKPOINT_STORE`](API-Reference-parrot.conf).

## Function `get_checkpoint_store`

Resolve a ``CheckpointStore`` instance.

Durable backends (``sqlite``/``postgres``/``mongodb``) all resolve to
the single parametrized ``DurableCheckpointStore`` (TASK-2050), which
is constructed with the driver name so it knows which asyncdb driver
to use.

`get_checkpoint_store(arg: str | CheckpointStore | None = None) -> CheckpointStore`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `arg` | `str \| CheckpointStore \| None` | `None` | A ``CheckpointStore`` instance, a backend name string, or ``None``. |

Returns: `CheckpointStore` — A ``CheckpointStore`` instance.

Raises:

- `ValueError` — If the name is not found in the backend registry.
