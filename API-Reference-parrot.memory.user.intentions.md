# parrot.memory.user.intentions

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/memory/user/intentions.py)

Open, time-triggered user intentions (FEAT-942 M3); lifecycle lives in code, not in the model.

## Class `IntentionReceipt`

Outcome of one intention mutation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `intention_id` | `str \| None` | `None` |  |
| `revision` | `int \| None` | `None` |  |
| `status` | `Literal['applied', 'duplicate', 'conflict', 'ignored']` |  |  |

## Class `IntentionStore`

Open intentions of one user; every method checks identity before any SQL.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `UserMemoryStore` |  |  |
| `grace` | `timedelta` |  |  |
| `max_open` | `int` | `50` |  |

### Method `IntentionStore.create`

Insert one intention; ``expires_at`` = ``due_at`` + grace; evidence is ``("event:<event_id>",)``.

``intention_id`` is derived from the identity triple and ``event_id``; a repeated
``event_id`` returns ``duplicate``. ``ignored`` when the user already has ``max_open``.

`create(*, scope: MemoryRequestScope, event_id: str, statement: str, due_at: datetime, now: datetime) -> IntentionReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `MemoryRequestScope` |  |  |
| `event_id` | `str` |  |  |
| `statement` | `str` |  |  |
| `due_at` | `datetime` |  |  |
| `now` | `datetime` |  |  |

Returns: `IntentionReceipt`

Raises:

- `ValueError` — missing user identity, blank or over-long statement, naive ``due_at``,
or ``due_at`` not after ``now``.

### Method `IntentionStore.open`

Return unexpired intentions ordered by ``due_at``; with ``horizon`` only those due by ``now + horizon``.

`open(*, scope: MemoryRequestScope, now: datetime, horizon: timedelta | None = None, limit: int = 20) -> list[ProspectiveIntention]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `MemoryRequestScope` |  |  |
| `now` | `datetime` |  |  |
| `horizon` | `timedelta \| None` | `None` |  |
| `limit` | `int` | `20` |  |

Returns: `list[ProspectiveIntention]`

### Method `IntentionStore.reschedule`

Move ``due_at`` and ``expires_at``, bumping ``revision``.

Returns ``conflict`` on a stale revision and ``ignored`` when unknown.

`reschedule(intention_id: str, *, scope: MemoryRequestScope, expected_revision: int, due_at: datetime, now: datetime) -> IntentionReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `intention_id` | `str` |  |  |
| `scope` | `MemoryRequestScope` |  |  |
| `expected_revision` | `int` |  |  |
| `due_at` | `datetime` |  |  |
| `now` | `datetime` |  |  |

Returns: `IntentionReceipt`

### Method `IntentionStore.complete`

Delete a fulfilled intention; ``conflict`` on a stale revision, ``ignored`` when unknown.

`complete(intention_id: str, *, scope: MemoryRequestScope, expected_revision: int) -> IntentionReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `intention_id` | `str` |  |  |
| `scope` | `MemoryRequestScope` |  |  |
| `expected_revision` | `int` |  |  |

Returns: `IntentionReceipt`

### Method `IntentionStore.cancel`

Delete an intention without leaving a record; ``ignored`` when unknown.

`cancel(intention_id: str, *, scope: MemoryRequestScope) -> IntentionReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `intention_id` | `str` |  |  |
| `scope` | `MemoryRequestScope` |  |  |

Returns: `IntentionReceipt`

### Method `IntentionStore.sweep_expired`

Demote every intention with ``expires_at <= now`` and return how many rows were removed.

For each, in one transaction: the upsert of an explicit ``fact`` with event_id
``intention-demote:<intention_id>``, value ``{"past_intention": statement, "due_at": iso}``
and the intention's evidence; then the row is deleted whatever the receipt
(``applied``/``duplicate``: demoted; ``ignored``: the claim was forgotten).
A failed or unaccepted upsert leaves the row for the next sweep.
Idempotent across crashes and concurrent callers.

`sweep_expired(*, scope: MemoryRequestScope, now: datetime) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `MemoryRequestScope` |  |  |
| `now` | `datetime` |  |  |

Returns: `int`

## Alias `MemoryRequestScope`

Re-exported from [`parrot.memory.agent_memory.models.MemoryRequestScope`](API-Reference-parrot.memory.agent_memory.models).

## Class `ProspectiveIntention`

One open intention of one user.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `intention_id` | `str` |  |  |
| `tenant_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `user_id` | `str` |  |  |
| `statement` | `str` |  |  |
| `due_at` | `datetime` |  |  |
| `expires_at` | `datetime` |  |  |
| `evidence_refs` | `tuple[str, ...]` |  |  |
| `created_at` | `datetime` |  |  |
| `updated_at` | `datetime` |  |  |
| `revision` | `int` |  |  |

## Alias `UserKnowledgeCandidate`

Re-exported from [`parrot.memory.user.models.UserKnowledgeCandidate`](API-Reference-parrot.memory.user.models).

## Alias `UserKnowledgeCommand`

Re-exported from [`parrot.memory.user.models.UserKnowledgeCommand`](API-Reference-parrot.memory.user.models).

## Alias `UserMemoryStore`

Re-exported from [`parrot.memory.user.store.UserMemoryStore`](API-Reference-parrot.memory.user.store).
