# parrot.tools.employee_toolkit

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/tools/employee_toolkit.py)

Employee directory tools with per-target authorization (FEAT-999).

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](API-Reference-parrot.tools.toolkit).

## Class `AccessScope`

Visibility granted to an authenticated employee-directory caller.

## Alias `EmployeeRecord`

Re-exported from [`parrot.auth.hierarchy.EmployeeRecord`](API-Reference-parrot.auth.hierarchy).

## Class `EmployeeToolkit`

Organisation directory and hierarchy, limited to what the caller may see.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `resolver` | `SessionProfileResolver \| None` | `None` | Shared ``SessionProfileResolver`` owning the userinfo and hierarchy backends. Defaults to a new ``SessionProfileResolver()``. |
| `scope_groups` | `Mapping[str, AccessScope] \| None` | `None` | Optional replacement mapping from group/role name to :class:`AccessScope`. When omitted, :attr:`DEFAULT_SCOPE_GROUPS` is used. Pass an empty mapping to disable group-based elevation. |
| `**kwargs` | `Any` | `{}` | Forwarded to :class:`AbstractToolkit`. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `MAX_RESULTS` | `int` |  |
| `DEFAULT_SCOPE_GROUPS` | `Mapping[str, AccessScope]` |  |

### Method `EmployeeToolkit.get_info`

Return basic information for a visible employee id or email.

`get_info(employee: str) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `employee` | `str` |  | Target employee identifier or corporate email address. |

Returns: `dict` — Structured dict with ``status`` (``"ok"``, ``"forbidden"``, or ``"unavailable"``) and the serialized ``employee`` record on success.

### Method `EmployeeToolkit.get_managers`

Return a visible employee's managers with positive bounded levels.

`get_managers(employee: str, levels: int | None = 1) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `employee` | `str` |  | Target employee identifier or corporate email address. |
| `levels` | `int \| None` | `1` | Number of management levels to traverse upwards (``1`` for direct manager, ``None`` for the full chain). Must be ``>= 1`` when provided. |

Returns: `dict` — Structured dict containing visible ``managers``, ``count``, and ``truncated`` on success, or an error envelope. Only employees visible under the caller's access scope are listed; an empty list carries ``message`` and does not mean the employee has none.

### Method `EmployeeToolkit.get_colleagues`

Return colleagues visible under the caller's scope.

`get_colleagues(employee: str) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `employee` | `str` |  | Target employee identifier or corporate email address. |

Returns: `dict` — Structured dict containing visible ``colleagues``, ``count``, and ``truncated`` on success, or an error envelope. Only employees visible under the caller's access scope are listed; an empty list carries ``message`` and does not mean the employee has none.

### Method `EmployeeToolkit.get_reports`

Return reports for a visible employee within the caller's scope.

`get_reports(employee: str, depth: int | None = 1) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `employee` | `str` |  | Target employee identifier or corporate email address. |
| `depth` | `int \| None` | `1` | Number of reporting levels downwards (``1`` for direct reports, ``n`` for ``n`` levels, ``None`` for the full subtree). Must be ``>= 1`` when provided. |

Returns: `dict` — Structured dict containing visible ``reports``, ``count``, and ``truncated`` on success, or an error envelope. Only employees visible under the caller's access scope are listed; an empty list carries ``message`` and does not mean the employee has none.

### Method `EmployeeToolkit.get_relationship`

Return a relationship only when both employees are visible.

`get_relationship(employee: str, other_employee: str) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `employee` | `str` |  | First employee identifier or corporate email address. |
| `other_employee` | `str` |  | Second employee identifier or corporate email address. |

Returns: `dict` — Structured dict with ``relationship`` and ``level`` on success, or an error envelope when either operand is inaccessible or unknown.

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Alias `SessionProfile`

Re-exported from [`parrot.auth.session_profile.SessionProfile`](API-Reference-parrot.auth.session_profile).

## Alias `SessionProfileResolver`

Re-exported from [`parrot.auth.session_profile.SessionProfileResolver`](API-Reference-parrot.auth.session_profile).

## Alias `ambient_permission_context`

Re-exported from [`parrot.tools.ambient_context.ambient_permission_context`](API-Reference-parrot.tools.ambient_context).

## Alias `bind_tool_caller`

Re-exported from [`parrot.auth.session_profile.bind_tool_caller`](API-Reference-parrot.auth.session_profile).

## Alias `resolve_session_user_id`

Re-exported from [`parrot.auth.session_profile.resolve_session_user_id`](API-Reference-parrot.auth.session_profile).

## Alias `tool_caller`

Re-exported from [`parrot.auth.session_profile.tool_caller`](API-Reference-parrot.auth.session_profile).
