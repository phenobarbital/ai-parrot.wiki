# parrot.tools.user_toolkit

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/tools/user_toolkit.py)

Self-scoped employee profile and hierarchy tools (FEAT-999).

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](API-Reference-parrot.tools.toolkit).

## Alias `SessionProfileResolver`

Re-exported from [`parrot.auth.session_profile.SessionProfileResolver`](API-Reference-parrot.auth.session_profile).

## Class `UserToolkit`

Information about the authenticated user and their place in the organisation.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `resolver` | `SessionProfileResolver \| None` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `MAX_RESULTS` | `int` |  |

### Method `UserToolkit.get_my_profile`

Return the authenticated user's EmployeeProfile as JSON.

`get_my_profile() -> dict`

Returns: `dict`

### Method `UserToolkit.get_my_managers`

Return managers upwards: one direct manager, None the bounded chain.

`get_my_managers(levels: int | None = 1) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `levels` | `int \| None` | `1` |  |

Returns: `dict`

### Method `UserToolkit.get_my_colleagues`

Return employees sharing the authenticated user's direct manager.

`get_my_colleagues() -> dict`

Returns: `dict`

### Method `UserToolkit.get_my_reports`

Return reports to depth, or the bounded subtree when depth is None.

`get_my_reports(depth: int | None = 1) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `depth` | `int \| None` | `1` |  |

Returns: `dict`

### Method `UserToolkit.get_my_hierarchy`

Return the same manager/director/count summary used by userdata.

`get_my_hierarchy() -> dict`

Returns: `dict`

## Alias `bind_tool_caller`

Re-exported from [`parrot.auth.session_profile.bind_tool_caller`](API-Reference-parrot.auth.session_profile).

## Alias `tool_caller`

Re-exported from [`parrot.auth.session_profile.tool_caller`](API-Reference-parrot.auth.session_profile).
