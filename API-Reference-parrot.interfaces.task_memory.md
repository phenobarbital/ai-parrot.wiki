# parrot.interfaces.task_memory

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/interfaces/task_memory.py)

Task-memory store contract (FEAT-538).

The journal is the source of truth and ``TaskState`` is a pure reducer
projection of it (D6). This module defines the **contract** every backend
must honour — the in-memory one used for tests and single-process
compatibility, and the PostgreSQL one that provides durable multi-pod
continuity in Delivery B. Both must pass the same conformance suite:
identical reducer, idempotence, revision, plan-validation and
scope-isolation semantics (AC2).

Nothing here is an implementation. This is a **leaf contract module**: it
imports stdlib, ``pydantic`` and the task-memory domain models only. It
must not import ``pandas``, ``asyncpg``, ``redis``, a REPL worker, or any
concrete backend — a contract that drags in a database driver is not a
contract, it is a dependency.

Invariants the contract encodes, each of which the conformance suite
checks rather than trusting:

- **Every operation carries a trusted scope.** A task id is not
  authorization: a globally unique id supplied by a caller in a different
  scope must not resolve. Scope comes from the runtime, never from a tool
  argument.
- **A rejected command mutates nothing.** An expected-revision mismatch
  raises :class:`RevisionConflict` and leaves the task exactly as it was.
- **Idempotent redelivery is a no-op.** The store deduplicates on
  ``event_id`` *before* allocating a sequence number. The same id with a
  different payload is rejected rather than silently overwriting.
- **Sequences are contiguous per task.** Deduplication leaves no gaps,
  because a deduplicated event never consumes a sequence number.
- **Pages are bounded, scoped and cursor-validated.** Cursors are opaque
  and bound to their scope; a cursor from another scope is rejected.

## Class `AppendResult`

Outcome of one accepted append (or creation).

Returned only after the append/reduction transaction has committed.
A rejected command raises instead of returning a result with a
"failed" flag — there is no partially-applied outcome to describe.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `state` | `TaskState` | The reduced projection after the batch was applied. |
| `appended_event_ids` | `Tuple[str, ...]` | Ids that consumed a new sequence number, in order. |
| `deduplicated_event_ids` | `Tuple[str, ...]` | Ids recognised as exact redeliveries. These consumed no sequence number, which is what keeps the sequence contiguous. |
| `first_seq` | `Optional[int]` | Sequence of the first newly appended event, or ``None`` when every event was a redelivery. |
| `last_seq` | `int` | Highest sequence in the task after this call. |
| `revision` | `int` | The task's revision after this append. |
| `task_id` | `str` | The task this append targeted. |
| `was_noop` | `bool` | Whether every event in the batch was an exact redelivery. |

## Class `EventPage`

A bounded page of journal events.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `events` | `Tuple[JournalEvent, ...]` | The events, in ascending sequence order. |
| `next_seq` | `int` | Sequence to pass as ``after_seq`` for the next page. |
| `has_more` | `bool` | Whether more events exist after this page. |

## Attribute `GOAL_PREVIEW_CHARS`

Type: `int`

## Class `TaskMemoryStore`

Scoped, atomic persistence for task journals and their projections.

Implementations must be safe under concurrent callers: appends to the
*same* task serialize, while different tasks progress independently.

Every method takes ``scope`` first and must check it. A task id alone
never authorizes access — this is the mechanism behind AC11.

### Method `TaskMemoryStore.create_task`

Create a task and append its first batch of events atomically.

The task and its ``task_started`` event are committed together:
there is no window in which a task exists with an empty journal.

`create_task(scope: TaskScope, *, goal: str, events: Sequence[JournalEvent], transaction: Optional[Transaction] = None) -> AppendResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `TaskScope` |  | Trusted runtime scope the task belongs to. |
| `goal` | `str` |  | The task's goal. |
| `events` | `Sequence[JournalEvent]` |  | Initial events, beginning with ``task_started``. |
| `transaction` | `Optional[Transaction]` | `None` | Optional shared transaction to enlist in. |

Returns: `AppendResult` — The append result, including the reduced projection.

Raises:

- `LimitExceeded` — If the scope already holds the maximum number
of open tasks.
- `ReducerError` — If an event is malformed or out of order.
- `PlanValidationError` — If the initial plan is invalid.

### Method `TaskMemoryStore.append_events`

Append a batch of events under an optimistic revision check.

The implementation must, in one transaction: lock the task row,
verify scope, deduplicate by ``event_id``, check
``expected_revision``, allocate only new contiguous sequences,
reduce, insert, update the projection, and commit.

**Exact redelivery is recognised before stale-revision
rejection.** A retried batch that was already committed must
return a no-op result rather than a :class:`RevisionConflict`,
because the caller's revision is legitimately stale precisely
*because* its own earlier attempt succeeded.

`append_events(scope: TaskScope, task_id: str, events: Sequence[JournalEvent], *, expected_revision: Optional[int] = None, transaction: Optional[Transaction] = None) -> AppendResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `TaskScope` |  | Trusted runtime scope. |
| `task_id` | `str` |  | The task to append to. |
| `events` | `Sequence[JournalEvent]` |  | The batch, in order. |
| `expected_revision` | `Optional[int]` | `None` | Revision the caller believes is current. ``None`` skips the check — reserved for runtime-authored events (recovery, retention) that cannot conflict. |
| `transaction` | `Optional[Transaction]` | `None` | Optional shared transaction to enlist in. |

Returns: `AppendResult` — The append result.

