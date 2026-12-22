# parrot.tools.working_memory.task_memory.store

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/tools/working_memory/task_memory/store/__init__.py)

Task-memory store backends (FEAT-538).

The contract lives in :mod:`parrot.interfaces.task_memory`; this package
holds the implementations plus the machinery they share.

Backends:

- ``memory`` — process-local. Used by tests and by single-process
  compatibility deployments. **Not durable** (D2): it is Delivery A's
  only backend, and nothing about it survives a restart.
- ``postgres`` — durable truth for Delivery B, via ``asyncpg``. Imported
  lazily so that installing without the PostgreSQL extra, or running the
  in-memory backend, never pays for the driver.

Both must pass the same conformance suite (AC2). The shared rules —
scope enforcement, opaque scoped cursors, redelivery classification,
page bounding — live in :mod:`._base` precisely so the two backends
cannot drift apart on the points where a difference would be a security
bug rather than a behaviour difference.

## Alias `BaseTaskMemoryStore`

Re-exported from [`parrot.tools.working_memory.task_memory.store._base.BaseTaskMemoryStore`](API-Reference-parrot.tools.working_memory.task_memory.store._base).

## Alias `EventClassification`

Re-exported from [`parrot.tools.working_memory.task_memory.store._base.EventClassification`](API-Reference-parrot.tools.working_memory.task_memory.store._base).

## Alias `MAX_PAGE_LIMIT`

Re-exported from [`parrot.tools.working_memory.task_memory.store._base.MAX_PAGE_LIMIT`](API-Reference-parrot.tools.working_memory.task_memory.store._base).

## Alias `bounded_limit`

Re-exported from [`parrot.tools.working_memory.task_memory.store._base.bounded_limit`](API-Reference-parrot.tools.working_memory.task_memory.store._base).

## Alias `classify_events`

Re-exported from [`parrot.tools.working_memory.task_memory.store._base.classify_events`](API-Reference-parrot.tools.working_memory.task_memory.store._base).

## Alias `decode_cursor`

Re-exported from [`parrot.tools.working_memory.task_memory.store._base.decode_cursor`](API-Reference-parrot.tools.working_memory.task_memory.store._base).

## Alias `encode_cursor`

Re-exported from [`parrot.tools.working_memory.task_memory.store._base.encode_cursor`](API-Reference-parrot.tools.working_memory.task_memory.store._base).

## Alias `ensure_scope`

Re-exported from [`parrot.tools.working_memory.task_memory.store._base.ensure_scope`](API-Reference-parrot.tools.working_memory.task_memory.store._base).

## Alias `goal_preview`

Re-exported from [`parrot.tools.working_memory.task_memory.store._base.goal_preview`](API-Reference-parrot.tools.working_memory.task_memory.store._base).
