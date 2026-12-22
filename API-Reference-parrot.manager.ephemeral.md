# parrot.manager.ephemeral

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/manager/ephemeral.py)

Ephemeral user agent lifecycle models and registry.

Provides:
- ``EphemeralAgentStatus`` — Pydantic model tracking warm-up state for an
  ephemeral (in-memory-only) user bot.
- ``EphemeralRegistry`` — In-memory dict-backed store for active ephemeral
  statuses, with per-user ownership checks and TTL expiration helpers.
- ``_warm_up`` — background coroutine that drives an ephemeral bot through
  the configure → MCP validate → RAG build pipeline.

All types are consumed by ``BotManager`` (Module 2 / TASK-1035).

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Class `EphemeralAgentStatus`

Live warm-up state for an ephemeral user bot.

Supports typed ownership: a bot may be owned by a human user
(``owner_kind="user"``) or an agent (``owner_kind="agent"``).
The legacy ``user_id: int`` constructor path is preserved via a
``model_validator`` that converts ``user_id`` → ``owner_id``/
``owner_kind="user"`` automatically (backward compatibility).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `chatbot_id` | `str` |  | Canonical string form of the bot's UUID. |
| `owner_id` | `str` |  | Canonical owner identifier (str form of user_id for users, or e.g. "agent:parent-123" for agent-owned bots). |
| `owner_kind` | `OwnerKind` | `'user'` | "user" for human-owned, "agent" for agent-owned sub-bots. |
| `phase` | `EphemeralPhase` | `'creating'` | Current lifecycle phase. |
| `progress` | `Dict[str, str]` |  | Per-subsystem progress dict (tools / mcp / rag). |
| `error` | `Optional[str]` | `None` | Human-readable error message, set when phase == "error". |
| `created_at` | `datetime` |  | UTC timestamp of registry insertion. |
| `expires_at` | `datetime` |  | UTC timestamp after which the bot may be swept. |
| `rag_mode` | `Optional[Literal['pageindex', 'vector']]` | `None` | Optional RAG mode used during warm-up. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `user_id` | `Optional[int]` | Backward-compatible alias returning the int user ID. |

## Attribute `EphemeralPhase`

## Class `EphemeralRegistry`

In-memory registry of active ephemeral bots.

Thread-safe enough for a single asyncio event loop: mutations are
protected by a ``asyncio.Lock`` to prevent TOCTOU races between the
warm-up background task and concurrent HTTP requests.

The registry is intentionally not persistent — entries live only in
process memory and vanish on restart.

The lock is created lazily (FIX-5) so it is always initialised inside
a running event loop, avoiding deprecation warnings on Python 3.10+.

### Method `EphemeralRegistry.register`

Insert or replace a status entry (keyed by chatbot_id).

`register(status: EphemeralAgentStatus) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `status` | `EphemeralAgentStatus` |  | The ``EphemeralAgentStatus`` to register. |

### Method `EphemeralRegistry.get`

Return the status if it exists and belongs to the given owner.

Accepts either the legacy ``user_id: int`` positional argument
(backward compat) or the new ``owner_id: str`` keyword argument.
Exactly one of ``user_id`` or ``owner_id`` must be supplied.

`get(chatbot_id: str, user_id: Optional[int] = None, *, owner_id: Optional[str] = None) -> Optional[EphemeralAgentStatus]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chatbot_id` | `str` |  | The bot's canonical UUID string. |
| `user_id` | `Optional[int]` | `None` | The requesting human user ID (legacy path). Converted to ``owner_id=str(user_id)`` internally. |
| `owner_id` | `Optional[str]` | `None` | The requesting owner's canonical string ID (new path). Use for agent-owned bots (e.g. ``"agent:parent-123"``). |

Returns: `Optional[EphemeralAgentStatus]` — The ``EphemeralAgentStatus`` on a hit, ``None`` on a miss or ownership mismatch.

Raises:

- `ValueError` — If neither ``user_id`` nor ``owner_id`` is provided.

### Method `EphemeralRegistry.get_all_for_user`

Return all entries owned by the human user *user_id*.

`get_all_for_user(user_id: int) -> List[EphemeralAgentStatus]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `int` |  | The owning user ID to filter by. |

Returns: `List[EphemeralAgentStatus]` — List of matching ``EphemeralAgentStatus`` objects (only ``owner_kind=="user"`` entries are included).

### Method `EphemeralRegistry.remove`

Delete the registry entry for *chatbot_id*.

`remove(chatbot_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chatbot_id` | `str` |  | The bot's canonical UUID string. |

Returns: `bool` — ``True`` if an entry was deleted, ``False`` if it was not present.

### Method `EphemeralRegistry.get_expired`

Return chatbot_ids whose ``expires_at`` is in the past.

Uses ``datetime.now(timezone.utc)`` for comparison (FIX-13).

`get_expired() -> List[str]`

Returns: `List[str]` — List of chatbot_id strings ready to be swept.

### Method `EphemeralRegistry.snapshot`

Return a shallow copy of the current store (safe for iteration).

`snapshot() -> Dict[str, EphemeralAgentStatus]`

Returns: `Dict[str, EphemeralAgentStatus]` — Dict mapping chatbot_id → EphemeralAgentStatus.

## Attribute `OwnerKind`

## Attribute `logger`
