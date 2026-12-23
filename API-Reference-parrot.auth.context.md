# parrot.auth.context

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/auth/context.py)

Integration-agnostic per-user context.

Carried across integrations (Telegram, MS Teams, Slack, HTTP) so bots and
tools can react to a specific end user without coupling to a channel-
specific session model.

Wrappers are responsible for building a ``UserContext`` from their own
session object and passing it to ``AbstractBot.post_login`` and
``AbstractBot.clone_for_user``.

This module also hosts the shared ``_pctx_var`` :class:`contextvars.ContextVar`
used by ``DatasetManager`` and ``DatabaseQueryTool`` to propagate the current
``PermissionContext`` across async call boundaries without coupling those
modules to each other.

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Class `UserContext`

Channel-agnostic identity snapshot for a single end user.

Built by the integration wrapper at authentication time (or lazily on
first authenticated message) and passed to the agent so per-user
initialization (credentials, tool bindings, caches) can happen without
leaking integration types into bot code.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  |  |
| `user_id` | `str` |  |  |
| `display_name` | `Optional[str]` | `None` |  |
| `email` | `Optional[str]` | `None` |  |
| `session_id` | `Optional[str]` | `None` |  |
| `metadata` | `Dict[str, Any]` | `dict()` |  |
| `tenant` | `Optional[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  | Short identifier of the source channel (``"telegram"``, ``"msteams"``, ``"slack"``, ``"http"``). |
| `user_id` | `str` |  | Stable per-channel user identifier used to look up credentials (e.g. ``"tg:123456"`` or a Navigator user id). |
| `display_name` | `Optional[str]` | `None` | Human-readable name. Optional. |
| `email` | `Optional[str]` | `None` | Primary email address. Optional. |
| `session_id` | `Optional[str]` | `None` | Stable session id for conversation memory keying. Optional — the bot falls back to its own conventions when absent. |
| `metadata` | `Dict[str, Any]` | `field(default_factory=dict)` | Free-form extras an integration wants to pass through (e.g. ``{"jira_account_id": ..., "telegram_username": ...}``). Frozen-dataclass mutability is intentionally restricted; pass a fresh ``UserContext`` when the state changes. |
| `tenant` | `Optional[str]` | `None` | Server-resolved tenant of the user, or ``None`` for the global scope. Never taken from client input. |
