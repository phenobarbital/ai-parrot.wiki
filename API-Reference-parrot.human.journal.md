# parrot.human.journal

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/human/journal.py)

Durable HITL evidence over the manager-owned Redis database.

## Class `HitlAuditUnavailable`

A durable journal operation failed; stop the affected step.

## Class `HitlEventJournal`

Use an externally owned Redis client and a dedicated untrimmed stream.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis` | `Redis` |  |  |
| `stream` | `str` | `'parrot:hitl:events'` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `redis` | `Redis` |  |
| `stream` | `str` |  |

### Method `HitlEventJournal.append`

Append one immutable logical event and return its assigned sequence.

`append(event: HitlLifecycleEvent) -> HitlLifecycleEvent`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `HitlLifecycleEvent` |  | Validated versioned lifecycle evidence. New events have sequence zero; an event returned by an earlier ambiguous append may be retried. |

Returns: `HitlLifecycleEvent` — The stored event with its aggregate-local sequence assigned.

Raises:

- `ValueError` — If an immutable event or delivery identifier is reused for
different content.
- `HitlAuditUnavailable` — If Redis cannot prove and commit durable evidence.

### Method `HitlEventJournal.get`

Return the stored event for ``event_id``, if it was ever appended.

`get(event_id: str) -> HitlLifecycleEvent | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event_id` | `str` |  |  |

Returns: `HitlLifecycleEvent | None`

Raises:

- `HitlAuditUnavailable` — If Redis cannot be read or the record is invalid.

### Method `HitlEventJournal.deliveries`

Return one interaction's delivery attempts, oldest first.

`deliveries(interaction_id: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `str` |  |  |

Returns: `list[dict[str, Any]]`

Raises:

- `HitlAuditUnavailable` — If Redis cannot be read or a record is invalid.

### Method `HitlEventJournal.commit_progress`

Compare revision, increment and atomically persist progress with evidence.

`commit_progress(*, before: HumanInteraction | None, after: HumanInteraction, responses: list[HumanResponse] | None, events: list[HitlLifecycleEvent], ttl: int) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `before` | `HumanInteraction \| None` |  | Immutable interaction snapshot loaded before the transition, or ``None`` when initially creating the interaction. |
| `after` | `HumanInteraction` |  | Interaction state after the transition without a revision bump. |
| `responses` | `list[HumanResponse] \| None` |  | Active consensus responses to persist, when changed. |
| `events` | `list[HitlLifecycleEvent]` |  | Immutable evidence emitted with this transition. |
| `ttl` | `int` |  | Bounded lifetime for operational interaction and response keys. |

Raises:

- `ValueError` — If the caller supplies an invalid batch or snapshot.
- `HitlTransitionConflict` — If another worker changed the interaction or won.
- `HitlAuditUnavailable` — If Redis cannot verify and commit the batch.

### Method `HitlEventJournal.commit_terminal`

Claim result and terminal evidence once, preserving result EX 86400.

`commit_terminal(*, interaction: HumanInteraction, result: InteractionResult, events: list[HitlLifecycleEvent]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction` | `HumanInteraction` |  | Current interaction snapshot that owns the terminal attempt. |
| `result` | `InteractionResult` |  | Consolidated winning result for the interaction. |
| `events` | `list[HitlLifecycleEvent]` |  | Immutable terminal evidence to append with the result. |

Returns: `bool` — ``True`` for the terminal winner and ``False`` if a result already exists.

Raises:

- `ValueError` — If the result or evidence batch has mismatched ownership.
- `HitlTransitionConflict` — If a nonterminal interaction changed before claim.
- `HitlAuditUnavailable` — If Redis cannot verify and commit the batch.

## Class `HitlTransitionConflict`

A loaded interaction snapshot no longer owns the transition.
