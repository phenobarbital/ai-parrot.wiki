# parrot.auth.oauth2.workiq_provider

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/auth/oauth2/workiq_provider.py)

Work IQ OAuth2 provider with Entra On-Behalf-Of (OBO) token exchange.

OQ#5 resolved (2026-06-27 — FEAT-263 / TASK-1649):
Work IQ (``github.com/microsoft/work-iq``) is an **MCP server** that supports
delegated Entra OBO authentication.  App-only access is NOT supported.

Required permission: ``WorkIQAgent.Ask`` (delegated, requires admin consent).
OAuth scope: ``api://workiq.svc.cloud.microsoft/WorkIQAgent.Ask``.

Work IQ applies M365 permissions, sensitivity labels, and compliance policies
automatically — no additional filtering is required on the adapter side.

OBO flow:
1. User signs in via the o365 / Entra 3LO flow (covered by the existing
   ``O365OAuth2Provider``).  The Entra access token is stored in the shared,
   principal-keyed O365 record.
2. :class:`WorkIQOBOCredentialResolver` calls
   ``O365Client.acquire_token_on_behalf_of(user_assertion, scopes)`` to
   exchange the Entra token for a Work IQ OBO token.
3. The OBO token is cached in vault as ``workiq:access_token`` and returned
   to the A2A bridge for use with the Work IQ MCP server.

One Entra sign-in covers both o365 and work-iq.

Registration::

    from parrot.auth.oauth2.workiq_provider import WorkIQOAuth2Provider
    from parrot.auth.oauth2.registry import register_oauth2_provider
    from parrot.interfaces.o365 import O365Client

    o365 = O365Client(credentials={...})
    provider = WorkIQOAuth2Provider(
        o365_interface=o365,
        o365_oauth_manager=o365_manager,
        vault_token_sync=vault,
    )
    register_oauth2_provider(provider)
    a2a_server.wire_workiq_resolver(provider.credential_resolver())

## Alias `CredentialResolver`

Re-exported from [`parrot.auth.credentials.CredentialResolver`](API-Reference-parrot.auth.credentials).

## Alias `O365Client`

Re-exported from [`parrot.interfaces.o365.O365Client`](API-Reference-parrot.interfaces.o365).

## Alias `OAuth2Provider`

Re-exported from [`parrot.auth.oauth2.registry.OAuth2Provider`](API-Reference-parrot.auth.oauth2.registry).

## Attribute `WORKIQ_PROVIDER_ID`

Type: `str`

## Attribute `WORKIQ_SCOPE`

Type: `str`

## Class `WorkIQOAuth2Provider`

OAuth2 provider for Work IQ (Microsoft) — Entra delegated OBO flow.

Work IQ is an MCP-based Microsoft enterprise assistant that applies M365
permissions, sensitivity labels, and compliance policies automatically.
Access requires admin consent for
``api://workiq.svc.cloud.microsoft/WorkIQAgent.Ask``.

This provider is a thin wrapper that:
- Carries Work IQ provider metadata (``provider_id``, ``display_name``,
  ``default_scopes``) for the :class:`~parrot.auth.oauth2.registry.OAuth2ProviderRegistry`.
- Holds a pre-built :class:`WorkIQOBOCredentialResolver` returned by
  :meth:`credential_resolver`.

