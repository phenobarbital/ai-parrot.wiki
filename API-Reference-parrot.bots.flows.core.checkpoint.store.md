# parrot.bots.flows.core.checkpoint.store

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/bots/flows/core/checkpoint/store/__init__.py)

CheckpointStore backends for AgentsFlow state checkpointing (FEAT-399).

`RedisCheckpointStore` and `DurableCheckpointStore` are both re-exported
directly. Neither costs anything at import time: `redis` is already a
base project dependency, and `DurableCheckpointStore` only imports the
`AsyncDB` factory at module level — the actual heavy driver modules
(``asyncdb.drivers.mongo`` pulling in motor/pymongo/bson, etc.) are
imported lazily by `AsyncDB()` itself, only when a store instance
actually connects with that driver name (see `store/durable.py`'s
`_ensure()`).

## Alias `CheckpointStore`

Re-exported from [`parrot.bots.flows.core.checkpoint.store.base.CheckpointStore`](API-Reference-parrot.bots.flows.core.checkpoint.store.base).

## Alias `DurableCheckpointStore`

Re-exported from [`parrot.bots.flows.core.checkpoint.store.durable.DurableCheckpointStore`](API-Reference-parrot.bots.flows.core.checkpoint.store.durable).

## Alias `RedisCheckpointStore`

Re-exported from [`parrot.bots.flows.core.checkpoint.store.redis.RedisCheckpointStore`](API-Reference-parrot.bots.flows.core.checkpoint.store.redis).

## Alias `get_checkpoint_store`

Re-exported from [`parrot.bots.flows.core.checkpoint.store.factory.get_checkpoint_store`](API-Reference-parrot.bots.flows.core.checkpoint.store.factory).
