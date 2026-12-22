# parrot.integrations.core.auth.oauth2_providers

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-integrations/src/parrot/integrations/core/auth/oauth2_providers.py)

OAuth2 provider registry for integration authentication flows.

Defines provider configurations (authorization URLs, token endpoints, etc.)
for OAuth2-based login flows. Adding a new provider requires only a new
entry in the OAUTH2_PROVIDERS dict.

This module was lifted from ``parrot.integrations.telegram.oauth2_providers``
to ``parrot.integrations.core.auth.oauth2_providers`` so that all integrations
(Telegram, Slack, MS Teams) can share the same provider catalog.

## Attribute `OAUTH2_PROVIDERS`

Type: `Dict[str, OAuth2ProviderConfig]`

## Class `OAuth2ProviderConfig`

Configuration for a specific OAuth2 identity provider.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `authorization_url` | `str` |  |  |
| `token_url` | `str` |  |  |
| `userinfo_url` | `str` |  |  |
| `default_scopes` | `list[str]` | `list()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Provider identifier (e.g. "google", "github"). |
| `authorization_url` | `str` |  | URL to redirect the user for authentication. |
| `token_url` | `str` |  | URL to exchange an authorization code for tokens. |
| `userinfo_url` | `str` |  | URL to fetch the authenticated user's profile. |
| `default_scopes` | `list[str]` | `field(default_factory=list)` | Default OAuth2 scopes requested if none are specified in the bot configuration. |

## Function `get_provider`

Look up an OAuth2 provider by name.

`get_provider(name: str) -> OAuth2ProviderConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Provider identifier (case-insensitive). |

Returns: `OAuth2ProviderConfig` — The matching OAuth2ProviderConfig.

Raises:

- `ValueError` — If the provider name is not registered.
