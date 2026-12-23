# parrot.auth.exceptions

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/auth/exceptions.py)

Authentication and authorization exceptions for AI-Parrot.

This module defines exceptions that toolkits can raise when the framework
needs to surface an authorization requirement back to the caller (typically
the LLM, through :class:`parrot.tools.manager.ToolManager`).

## Alias `AuthRequiredPayload`

Re-exported from [`parrot.auth.credentials.AuthRequiredPayload`](API-Reference-parrot.auth.credentials).

## Class `AuthorizationRequired`

Raised when a toolkit needs user authorization before operating.

``ToolManager.execute_tool`` catches this exception and converts it into
a :class:`parrot.tools.abstract.ToolResult` with
``status='authorization_required'``.  The metadata carries the
``auth_url`` and ``provider`` so the agent/LLM can present an actionable
link to the end user.

Typical producer: a toolkit's :meth:`_pre_execute` hook that resolves
per-user OAuth 2.0 tokens from Redis and discovers none are on file.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |
| `message` | `str` |  |  |
| `auth_url` | `Optional[str]` | `None` |  |
| `provider` | `str` | `'unknown'` |  |
| `scopes` | `Optional[List[str]]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `tool_name` |  | Name of the tool that failed the authorization check. |
| `message` |  | Human-readable description for logs and the LLM. |
| `auth_url` |  | URL that the user should open to complete the authorization flow. ``None`` when no URL is available yet. |
| `provider` |  | Identifier of the external provider (``"jira"``, ``"github"``, ``"o365"``, …). Defaults to ``"unknown"``. |
| `scopes` | `List[str]` | Scopes that the provider should grant during consent. |

### Method `AuthorizationRequired.to_payload`

Serialize to the unified needs-auth payload.

`to_payload() -> 'AuthRequiredPayload'`

Returns: `'AuthRequiredPayload'`

## Class `SystemAccountNotProvisioned`

Raised when a scheduled/background operation needs a system-account
principal but none is provisioned (FEAT-326, Module 5).

Fail-closed guarantee: scheduled recipe refreshes MUST run under a real
:class:`~parrot.auth.permission.PermissionContext`. A falsy ``pctx`` makes
``DatasetManager``'s PBAC/data-plane guards fail OPEN, so the resolver
raises this instead of ever degrading to ``pctx=None``.
