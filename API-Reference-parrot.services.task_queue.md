# parrot.services.task_queue

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/services/task_queue.py)

Priority task queue with optional Redis persistence.

## Alias `AgentTask`

Re-exported from [`parrot.services.models.AgentTask`](API-Reference-parrot.services.models).

## Class `TaskQueue`

Priority-aware async task queue.

Uses ``asyncio.PriorityQueue`` for in-memory hot path with optional
Redis sorted-set persistence for crash recovery.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `maxsize` | `int` | `0` |  |
| `redis` | `Optional[object]` | `None` |  |
| `redis_key` | `Optional[str]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `qsize` | `int` | Current number of tasks in the queue. |
| `empty` | `bool` | True if queue has no pending tasks. |

### Method `TaskQueue.put`

Enqueue a task with priority ordering.

Lower priority value = higher priority. Tasks with equal priority
maintain FIFO order via a monotonic counter.

`put(task: AgentTask) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task` | `AgentTask` |  |  |

### Method `TaskQueue.get`

Dequeue the highest-priority task (blocking).

`get() -> AgentTask`

Returns: `AgentTask`

### Method `TaskQueue.get_nowait`

Non-blocking dequeue, returns None if empty.

`get_nowait() -> Optional[AgentTask]`

Returns: `Optional[AgentTask]`

### Method `TaskQueue.recover`

Recover tasks from Redis on startup.

`recover() -> int`

Returns: `int` — Number of tasks recovered.

### Method `TaskQueue.clear_persisted`

Remove all persisted tasks from Redis.

`clear_persisted() -> None`

### Method `TaskQueue.task_done`

Mark the last dequeued task as done.

`task_done() -> None`
