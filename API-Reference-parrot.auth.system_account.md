# parrot.auth.system_account

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/auth/system_account.py)

System-account principal for scheduled/background refreshes (FEAT-326, Module 5).

Scheduled recipe refreshes (FEAT-324 scheduler trigger) have no interactive
user identity, yet ``RecipeRunner.run()`` MUST receive a real
:class:`~parrot.auth.permission.PermissionContext` — a falsy ``pctx`` makes
``DatasetManager``'s PBAC/data-plane guards fail **OPEN** (documented hazard in
``parrot/tools/infographic_recipes/runner.py``).

This module provides a **config-declared system account** (the simplest
provisioning mechanism per spec §8 — no DB, no UI) plus a **fail-closed guard**
that resolves the account to a ``PermissionContext`` and refuses to run when it
cannot (never forwarding ``pctx=None``).

Provisioning (environment variables):
    ``PARROT_SYSTEM_ACCOUNT_ID``      — the system principal id (required to
                                        enable scheduled refreshes).
    ``PARROT_SYSTEM_ACCOUNT_TENANT``  — optional tenant id (defaults to the id).
    ``PARROT_SYSTEM_ACCOUNT_ROLES``   — optional comma-separated role claims.

## Class `SystemAccount`

A provisionable, non-interactive service principal.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `account_id` | `str` |  | The system principal identifier. |
| `tenant_id` | `Optional[str]` | `None` | Optional tenant/org id (defaults to ``account_id``). |
| `roles` | `frozenset[str]` |  | Role claims for PBAC evaluation (empty by default — role-gated policies deny until real roles are provisioned). |

### Method `SystemAccount.from_env`

Build the system account from environment config, or ``None``.

`from_env() -> Optional['SystemAccount']`

Returns: `Optional['SystemAccount']` — class:`SystemAccount` when ``PARROT_SYSTEM_ACCOUNT_ID`` is set; ``None`` when the deployment has not provisioned one.

### Method `SystemAccount.to_permission_context`

Resolve this account into a :class:`PermissionContext`.

`to_permission_context(channel: str = 'scheduler') -> PermissionContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` | `'scheduler'` | Originating channel propagated to the context. |

Returns: `PermissionContext` — A real ``PermissionContext`` (never falsy).

## Alias `SystemAccountNotProvisioned`

Re-exported from [`parrot.auth.exceptions.SystemAccountNotProvisioned`](API-Reference-parrot.auth.exceptions).

## Function `resolve_system_account_context`

Resolve the system-account :class:`PermissionContext` or fail closed.

`resolve_system_account_context(channel: str = 'scheduler', account: Optional[SystemAccount] = None) -> PermissionContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` | `'scheduler'` | Originating channel for the context. |
| `account` | `Optional[SystemAccount]` | `None` | An explicit :class:`SystemAccount`; when omitted, resolved from environment config. |

Returns: `PermissionContext` — A real ``PermissionContext``.

Raises:

- `SystemAccountNotProvisioned` — When no system account is provisioned, or
(defensively) when the resolved context is falsy — never returns a
falsy context.

## Function `run_scheduled_refresh`

Run a scheduled recipe refresh under the system-account principal.

Fail-closed caller-side guard: resolves the system-account
``PermissionContext`` (raising if unresolvable) and passes it as ``pctx``.
``RecipeRunner`` is NEVER modified and ``pctx=None`` is NEVER forwarded.

`run_scheduled_refresh(runner: Any, name: str, *, params: Optional[dict] = None, recipe_owner: Optional[str] = None, channel: str = 'scheduler', account: Optional[SystemAccount] = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `runner` | `Any` |  | A ``RecipeRunner`` instance (its ``run`` coroutine is awaited). |
| `name` | `str` |  | Recipe name to replay. |
| `params` | `Optional[dict]` | `None` | Optional run parameters. |
| `recipe_owner` | `Optional[str]` | `None` | Optional recipe owner scope. |
| `channel` | `str` | `'scheduler'` | Originating channel for the resolved context. |
| `account` | `Optional[SystemAccount]` | `None` | Optional explicit :class:`SystemAccount` (else env-resolved). |

Returns: `Any` — Whatever ``runner.run`` returns (a ``RenderedArtifact``).

Raises:

- `SystemAccountNotProvisioned` — When no resolvable system account exists.
