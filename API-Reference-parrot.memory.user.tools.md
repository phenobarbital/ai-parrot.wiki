# parrot.memory.user.tools

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/memory/user/tools.py)

Request-scoped user-memory tools (FEAT-942 M6): confirmation and prospective intentions.

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](API-Reference-parrot.tools.toolkit).

## Alias `IntentionStore`

Re-exported from [`parrot.memory.user.intentions.IntentionStore`](API-Reference-parrot.memory.user.intentions).

## Alias `MemoryRequestScope`

Re-exported from [`parrot.memory.agent_memory.models.MemoryRequestScope`](API-Reference-parrot.memory.agent_memory.models).

## Alias `UserKnowledge`

Re-exported from [`parrot.memory.user.models.UserKnowledge`](API-Reference-parrot.memory.user.models).

## Alias `UserKnowledgeCommand`

Re-exported from [`parrot.memory.user.models.UserKnowledgeCommand`](API-Reference-parrot.memory.user.models).

## Alias `UserMemoryStore`

Re-exported from [`parrot.memory.user.store.UserMemoryStore`](API-Reference-parrot.memory.user.store).

## Class `UserMemoryToolkit`

Request-scoped user-memory tools. Scope comes only from ``current_memory_scope()``.

Every tool fails closed with ``ValueError`` when no scope is bound or it has no user_id.
Mutating tools mint ``event_id = "um:<turn_id>:<sha256(tool|args)[:16]>"`` so a retried
call in the same turn is a duplicate. Tool arguments never carry identity.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `UserMemoryStore` |  |  |
| `intentions` | `IntentionStore \| None` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `tool_prefix` | `str` |  |

### Method `UserMemoryToolkit.list_pending_memories`

List facts inferred about the user that await their confirmation (id, revision, kind, value).

`list_pending_memories(limit: int = 20) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `20` |  |

Returns: `list[dict[str, Any]]`

### Method `UserMemoryToolkit.confirm_memory`

Confirm a pending inferred fact. Call only after the user explicitly agreed in this conversation.

`confirm_memory(knowledge_id: str, expected_revision: int) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `knowledge_id` | `str` |  |  |
| `expected_revision` | `int` |  |  |

Returns: `dict[str, Any]`

### Method `UserMemoryToolkit.reject_memory`

Discard a pending inferred fact the user said is wrong; it will not be proposed again.

`reject_memory(knowledge_id: str, expected_revision: int) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `knowledge_id` | `str` |  |  |
| `expected_revision` | `int` |  |  |

Returns: `dict[str, Any]`

### Method `UserMemoryToolkit.create_intention`

Remember something the user intends to do, to bring it up in a later conversation when it is due.

This does not send a notification. ``due_at`` must be an ISO-8601 datetime with a UTC
offset (for example 2026-12-04T09:00:00+01:00); resolve relative dates yourself.

`create_intention(statement: str, due_at: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `statement` | `str` |  |  |
| `due_at` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `UserMemoryToolkit.list_intentions`

List the user's open intentions with id, revision, due time and whether each is due.

`list_intentions() -> list[dict[str, Any]]`

Returns: `list[dict[str, Any]]`

### Method `UserMemoryToolkit.reschedule_intention`

Move an open intention to a new ISO-8601 datetime with a UTC offset.

`reschedule_intention(intention_id: str, expected_revision: int, due_at: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `intention_id` | `str` |  |  |
| `expected_revision` | `int` |  |  |
| `due_at` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `UserMemoryToolkit.complete_intention`

Mark an intention as done once the user confirms it; it stops being brought up.

`complete_intention(intention_id: str, expected_revision: int) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `intention_id` | `str` |  |  |
| `expected_revision` | `int` |  |  |

Returns: `dict[str, Any]`

### Method `UserMemoryToolkit.cancel_intention`

Cancel and erase an open intention at the user's request.

`cancel_intention(intention_id: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `intention_id` | `str` |  |  |

Returns: `dict[str, Any]`

## Alias `current_memory_scope`

Re-exported from [`parrot.memory.agent_memory.runtime.current_memory_scope`](API-Reference-parrot.memory.agent_memory.runtime).
