# parrot.knowledge.ontology.schema_overlay.worker

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/ontology/schema_overlay/worker.py)

Schema Overlay Sync Worker (FEAT-159 TASK-1096).

Drains ``ontology_schema_outbox`` using ``SELECT … FOR UPDATE SKIP LOCKED``
and publishes cache-invalidation messages to Redis pub/sub.

Unlike the concept catalog worker, the schema overlay worker does **not**
materialise data to ArangoDB — overlays are composed at resolve-time by
``TenantOntologyManager`` + ``OntologyMerger``.

## Class `SchemaOverlaySyncWorker`

Drain ``ontology_schema_outbox`` and publish cache invalidation.

Operation dispatch table:

* ``invalidate_cache`` → ``_op_invalidate``
* ``deprecate_invalidate`` → ``_op_invalidate``

DLQ policy: after ``MAX_RETRIES`` attempts the row is left unprocessed.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pg_pool` | `Any` |  | asyncpg connection pool. |
| `redis_client` | `Any` |  | aioredis (or compatible) client. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `OPERATIONS` | `dict[str, str]` |  |
| `MAX_RETRIES` | `int` |  |

### Method `SchemaOverlaySyncWorker.run_once`

Drain up to *batch_size* outbox rows.

Uses ``FOR UPDATE SKIP LOCKED`` so parallel workers process
disjoint rows without double-processing.

`run_once(batch_size: int = 50) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `batch_size` | `int` | `50` | Maximum number of rows to process in this call. |

Returns: `int` — Number of rows fetched.
