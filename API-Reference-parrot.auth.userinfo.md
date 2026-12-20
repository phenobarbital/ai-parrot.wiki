# parrot.auth.userinfo

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/auth/userinfo.py)

UserInfoService — curated, structured employee profile (FEAT-406, FEAT-999).

Single source of truth for a user's curated `EmployeeProfile`, loaded from
`auth.vw_users` via asyncdb and TTL-cached per user. It feeds (a) PBAC
`EvalContext`/attribute enrichment (TASK-2114), (b) the FEAT-999
`SessionProfileResolver`, which renders the `<userdata>` prompt layer and
backs the `UserToolkit`/`EmployeeToolkit` session tools, and (c) the
hierarchy bridge: `EmployeeProfile.employee_id` carries
`auth.vw_users.associate_id`, the same key `EMPLOYEES_TABLE` uses, so
consumers never guess a user-id prefix.

This module is the single structured source of truth for the session user's
profile: the legacy prose-based `UserInfo`/`UserProfileKB` knowledge bases
(`parrot/stores/kb/user.py`) are superseded for these consumers and are
removed by the FEAT-999 hard cut — new code must read the profile through
`UserInfoService`, never through the prose KBs.

See `sdd/specs/pbac-guardrails.spec.md` §3 Module 4 and
`sdd/specs/session-userdata-layer.spec.md` §3 Module 1.

## Class `EmployeeProfile`

Curated, structured employee profile from `auth.vw_users`.

The single structured source of truth for PBAC `EvalContext`
construction, for the FEAT-999 `SessionProfileResolver` (`<userdata>`
prompt layer) and for the `UserToolkit`/`EmployeeToolkit` session
tools — replacing ad hoc prose-fact flattening for these consumers.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `int \| str` |  | The user's unique identifier. |
| `username` | `str \| None` | `None` | The user's login/username, if known. |
| `display_name` | `str \| None` | `None` | The user's display name, if known. |
| `email` | `str \| None` | `None` | The user's email, if known. |
| `job_code` | `str \| None` | `None` | The user's job code, if known. |
| `title` | `str \| None` | `None` | The user's job title, if known. |
| `department_code` | `str \| None` | `None` | The user's department code, if known. |
| `groups` | `list[str]` | `[]` | The user's PBAC/authorization groups. |
| `programs` | `list[str]` | `[]` | The programs the user is enrolled in. |
| `worker_type` | `str \| None` | `None` | The user's worker type (e.g. "FTE"), if known. |
| `manager` | `ManagerRef \| None` | `None` | The user's manager, as a nested `ManagerRef`, or `None` if the user has no recorded manager. |
| `employee_id` | `str \| None` | `None` | Hierarchy key: `auth.vw_users.associate_id` (= `EMPLOYEES_TABLE.associate_id`), or `None` when the row has no associate id. |

## Class `ManagerRef`

Nested reference to a user's manager (resolved spec Q6).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `int \| str` |  | The manager's user id. |
| `display_name` | `str \| None` | `None` | The manager's display name, if known. |
| `email` | `str \| None` | `None` | The manager's email, if known. |

## Alias `TTLCache`

Re-exported from [`parrot.stores.kb.cache.TTLCache`](API-Reference-parrot.stores.kb.cache).

## Class `UserInfoService`

Loads and TTL-caches curated `EmployeeProfile` rows from `auth.vw_users`.

Mirrors the lazy DSN + `TTLCache` pattern used by
`parrot.stores.kb.user.UserInfo`/`UserProfileKB` (`stores/kb/user.py`),
but returns a single structured Pydantic model instead of prose facts.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `str \| None` | `None` | Optional explicit Postgres DSN. When omitted, lazily resolved from `querysource.conf` (same pattern as `stores/kb/user.py:25-26`) on first use. |
| `cache_ttl` | `int` | `600` | TTL (seconds) for cached profiles. Defaults to 600 (10 minutes), mirroring `stores/kb/user.py:27-30`. |
| `cache_max_size` | `int` | `500` | Maximum number of cached profiles. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `logger` |  | Standard Python logger. |

### Method `UserInfoService.get_profile`

Fetch (or return the cached) curated `EmployeeProfile` for `user_id`.

`get_profile(user_id: Any) -> EmployeeProfile | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `Any` |  | The user's unique identifier. |

Returns: `EmployeeProfile | None` — The `EmployeeProfile`, or `None` if no matching row exists in `auth.vw_users` (never raises for a missing row).

### Method `UserInfoService.get_profile_by_email`

Fetch the curated `EmployeeProfile` whose email matches `email`.

The match is case-insensitive. Used by chat integrations (MS Teams,
Slack) that know the user's email but not their navigator user id.

`get_profile_by_email(email: str) -> EmployeeProfile | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `email` | `str` |  | The email address to look up. |

Returns: `EmployeeProfile | None` — The `EmployeeProfile` when exactly one `auth.vw_users` row matches; `None` when the email is blank, when no row matches, or when more than one row matches (an ambiguous identity is never resolved).

## Alias `lazy_import`

Re-exported from [`parrot._imports.lazy_import`](API-Reference-parrot._imports).

## Attribute `logger`