Raises:

- `ScopeViolation` — If the task belongs to a different scope.
- `RevisionConflict` — If ``expected_revision`` does not match and
the batch is not an exact redelivery. Nothing is mutated.
- `ReducerError` — If an ``event_id`` is reused with a different
payload, or an event is malformed.
- `LimitExceeded` — If the journal's hard cap is exhausted.

### Method `TaskMemoryStore.load_snapshot`

Load one task's projection consistently.

`load_snapshot(scope: TaskScope, task_id: str) -> Optional[TaskSnapshot]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `TaskScope` |  | Trusted runtime scope. |
| `task_id` | `str` |  | The task to load. |

Returns: `Optional[TaskSnapshot]` — The snapshot, or ``None`` when no such task exists **in this scope**. A task that exists in another scope is reported as absent, not as forbidden — an existence oracle is a leak.

### Method `TaskMemoryStore.list_tasks`

List tasks in a scope, newest activity first.

`list_tasks(scope: TaskScope, *, statuses: Optional[Sequence[TaskStatus]] = None, limit: int = 20, cursor: Optional[str] = None) -> TaskPage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `TaskScope` |  | Trusted runtime scope. |
| `statuses` | `Optional[Sequence[TaskStatus]]` | `None` | Restrict to these statuses; ``None`` means open (non-terminal) tasks only. |
| `limit` | `int` | `20` | Bounded page size. |
| `cursor` | `Optional[str]` | `None` | Opaque cursor from a previous page. |

Returns: `TaskPage` — A bounded page of summaries.

Raises:

- `CursorError` — If the cursor is malformed, out of bounds, or
was issued for a different scope.

### Method `TaskMemoryStore.list_events`

Page a task's journal in ascending sequence order.

Reads never append. Repeated reads must not change the task's
sequence or fill the journal — this is what lets recall be
deterministic and side-effect free (AC10).

`list_events(scope: TaskScope, task_id: str, *, after_seq: int = 0, limit: int = 50, as_of_seq: Optional[int] = None) -> EventPage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `TaskScope` |  | Trusted runtime scope. |
| `task_id` | `str` |  | The task to read. |
| `after_seq` | `int` | `0` | Return events strictly after this sequence. |
| `limit` | `int` | `50` | Bounded page size. |
| `as_of_seq` | `Optional[int]` | `None` | Fence the read at this sequence, so several pages taken together describe one instant. |

Returns: `EventPage` — A bounded page of events.

Raises:

- `ScopeViolation` — If the task belongs to a different scope.

### Method `TaskMemoryStore.count_events`

Return how many events a task's journal holds.

Used by the retention and capacity rules, which refuse new
foreground work before the reserved headroom is consumed.

`count_events(scope: TaskScope, task_id: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `TaskScope` |  | Trusted runtime scope. |
| `task_id` | `str` |  | The task to measure. |

Returns: `int` — The event count, or ``0`` when the task does not exist in this scope.

### Method `TaskMemoryStore.transaction`

Open a transaction this store and an artifact store can share.

`transaction() -> AsyncContextManager[Transaction]`

Returns: `AsyncContextManager[Transaction]` — An async context manager yielding a :class:`Transaction`.

### Method `TaskMemoryStore.close`

Release any resources the store holds.

`close() -> None`

## Class `TaskPage`

A bounded page of task summaries.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `items` | `Tuple[TaskSummary, ...]` | The summaries, in stable order. |
| `next_cursor` | `Optional[str]` | Opaque scoped cursor for the following page, or ``None`` at the end. A cursor is never a raw offset and is never valid in another scope. |
| `total_open` | `int` | Count of non-terminal tasks in the scope, used to enforce the open-task limit. |

## Class `TaskSnapshot`

A consistent read of one task's projection.

``as_of_seq`` is the fence for any follow-up page read: event and
artifact pages taken at the same fence describe the same instant,
which is what makes recall deterministic for captured inputs.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `state` | `TaskState` | The reduced projection. |
| `as_of_seq` | `int` | Journal sequence this snapshot reflects. |
| `event_count` | `int` | Total events in the task's journal, for the retention/capacity checks. |

## Class `TaskSummary`

One row of a task listing.

Deliberately minimal: this is what a caller sees when recall reports
``needs_task_selection``, so it carries enough to choose between open
tasks and nothing more.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `task_id` | `str` | Runtime identity. |
| `goal_preview` | `str` | First :data:`GOAL_PREVIEW_CHARS` characters of the goal. |
| `status` | `TaskStatus` | Task lifecycle state. |
| `updated_at` | `datetime` | When the task last changed. |

## Class `Transaction`

An in-flight unit of work shared by the task and artifact stores.

Durable artifact publication commits the alias/version index, the
evidence metadata and the ``artifact_registered`` event **on the same
connection** (spec §2 Persistence). Two unrelated pool transactions
are not sufficient, so both stores accept the same handle.

In-memory backends may implement this as a no-op guard; the contract
is about atomicity, not about SQL.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `is_active` | `bool` | Whether this transaction is still open. |

### Method `Transaction.rollback`

Abandon the unit of work, discarding every change made in it.

`rollback() -> None`

## Class `TransactionCoordinator`

Hands out transactions the task and artifact stores can share.

### Method `TransactionCoordinator.begin`

Open a transaction, committing on clean exit and rolling back on error.

`begin() -> AsyncContextManager[Transaction]`

Returns: `AsyncContextManager[Transaction]` — An async context manager yielding the :class:`Transaction`.
