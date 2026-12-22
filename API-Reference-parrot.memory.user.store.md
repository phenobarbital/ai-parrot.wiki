# parrot.memory.user.store

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/memory/user/store.py)

Scoped user knowledge in independent tables of the configured SQLite database.

## Alias `ChatStorageEvidenceRef`

Re-exported from [`parrot.memory.agent_memory.models.ChatStorageEvidenceRef`](API-Reference-parrot.memory.agent_memory.models).

## Alias `EVENT_REF_PREFIX`

Re-exported from [`parrot.memory.agent_memory.models.EVENT_REF_PREFIX`](API-Reference-parrot.memory.agent_memory.models).

## Attribute `EvidenceTenantResolver`

## Class `ForgetPrincipal`

The trusted principal whose committed forget queued a derived-page invalidation.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `tenant_id` | `str` | Tenant of the forget. |
| `agent_id` | `str` | Agent whose user memory held the forgotten fact. |
| `user_id` | `str` | User who forgot the fact. |

## Attribute `MAX_QUERY_CHARS`

Longest profile or recall query, in characters, that the store accepts.

## Alias `MemoryRequestScope`

Re-exported from [`parrot.memory.agent_memory.models.MemoryRequestScope`](API-Reference-parrot.memory.agent_memory.models).

## Alias `UserKnowledge`

Re-exported from [`parrot.memory.user.models.UserKnowledge`](API-Reference-parrot.memory.user.models).

## Alias `UserKnowledgeCandidate`

Re-exported from [`parrot.memory.user.models.UserKnowledgeCandidate`](API-Reference-parrot.memory.user.models).

## Alias `UserKnowledgeCommand`

Re-exported from [`parrot.memory.user.models.UserKnowledgeCommand`](API-Reference-parrot.memory.user.models).

## Alias `UserMemoryReceipt`

Re-exported from [`parrot.memory.user.models.UserMemoryReceipt`](API-Reference-parrot.memory.user.models).

## Class `UserMemoryStore`

Manage revisioned cross-session facts without constructing an episodic store.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  | Configured SQLite database shared safely with other memory planes. |
| `evidence_tenant_resolver` | `EvidenceTenantResolver \| None` | `None` | Optional metadata-only ChatStorage resolver. It returns the stored tenant for a live turn, or ``None`` for missing/tombstoned evidence. |

### Method `UserMemoryStore.configure`

Open this store's connection and create only its owned tables.

`configure() -> None`

### Method `UserMemoryStore.close`

Release this store's connection without affecting sibling stores.

`close() -> None`

### Method `UserMemoryStore.profile`

Return active, valid scoped knowledge in globally ranked delivery order.

`profile(*, scope: MemoryRequestScope, query: str = '', limit: int = 20) -> list[UserKnowledge]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `MemoryRequestScope` |  | Trusted identity used before any database access. |
| `query` | `str` | `''` | Optional question used only to rank profile entries. |
| `limit` | `int` | `20` | Maximum number of facts to return. |

Returns: `list[UserKnowledge]` — Active valid facts ordered by kind group, overlap, recency, and identifier.

Raises:

- `ValueError` — If identity or query arguments are invalid.

### Method `UserMemoryStore.recall`

Return any-term matches ranked across all active, valid records of the trusted user.

`recall(query: str, *, scope: MemoryRequestScope, limit: int = 5) -> list[UserKnowledge]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Literal text matched against normalized keys and values. |
| `scope` | `MemoryRequestScope` |  | Trusted identity used before any database access. |
| `limit` | `int` | `5` | Maximum number of facts to return. |

Returns: `list[UserKnowledge]` — Active facts ordered by matched terms, recency, and stable identifier.

Raises:

- `ValueError` — If identity or query arguments are invalid.

### Method `UserMemoryStore.list`

List authorized facts with their status and provenance.

`list(*, scope: MemoryRequestScope, limit: int = 100) -> list[UserKnowledge]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `MemoryRequestScope` |  | Trusted identity used before any database access. |
| `limit` | `int` | `100` | Maximum number of history rows to return. |

Returns: `list[UserKnowledge]` — Scoped facts, including pending and superseded history.

Raises:

- `ValueError` — If identity or limit arguments are invalid.

### Method `UserMemoryStore.upsert`

Apply an idempotent CAS candidate, keeping inference pending.

`upsert(command: UserKnowledgeCommand, *, scope: MemoryRequestScope) -> UserMemoryReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `UserKnowledgeCommand` |  | Validated upsert command and retry-stable event identity. |
| `scope` | `MemoryRequestScope` |  | Trusted principal; candidate data cannot override it. |

Returns: `UserMemoryReceipt` — A receipt for the committed mutation, duplicate, or conflict.

Raises:

- `ValueError` — If identity is missing or the command is not an upsert.

