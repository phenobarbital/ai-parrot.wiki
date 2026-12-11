# parrot.human.audit

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/human/audit.py)

Idempotent PostgreSQL subscriber for the durable HITL stream.

## Class `PostgresHitlAuditSubscriber`

Commit audit rows before returning to the Redis transport callback.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `str` |  | PostgreSQL connection string. |

### Method `PostgresHitlAuditSubscriber.initialize`

Open a bounded asyncpg pool and apply additive, replica-safe DDL.

Safe to call repeatedly and concurrently. A failed attempt releases its
pool, so a later delivery retries from scratch.

`initialize() -> None`

### Method `PostgresHitlAuditSubscriber.start`

Start the dedicated audit-group consumer without requiring PostgreSQL.

`start(redis: Redis, *, stream: str = 'parrot:hitl:events') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis` | `Redis` |  | Externally owned Redis client; never closed by this subscriber. |
| `stream` | `str` | `'parrot:hitl:events'` | Dedicated HITL event stream. |

Raises:

- `RuntimeError` — If this subscriber is already consuming.

### Method `PostgresHitlAuditSubscriber.history`

Return an interaction's audit events in ascending sequence order.

This is a trusted application API, not an HTTP endpoint.

`history(*, interaction_id: str, after_sequence: int = 0, limit: int = 100) -> list[HitlLifecycleEvent]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `str` |  | Interaction whose history is requested. |
| `after_sequence` | `int` | `0` | Return only events with a greater sequence. |
| `limit` | `int` | `100` | Maximum number of events, from 1 to 1000. |

Returns: `list[HitlLifecycleEvent]`

Raises:

- `ValueError` — If ``limit`` is out of bounds.

### Method `PostgresHitlAuditSubscriber.close`

Stop the owned consumer, then close the owned pool.

`close() -> None`
