# parrot.auth.oauth2.o365_provider

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/auth/oauth2/o365_provider.py)

Office365 OAuth2 provider for the AI-Parrot integrations registry.

Wraps :class:`parrot.auth.o365_oauth.O365OAuthManager` and the
:class:`parrot_tools.o365.oauth_toolkit.Office365Toolkit` factory. Register
once at application startup, after the manager is constructed::

    from parrot.auth.o365_oauth import O365OAuthManager
    from parrot.auth.oauth2.registry import register_oauth2_provider
    from parrot.auth.oauth2.o365_provider import O365OAuth2Provider

    manager = O365OAuthManager(client_id=..., client_secret=..., redirect_uri=...,
                               tenant_id=..., app=app)
    manager.setup()
    register_oauth2_provider(O365OAuth2Provider(manager=manager))

## Alias `CredentialResolver`

Re-exported from [`parrot.auth.credentials.CredentialResolver`](API-Reference-parrot.auth.credentials).

## Class `O365OAuth2Provider`

OAuth2 provider for Microsoft Office 365 (delegated / 3LO).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager` | `'O365OAuthManager'` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `provider_id` | `str` | Always ``"o365"``. |
| `display_name` | `str` | ``"Office 365"``. |
| `icon` | `str` | Material Design Icon key ``"mdi:microsoft-office"``. |
| `default_scopes` | `List[str]` | Microsoft Graph delegated scopes — mirror :data:`parrot.auth.o365_oauth.DEFAULT_O365_SCOPES`. |
| `pbac_action_namespace` | `str` |  |
| `manager` | `'O365OAuthManager'` |  |

### Method `O365OAuth2Provider.toolkit_factory`

`toolkit_factory(credential_resolver: 'CredentialResolver') -> 'Office365Toolkit'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credential_resolver` | `'CredentialResolver'` |  |  |

Returns: `'Office365Toolkit'`

## Alias `O365OAuthManager`

Re-exported from [`parrot.auth.o365_oauth.O365OAuthManager`](API-Reference-parrot.auth.o365_oauth).

## Alias `OAuth2Provider`

Re-exported from [`parrot.auth.oauth2.registry.OAuth2Provider`](API-Reference-parrot.auth.oauth2.registry).

## Attribute `logger`