### Method `UserMemoryStore.correct`

Keep superseded history while making the latest valid explicit correction active.

`correct(command: UserKnowledgeCommand, *, scope: MemoryRequestScope) -> UserMemoryReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `UserKnowledgeCommand` |  | Explicit correction with target ID and expected revision. |
| `scope` | `MemoryRequestScope` |  | Trusted principal used for the target lookup. |

Returns: `UserMemoryReceipt` — A receipt for the committed correction, duplicate, conflict, or ignored target.

Raises:

- `ValueError` — If identity is missing or the command is not a correction.

### Method `UserMemoryStore.forget`

Delete a fact, suppress stale replay, and retain derivative invalidation work.

`forget(command: UserKnowledgeCommand, *, scope: MemoryRequestScope) -> UserMemoryReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `UserKnowledgeCommand` |  | Revision-checked forget command with a retry-stable event identity. |
| `scope` | `MemoryRequestScope` |  | Trusted principal used before target lookup or mutation. |

Returns: `UserMemoryReceipt` — A receipt for the committed erasure, duplicate, conflict, or unknown target.

Raises:

- `ValueError` — If identity is missing or the command is not a forget operation.

### Method `UserMemoryStore.resolve_pending`

Confirm or reject one ``pending`` record, idempotently by ``event_id``.

Same transaction shape as ``correct``: ``BEGIN IMMEDIATE``, ``_event_replay``,
``_record_event``. Unknown target or unavailable evidence -> ``ignored``. Target not
``pending`` or revision mismatch -> ``conflict``.

confirm: status -> ``active`` and ``confirmed_at`` = now, in place (same knowledge_id,
same revision, provenance unchanged). An ``active`` record with the same kind,
non-null normalized_key and context is superseded first and becomes ``supersedes_id``.
reject: the record and its events are deleted and a suppression marker for its claim
is written with the record's evidence hashes; no derivative forget is queued.

`resolve_pending(command: UserKnowledgeCommand, *, scope: MemoryRequestScope) -> UserMemoryReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `UserKnowledgeCommand` |  | A ``confirm`` or ``reject`` command with target ID and expected revision. |
| `scope` | `MemoryRequestScope` |  | Trusted principal used before any lookup or mutation. |

Returns: `UserMemoryReceipt` — A receipt for the committed change, duplicate, conflict, or ignored target.

Raises:

- `ValueError` — missing identity, or an operation other than confirm/reject.

### Method `UserMemoryStore.transaction`

Yield the configured connection inside ``BEGIN IMMEDIATE`` under the lifecycle lock.

Commits on normal exit and rolls back (via ``_rollback``) on any ``BaseException``.
The lock is not re-entrant: a caller must never invoke another public method of this
store inside the block.

`transaction() -> AsyncIterator[aiosqlite.Connection]`

Returns: `AsyncIterator[aiosqlite.Connection]`

### Method `UserMemoryStore.derivative_forget_principals`

Return every principal with derived-page invalidations still queued.

`derivative_forget_principals() -> tuple[ForgetPrincipal, ...]`

Returns: `tuple[ForgetPrincipal, ...]` — The distinct principals of the queue, in a stable order. Empty when nothing is pending.

### Method `UserMemoryStore.derivative_forgets`

Return the source episodes this principal's committed forgets queued for derived-page invalidation.

Only the principal's own entries are returned, whatever forget event queued them: an entry another
principal queued is never handed to this one, even under a shared forget event id.

`derivative_forgets(principal: ForgetPrincipal, *, after: str | None = None, limit: int = _ID_BATCH) -> tuple[str, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `ForgetPrincipal` |  | Principal whose queue is read. |
| `after` | `str \| None` | `None` | Return only episode ids after this one, to page past entries still waiting. |
| `limit` | `int` | `_ID_BATCH` | Maximum number of entries returned. |

Returns: `tuple[str, ...]` — Queued source-episode ids in id order. Empty when nothing more is pending for the principal.

Raises:

- `ValueError` — If ``limit`` is not between 1 and 500.

### Method `UserMemoryStore.complete_derivative_forgets`

Drop this principal's queued derived-page invalidations once they were handled.

`complete_derivative_forgets(principal: ForgetPrincipal, episode_ids: Sequence[str]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `ForgetPrincipal` |  | Principal whose queue is updated; another principal's entries are never removed. |
| `episode_ids` | `Sequence[str]` |  | Source episodes whose invalidation was carried out or can never apply. |

Returns: `int` — Number of queue entries removed.

## Alias `query_terms`

Re-exported from [`parrot.memory.lexical.query_terms`](API-Reference-parrot.memory.lexical).

## Alias `response_episode_id`

Re-exported from [`parrot.memory.agent_memory.models.response_episode_id`](API-Reference-parrot.memory.agent_memory.models).
