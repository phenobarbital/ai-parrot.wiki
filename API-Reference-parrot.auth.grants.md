# parrot.auth.grants

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/auth/grants.py)

Grant subsystem for bounded approval windows (FEAT-211).

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](API-Reference-parrot.tools.abstract).

## Class `Grant`

A bounded-window approval record.

A Grant is created when a human approves a tool call via HITL. It allows
the same (owner, scope) combination to execute without re-asking until the
window expires or the grant is explicitly revoked.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `grant_id` | `str` |  | Unique identifier for this grant (auto-generated UUID). |
| `owner_id` | `str` |  | The actor who was granted permission (user_id or agent_id). |
| `scope` | `str` |  | The permission scope, e.g. ``"tool:pulumi_apply"`` or ``"tool:*"``. |
| `granted_by` | `str` |  | Identifier of the human respondent who approved. |
| `created_at` | `datetime` |  | UTC timestamp when the grant was created. |
| `expires_at` | `datetime` |  | UTC timestamp when the grant window closes. |
| `revoked` | `bool` | `False` | Whether the grant has been explicitly revoked before expiry. |

### Method `Grant.is_active`

Return True if the grant is still within its window and not revoked.

`is_active(now: Optional[datetime] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `now` | `Optional[datetime]` | `None` | Point in time to evaluate against. Defaults to UTC now. |

Returns: `bool` — True if the grant is active (not revoked, not expired).

### Method `Grant.covers`

Return True if this grant covers the requested scope.

Supports exact match and the wildcard scope ``"tool:*"``.

`covers(scope: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `str` |  | The scope to check, e.g. ``"tool:pulumi_apply"``. |

Returns: `bool` — True if this grant covers the requested scope.

## Class `GrantConfig`

Configurable defaults for the grant subsystem.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `window_seconds` | `int` |  | Default approval window in seconds (default 15 min). |
| `approval_timeout` | `float` |  | Seconds to wait for a human response before timing out and failing closed (default 120 s). |
| `default_channel` | `str` | `'telegram'` | HITL channel to use for approval requests (default ``"telegram"``). |

## Class `GrantGuard`

The Governor: decides allow / approve / deny for a tool call.

Integrates with ToolManager via ``set_grant_guard()`` (FEAT-211, TASK-1405).
The guard is invoked inside ``execute_tool()`` **before** the dispatch to
``AbstractTool.execute()``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `GrantStore` |  | The GrantStore to consult and write to. |
| `human_manager` | `Optional['HumanInteractionManager']` | `None` | Optional HITL manager for approval requests. If None, the guard operates in fail-closed mode. |
| `config` | `Optional[GrantConfig]` | `None` | Optional configuration overrides. |

### Method `GrantGuard.authorize`

Decide whether a tool call is allowed.

`authorize(*, tool: 'AbstractTool', parameters: dict, permission_context: Optional['PermissionContext'] = None) -> GuardDecision`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool` | `'AbstractTool'` |  | The tool being called. Must have a ``routing_meta`` dict. |
| `parameters` | `dict` |  | The parameters being passed to the tool (reserved for future scope parameterization). |
| `permission_context` | `Optional['PermissionContext']` | `None` | The caller's permission context. Provides ``user_id`` for grant ownership. Uses ``"anonymous"`` if None. |

Returns: `GuardDecision` — A GuardDecision indicating whether the call is allowed.

## Class `GrantStore`

Abstract interface for grant persistence.

Implementations must be thread-safe and support concurrent async access.
The in-memory implementation uses asyncio.Lock; a Redis backend can use
atomic operations.

### Method `GrantStore.grant`

Create and store a new grant.

`grant(owner_id: str, scope: str, *, granted_by: str, window_seconds: int) -> Grant`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `owner_id` | `str` |  | The actor receiving the grant. |
| `scope` | `str` |  | The permission scope being granted. |
| `granted_by` | `str` |  | Identifier of the approving human. |
| `window_seconds` | `int` |  | Duration of the approval window in seconds. |

Returns: `Grant` — The newly created Grant.

### Method `GrantStore.is_allowed`

Check whether there is an active grant covering (owner, scope).

`is_allowed(owner_id: str, scope: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `owner_id` | `str` |  | The actor whose grants to check. |
| `scope` | `str` |  | The requested scope. |

Returns: `bool` — True if an active, non-revoked, non-expired grant covers the scope.

### Method `GrantStore.revoke`

Revoke a grant immediately.

`revoke(grant_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `grant_id` | `str` |  | The unique identifier of the grant to revoke. |

Returns: `bool` — True if the grant was found and revoked; False if not found.

### Method `GrantStore.list_active`

List all active (non-expired, non-revoked) grants for an owner.

`list_active(owner_id: str) -> list[Grant]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `owner_id` | `str` |  | The actor whose active grants to list. |

Returns: `list[Grant]` — List of active Grant objects.

## Class `GuardDecision`

Result of GrantGuard.authorize().

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `allowed` | `bool` |  | Whether the tool call is permitted. |
| `reason` | `str` |  | Human-readable explanation of the decision. |
| `grant` | `Optional[Grant]` | `None` | The Grant that authorized this call (None if not allowed or if the tool did not require a grant). |

## Alias `HumanInteractionManager`

Re-exported from [`parrot.human.manager.HumanInteractionManager`](API-Reference-parrot.human.manager).

## Class `InMemoryGrantStore`

Dict-backed grant store with TTL expiry and periodic cleanup.

All mutations are protected by an asyncio.Lock to prevent TOCTOU races
under concurrent tool calls.

### Method `InMemoryGrantStore.grant`

Create and store a new grant with a fixed expiry window.

`grant(owner_id: str, scope: str, *, granted_by: str, window_seconds: int) -> Grant`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `owner_id` | `str` |  | The actor receiving the grant. |
| `scope` | `str` |  | The permission scope being granted. |
| `granted_by` | `str` |  | Identifier of the approving human. |
| `window_seconds` | `int` |  | Duration of the approval window in seconds. |

Returns: `Grant` — The newly created Grant.

### Method `InMemoryGrantStore.is_allowed`

Check whether there is an active grant covering (owner, scope).

`is_allowed(owner_id: str, scope: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `owner_id` | `str` |  | The actor whose grants to check. |
| `scope` | `str` |  | The requested scope. |

Returns: `bool` — True if at least one active grant covers the scope.

### Method `InMemoryGrantStore.revoke`

Revoke a grant immediately by marking it revoked.

`revoke(grant_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `grant_id` | `str` |  | The unique identifier of the grant to revoke. |

Returns: `bool` — True if found and revoked; False if not found.

### Method `InMemoryGrantStore.list_active`

List all active grants for an owner.

`list_active(owner_id: str) -> list[Grant]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `owner_id` | `str` |  | The actor whose active grants to list. |

Returns: `list[Grant]` — List of active (non-expired, non-revoked) Grant objects.

### Method `InMemoryGrantStore.cleanup`

Remove expired and revoked grants from memory.

`cleanup() -> int`

Returns: `int` — Number of grants removed.

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).