Registration::

    register_oauth2_provider(WorkIQOAuth2Provider(...))
    a2a_server.wire_workiq_resolver(provider.credential_resolver())

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `o365_interface` | `'O365Client'` |  | Configured :class:`~parrot.interfaces.o365.O365Client` for OBO token exchange. |
| `o365_oauth_manager` | `Any` |  | Application-level O365 OAuth manager (used for :meth:`get_auth_url` → Entra sign-in URL). |
| `vault_token_sync` | `Any` |  | Configured :class:`~parrot.services.vault_token_sync.VaultTokenSync` for per-user token persistence. |
| `workiq_scope` | `str` | `WORKIQ_SCOPE` | OBO scope override (default: ``api://workiq.svc.cloud.microsoft/WorkIQAgent.Ask``). |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `provider_id` | `str` | Always ``"workiq"``. |
| `display_name` | `str` | ``"Work IQ"``. |
| `icon` | `str` | Material Design Icon key ``"mdi:microsoft"``. |
| `default_scopes` | `List[str]` | Work IQ delegated OBO scope list. |
| `pbac_action_namespace` | `str` | ``"integration"``. |
| `manager` | `Any` | Return the underlying O365 OAuth manager. |

### Method `WorkIQOAuth2Provider.credential_resolver`

Return the pre-built :class:`WorkIQOBOCredentialResolver`.

Use this to wire the Work IQ resolver into the A2A bridge::

    a2a_server.wire_workiq_resolver(provider.credential_resolver())

`credential_resolver() -> WorkIQOBOCredentialResolver`

Returns: `WorkIQOBOCredentialResolver` — The configured :class:`WorkIQOBOCredentialResolver` instance.

### Method `WorkIQOAuth2Provider.toolkit_factory`

Not implemented — Work IQ is MCP-based, no native toolkit.

`toolkit_factory(credential_resolver: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credential_resolver` | `Any` |  |  |

Returns: `Any`

Raises:

- `NotImplementedError` — Always. Use the MCP transport layer instead.

## Class `WorkIQOBOCredentialResolver`

Credential resolver that exchanges an Entra assertion for a Work IQ OBO token.

Implements the :class:`~parrot.auth.credentials.CredentialResolver` contract
so the A2A bridge (FEAT-263 / TASK-1644) can gate any tool declaring
``credential_provider = "workiq"`` through this OBO flow.

Resolution steps:

1. Check vault for a cached ``workiq:access_token`` for *user_id*.
2. If absent, resolve the principal and read the shared O365 token record.
3. If the Entra token exists, call
   :meth:`O365Client.acquire_token_on_behalf_of` with the Work IQ scope,
   cache the result as ``workiq:access_token``, and return the token.
4. If neither is available, return ``None`` — the bridge will surface the
   Entra sign-in link from :meth:`get_auth_url`.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `o365_interface` | `'O365Client'` |  | A configured :class:`~parrot.interfaces.o365.O365Client` instance used for the OBO token exchange. |
| `o365_oauth_manager` | `Any` |  | The application-level O365 OAuth manager (must expose ``create_authorization_url(channel, user_id)``). |
| `vault_token_sync` | `Any` |  | A configured :class:`~parrot.services.vault_token_sync.VaultTokenSync` instance used for reading and writing per-user tokens. |
| `workiq_scope` | `str` | `WORKIQ_SCOPE` | The delegated OBO scope (default: ``api://workiq.svc.cloud.microsoft/WorkIQAgent.Ask``). |

### Method `WorkIQOBOCredentialResolver.resolve`

Return the per-user Work IQ OBO access token, or ``None``.

On the first call (no cached token) the method attempts an automatic
OBO exchange using the user's stored Entra token.  The result is
cached in vault so subsequent calls avoid round-trips.

Returns ``None`` when:
- No cached Work IQ token and no Entra token are in vault (user must
  complete the Entra sign-in surfaced via :meth:`get_auth_url`).
- The OBO exchange fails (logs an exception; returns ``None`` so the
  bridge suspends the task and surfaces a retry link).

`resolve(channel: str, user_id: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  | A2A channel string (e.g. ``"a2a:copilot"``). |
| `user_id` | `str` |  | Canonical per-user identity (email / OID). |

Returns: `Optional[str]` — The Work IQ OBO access token as a plain string, or ``None``.

### Method `WorkIQOBOCredentialResolver.get_auth_url`

Return the Entra sign-in URL for the O365 delegated flow.

Work IQ shares the Entra identity with o365: one sign-in covers both.
After the user completes the Entra sign-in, the Entra access token is
stored in vault and the next :meth:`resolve` call performs the OBO
exchange automatically.

`get_auth_url(channel: str, user_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  | A2A channel string. |
| `user_id` | `str` |  | Canonical per-user identity. |

Returns: `str` — The Entra / Azure AD authorization URL.

Raises:

- `RuntimeError` — If no ``o365_oauth_manager`` was provided at
construction time — the resolver cannot build a sign-in URL.

## Attribute `logger`

## Alias `resolve_principal`

Re-exported from [`parrot.auth.principal.resolve_principal`](API-Reference-parrot.auth.principal).
