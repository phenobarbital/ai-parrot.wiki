# parrot.auth.session_profile

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/auth/session_profile.py)

Trusted request-scoped profiles and escaped userdata rendering (FEAT-999).

One request-scoped ``SessionProfile`` is built from ``UserInfoService`` (plus
``EmployeeHierarchyService`` for the hierarchy summary) and bound to a module
``ContextVar`` for the running task. The identity comes only from
server-resolved sources — an explicit or ambient ``PermissionContext``, or the
authenticated request of the bound ``RequestContext`` — never from client
input (``ask(user_id=...)``, body, query or headers) and never from
``RequestContext.user_id``. Nothing is stored on a bot, service or toolkit
instance beyond backend handles.

## Attribute `DEFAULT_USERDATA_FIELDS`

Type: `tuple[str, ...]`

## Alias `EmployeeHierarchyService`

Re-exported from [`parrot.auth.hierarchy.EmployeeHierarchyService`](API-Reference-parrot.auth.hierarchy).

## Alias `EmployeeProfile`

Re-exported from [`parrot.auth.userinfo.EmployeeProfile`](API-Reference-parrot.auth.userinfo).

## Alias `EmployeeRecord`

Re-exported from [`parrot.auth.hierarchy.EmployeeRecord`](API-Reference-parrot.auth.hierarchy).

## Class `HierarchySummary`

Manager, director and peer/report counts for the authenticated subject.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `manager` | `EmployeeRecord \| None` | `None` |  |
| `director` | `EmployeeRecord \| None` | `None` |  |
| `colleagues_count` | `int` | `0` |  |
| `direct_reports_count` | `int` | `0` |  |

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Class `SessionProfile`

Request snapshot shared by prompt rendering and tool calls.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `profile` | `EmployeeProfile` |  |  |
| `hierarchy` | `HierarchySummary \| None` | `None` |  |

## Class `SessionProfileResolver`

Own backend handles only; keep every user's snapshot in task context.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `userinfo` | `UserInfoService \| None` | `None` |  |
| `hierarchy` | `EmployeeHierarchyService \| None` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `hierarchy` | `EmployeeHierarchyService` | Construct the hierarchy service only on its first use. |

### Method `SessionProfileResolver.resolve`

Reuse a matching sufficient snapshot; resolve or enrich it fail-soft otherwise.

`resolve(permission_context: PermissionContext | None = None, *, include_hierarchy: bool = False) -> SessionProfile | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `permission_context` | `PermissionContext \| None` | `None` | Explicit caller identity (wins over ambient and request identity). |
| `include_hierarchy` | `bool` | `False` | Whether the snapshot must carry a ``HierarchySummary``. |

Returns: `SessionProfile | None` — The task-bound ``SessionProfile`` for the trusted user, or ``None`` when no trusted identity exists or the profile cannot be loaded. Backend failures log a warning and degrade to a profile-only snapshot (or ``None``); they never propagate.

## Alias `UserInfoService`

Re-exported from [`parrot.auth.userinfo.UserInfoService`](API-Reference-parrot.auth.userinfo).

## Class `UserdataConfig`

Validated opt-in userdata configuration; disabled by default.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` | `False` |  |
| `fields` | `tuple[str, ...]` | `DEFAULT_USERDATA_FIELDS` |  |
| `hierarchy` | `bool` | `False` |  |

### Method `UserdataConfig.coerce`

Normalize configuration, rejecting unknown keys and profile field names.

`coerce(value: UserdataConfig | dict | bool | None) -> UserdataConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `UserdataConfig \| dict \| bool \| None` |  | ``None``/``False`` (disabled defaults), ``True`` (enabled with defaults), a mapping (validated; unknown keys rejected by ``extra="forbid"``) or an existing ``UserdataConfig``. |

Returns: `UserdataConfig` — A validated, frozen ``UserdataConfig``.

Raises:

- `ValidationError` — If a mapping contains unknown keys or invalid
field names.
- `TypeError` — If ``value`` is of any other type.

## Alias `ambient_permission_context`

Re-exported from [`parrot.tools.ambient_context.ambient_permission_context`](API-Reference-parrot.tools.ambient_context).

## Function `bind_tool_caller`

Replace this task's tool caller, including with None.

`bind_tool_caller(permission_context: PermissionContext | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `permission_context` | `PermissionContext \| None` |  |  |

## Alias `current_context`

Re-exported from [`parrot.utils.helpers.current_context`](API-Reference-parrot.utils.helpers).

## Function `current_session_profile`

Return this task's snapshot only when its subject equals user_id.

`current_session_profile(user_id: str) -> SessionProfile | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |

Returns: `SessionProfile | None`

## Function `render_userdata`

Render configured fields in order and hierarchy lines with html.escape values.

`render_userdata(snapshot: SessionProfile, config: UserdataConfig) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `snapshot` | `SessionProfile` |  | The request's ``SessionProfile``. |
| `config` | `UserdataConfig` |  | The validated ``UserdataConfig`` selecting fields and whether the hierarchy summary is rendered. |

Returns: `str` — One ``key: value`` line per configured field with a non-empty value (order preserved, every value ``html.escape``d), then the hierarchy lines (manager, director, colleague and direct-report counts — zero counts are rendered). An empty string when nothing remains.

## Function `resolve_session_user_id`

Resolve explicit context, ambient context, then authenticated bound request.

Only server-resolved identity sources are consulted, in order: the
explicit ``PermissionContext`` argument, the ambient permission context
bound for this task, then the authenticated request of the bound
``RequestContext`` via ``session_identity.resolve_user_id``.
``RequestContext.user_id`` and every form of request input (``ask``
kwargs, body, query, headers) are never consulted.

`resolve_session_user_id(permission_context: PermissionContext | None = None) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `permission_context` | `PermissionContext \| None` | `None` | Explicit caller identity, when the caller has one. |

Returns: `str | None` — The trusted user id as a string, or ``None`` when no trusted identity can be resolved.

## Alias `resolve_user_id`

Re-exported from [`parrot.auth.session_identity.resolve_user_id`](API-Reference-parrot.auth.session_identity).

## Function `tool_caller`

Return the tool caller bound in this task.

`tool_caller() -> PermissionContext | None`

Returns: `PermissionContext | None`
