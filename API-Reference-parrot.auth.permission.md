# parrot.auth.permission

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/auth/permission.py)

Permission data models for granular tool/toolkit access control.

This module provides foundational data structures for the permission system:
- UserSession: Immutable session carrying user identity and role claims
- PermissionContext: Request-scoped wrapper with session and metadata
- to_eval_context: Bridge function from PermissionContext to EvalContext

These are lightweight structures that flow through the execution chain,
enabling Layer 1 (filtering) and Layer 2 (enforcement) permission checks.

## Class `PermissionContext`

Request-scoped wrapper grouping session with extra context.

This is the primary object passed through the permission checking pipeline.
It wraps an immutable UserSession with mutable request-specific metadata.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `UserSession` |  |  |
| `request_id` | `Optional[str]` | `None` |  |
| `channel` | `Optional[str]` | `None` |  |
| `trace_context` | `Optional[TraceContext]` | `None` |  |
| `extra` | `dict[str, Any]` | `dict()` |  |
| `channel_user_id` | `Optional[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `UserSession` |  | The underlying UserSession with identity and roles. |
| `request_id` | `Optional[str]` | `None` | Optional request/correlation ID for tracing. |
| `channel` | `Optional[str]` | `None` | Optional originating channel (e.g., ``"telegram"``, ``"agentalk"``, ``"teams"``, ``"api"``). Toolkits that perform per-user credential resolution (OAuth 2.0 3LO, etc.) use this to scope token storage and authorization callbacks. ``None`` by default for backward compatibility with callers that don't yet propagate the channel. |
| `trace_context` | `Optional[TraceContext]` | `None` | Optional W3C-compatible trace context for lifecycle event propagation across agent → tool and agent → sub-agent boundaries. ``None`` by default; populated by TASK-1193 (AbstractBot) and read by TASK-1195 (AbstractTool) to mint child spans. |
| `extra` | `dict[str, Any]` | `field(default_factory=dict)` | Additional request-scoped metadata (e.g., source IP, API version). |
| `channel_user_id` | `Optional[str]` | `None` | Trusted raw identity on ``channel`` (e.g. the Teams AAD oid). Set only by channel code from a validated session; never from tool arguments or card data. ``None`` by default. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `user_id` | `str` | Get the user ID from the underlying session. |
| `tenant_id` | `str` | Get the tenant ID from the underlying session. |
| `roles` | `frozenset[str]` | Get the roles from the underlying session. |

### Method `PermissionContext.has_role`

Check if session has a specific role.

`has_role(role: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `role` | `str` |  | Role name to check. |

Returns: `bool` — True if the role is present.

### Method `PermissionContext.has_any_role`

Check if session has any of the specified roles.

`has_any_role(roles: set[str] | frozenset[str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `roles` | `set[str] \| frozenset[str]` |  | Set of role names to check. |

Returns: `bool` — True if at least one role is present.

## Alias `TraceContext`

Re-exported from [`parrot.core.events.lifecycle.TraceContext`](API-Reference-parrot.core.events.lifecycle).

## Class `UserSession`

Minimal session carrying identity and role claims.

Immutable and hashable — safe for use as cache keys in permission resolvers.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `tenant_id` | `str` |  |  |
| `roles` | `frozenset[str]` |  |  |
| `metadata` | `dict[str, Any]` | `dict()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Unique identifier for the user. |
| `tenant_id` | `str` |  | Tenant/organization identifier for multi-tenant deployments. |
| `roles` | `frozenset[str]` |  | Set of role claims (e.g., frozenset({'jira.manage', 'github.read'})). Uses frozenset for immutability and hashability. |
| `metadata` | `dict[str, Any]` | `field(default_factory=dict, hash=False, compare=False)` | Optional additional session metadata (e.g., auth provider info). Note: metadata dict contents should be immutable for cache safety. |

### Method `UserSession.has_role`

Check if session has a specific role.

`has_role(role: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `role` | `str` |  | Role name to check. |

Returns: `bool` — True if the role is present in the session's roles.

### Method `UserSession.has_any_role`

Check if session has any of the specified roles.

`has_any_role(roles: set[str] | frozenset[str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `roles` | `set[str] \| frozenset[str]` |  | Set of role names to check. |

Returns: `bool` — True if at least one role is present.

## Function `build_principal_context`

Build a minimal ``PermissionContext`` for a bare principal identifier.

Used wherever a caller has an authenticated identity (a REST session's
user id, a recipe's ``schedule.principal``, ...) but no pre-built
``PermissionContext`` — e.g. FEAT-324's recipe replay triggers (chat
tool, REST, scheduler), all of which must propagate a REAL
``PermissionContext`` to ``DatasetManager`` so its PBAC/data-plane guards
apply to replay exactly as they do to live use (a falsy ``pctx`` makes
those guards fail OPEN — see ``DatasetManager._filter_dataset_info_columns``
and friends, all guarded by ``if not self._policy_guard or not pctx``).

`build_principal_context(principal: str, *, channel: str, tenant_id: Optional[str] = None, roles: Optional[frozenset[str]] = None) -> PermissionContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `str` |  | Bare identity string (user id / service-account id). |
| `channel` | `str` |  | Originating channel (e.g. ``"scheduler"``, ``"rest"``, ``"chat"``) — propagated to ``PermissionContext.channel``. |
| `tenant_id` | `Optional[str]` | `None` | Tenant/org identifier. Defaults to ``principal`` when not given — a documented simplification (no generic session -> tenant_id resolution exists yet in this codebase); pass a real tenant id when the caller has one. |
| `roles` | `Optional[frozenset[str]]` | `None` | Role claims for policy evaluation. Defaults to an empty ``frozenset`` when not given — role-gated PBAC policies will deny by default until real roles are threaded in by the caller. |

Returns: `PermissionContext` — A ``PermissionContext`` wrapping a minimal ``UserSession``.

## Function `identity_eval_context`

EvalContext and tenant pair for a host-authorized identity (FEAT-975).

`identity_eval_context(context: PermissionContext, request: Optional[web.Request]) -> tuple[EvalContext, int, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `PermissionContext` |  | The identity the host authorized. |
| `request` | `Optional[web.Request]` |  | The live request, or ``None`` when the caller has none. |

Returns: `tuple[EvalContext, int, int]` — ``(eval_context, org_id, client_id)``. The pair is the identity's own ``org_id`` / ``client_id`` when it carries one, else the one navigator-auth resolves for ``request``, else ``(1, 1)``. ``0`` is a valid tenant id and is kept.

Raises:

- `TypeError` — ``metadata["groups"]`` / ``["programs"]`` (when present) is not a
list/tuple/set/frozenset, they or ``session.roles`` hold a non-``str`` element, or
exactly one of ``metadata["org_id"]`` / ``["client_id"]`` is given, or either is
not an ``int`` (``bool`` is rejected).

## Function `permission_userinfo`

The userinfo mapping the PDP evaluates for ``context`` (the mapping ``to_eval_context`` builds).

`permission_userinfo(context: PermissionContext) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `PermissionContext` |  | The AI-Parrot permission context carrying user session data. |

Returns: `dict[str, Any]` — ``username``, ``user_id``, ``tenant_id``, ``groups``, ``roles`` and ``programs``.

## Function `to_eval_context`

Bridge a PermissionContext to a navigator-auth EvalContext.

Creates a minimal ``EvalContext`` that the ``PolicyEvaluator`` can use
to evaluate PBAC policies.  Extracts ``username``, ``groups``, ``roles``,
and ``programs`` from the ``UserSession.metadata`` where available.

`to_eval_context(context: PermissionContext) -> EvalContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `PermissionContext` |  | The AI-Parrot permission context carrying user session data. |

Returns: `EvalContext` — An ``EvalContext`` instance populated with the session's userinfo.

Raises:

- `ImportError` — If navigator-auth is not installed.
