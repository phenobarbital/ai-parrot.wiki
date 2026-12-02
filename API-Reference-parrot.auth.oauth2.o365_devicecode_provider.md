# parrot.auth.oauth2.o365_devicecode_provider

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/auth/oauth2/o365_devicecode_provider.py)

O365 device-code (headless) credential resolver — FEAT-266.

Wraps the existing :meth:`O365Client.interactive_login` device-code engine
to provide a :class:`~parrot.auth.credentials.CredentialResolver` for the
broker's ``device_code`` auth kind. CLI-only: :meth:`resolve` blocks inline
and returns the token on success — it does NOT raise
:class:`~parrot.auth.credentials.CredentialRequired` on the happy path.

Resolution steps:

1. Resolve the channel identity to its platform principal, failing closed
   when no binding exists.
2. Read and refresh the principal-keyed O365 grant through
   :meth:`O365OAuthManager.get_valid_token`.
3. On a miss, import one legacy ``o365:*`` grant while the migration window
   remains open.
4. Otherwise run
   ``O365Client.interactive_login(open_browser=False, device_flow_callback=…)``
   inline. The callback surfaces ``verification_uri`` + ``user_code`` via an
   injected ``prompt_callback`` (default: print to stderr). On success, the
   token set is persisted through ``O365OAuthManager.store_device_grant`` and
   ``access_token`` is returned. New O365 grants are never written to
   ``VaultTokenSync``; an optional legacy vault is read/deleted only during
   migration.

## Alias `CredentialResolver`

Re-exported from [`parrot.auth.credentials.CredentialResolver`](API-Reference-parrot.auth.credentials).

## Class `O365DeviceCodeCredentialResolver`

Device-code (headless) credential resolver for O365 (FEAT-266).

Implements the :class:`~parrot.auth.credentials.CredentialResolver`
contract so the broker can gate any tool declaring
``credential_provider="o365"`` with ``auth="device_code"`` through this
flow. CLI-only — see module docstring for the resolution steps.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `o365_client` | `Any` |  | Configured :class:`~parrot.interfaces.o365.O365Client` used for the device-code engine (``interactive_login``). |
| `o365_oauth_manager` | `Any` |  | :class:`~parrot.auth.o365_oauth.O365OAuthManager` that owns principal-keyed O365 grants and refreshes them. |
| `scopes` | `Optional[List[str]]` | `None` | Requested device-code scopes (defaults to ``DEFAULT_O365_SCOPES``, which includes ``offline_access`` so a refresh token is granted). |
| `prompt_callback` | `Optional[Callable[[Dict[str, Any]], None]]` | `None` | Callback invoked with the device-flow payload (``verification_uri``, ``user_code``, ``expires_in``, ``message``). Defaults to :func:`_default_prompt_callback` (prints to stderr). |
| `legacy_vault` | `Any` | `None` | Optional legacy ``VaultTokenSync`` reader used only to migrate and delete old e-mail/OID-keyed ``o365:*`` grants. |

### Method `O365DeviceCodeCredentialResolver.resolve`

Return a valid Entra access token for ``user_id``.

Fails closed before store or device-flow access when the channel
identity cannot be resolved to a platform principal.

`resolve(channel: str, user_id: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  | Surface channel (e.g. ``"cli"``). |
| `user_id` | `str` |  | Canonical per-user identity (email / OID). |

Returns: `Optional[str]` — The Entra access token. Never returns ``None`` on the CLI happy path — the device flow blocks until success or raises.

Raises:

- `ValueError` — ``user_id`` is empty/``None`` (fail closed).
- `PermissionError` — The device-code flow failed or the engine
returned no usable token.

### Method `O365DeviceCodeCredentialResolver.get_auth_url`

Return the Microsoft device-login verification URI.

Used to populate the extended ``NeedsAuth``/``CredentialRequired``
fields on failure/timeout and for the future chat surface.

`get_auth_url(channel: str, user_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  |  |
| `user_id` | `str` |  |  |

Returns: `str`

### Method `O365DeviceCodeCredentialResolver.is_connected`

Return whether the platform principal has a valid shared O365 grant.

`is_connected(channel: str, user_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  |  |
| `user_id` | `str` |  |  |

Returns: `bool`

## Alias `Principal`

Re-exported from [`parrot.auth.principal.Principal`](API-Reference-parrot.auth.principal).

## Attribute `logger`

## Alias `resolve_principal`

Re-exported from [`parrot.auth.principal.resolve_principal`](API-Reference-parrot.auth.principal).
