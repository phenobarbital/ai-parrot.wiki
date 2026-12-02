# parrot.memory.dynamics.review_log

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/memory/dynamics/review_log.py)

Optional durable review capability; baseline episode backends remain valid.

## Alias `Grade`

Re-exported from [`parrot.memory.dynamics.models.Grade`](API-Reference-parrot.memory.dynamics.models).

## Alias `MemoryParameters`

Re-exported from [`parrot.memory.dynamics.models.MemoryParameters`](API-Reference-parrot.memory.dynamics.models).

## Class `ReviewBackend`

Apply scoped dedupe, expected revision, review and state as one transaction.

### Method `ReviewBackend.apply_review`

Return applied only after commit; pending requires a durable replay record.

`apply_review(command: ReviewCommand, *, grade: Grade | None = None, memory_error_signature: str | None = None, parameters: MemoryParameters | None = None) -> ReviewReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `ReviewCommand` |  |  |
| `grade` | `Grade \| None` | `None` |  |
| `memory_error_signature` | `str \| None` | `None` |  |
| `parameters` | `MemoryParameters \| None` | `None` |  |

Returns: `ReviewReceipt`

## Alias `ReviewCommand`

Re-exported from [`parrot.memory.dynamics.models.ReviewCommand`](API-Reference-parrot.memory.dynamics.models).

## Alias `ReviewReceipt`

Re-exported from [`parrot.memory.dynamics.models.ReviewReceipt`](API-Reference-parrot.memory.dynamics.models).
