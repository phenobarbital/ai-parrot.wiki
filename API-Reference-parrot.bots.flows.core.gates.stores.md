# parrot.bots.flows.core.gates.stores

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/flows/core/gates/stores/__init__.py)

Gate store backends and resolver.

## Alias `RedisGateStore`

Re-exported from [`parrot.bots.flows.core.gates.stores.redis.RedisGateStore`](API-Reference-parrot.bots.flows.core.gates.stores.redis).

## Alias `SQLiteGateStore`

Re-exported from [`parrot.bots.flows.core.gates.stores.sqlite.SQLiteGateStore`](API-Reference-parrot.bots.flows.core.gates.stores.sqlite).

## Function `resolve_gate_store`

Pick a store: explicit backend → Redis if a client is given → SQLite default (AC3).

`resolve_gate_store(*, backend: str | None = None, redis_client: Any = None, sqlite_path: Path | None = None) -> GateStore`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `str \| None` | `None` |  |
| `redis_client` | `Any` | `None` |  |
| `sqlite_path` | `Path \| None` | `None` |  |

Returns: `GateStore`
