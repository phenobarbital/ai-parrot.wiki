# parrot.auth.jira_oauth

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/auth/jira_oauth.py)

Jira OAuth 2.0 provider backed by the standard OAuth engine.

## Attribute `ACCESSIBLE_RESOURCES_URL`

## Attribute `AUTHORIZATION_URL`

## Alias `AbstractOAuth2TokenSet`

Re-exported from [`parrot.auth.oauth2_base.AbstractOAuth2TokenSet`](API-Reference-parrot.auth.oauth2_base).

## Alias `CredentialStore`

Re-exported from [`parrot.auth.oauth2_base.CredentialStore`](API-Reference-parrot.auth.oauth2_base).

## Attribute `DEFAULT_SCOPES`

Type: `List[str]`

## Attribute `JIRA_DESCRIPTOR`

## Class `JiraOAuthManager`

Atlassian 3LO manager on the generic OAuth engine.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client_id` | `str` |  |  |
| `client_secret` | `str` |  |  |
| `redirect_uri` | `str` |  |  |
| `app` | `Any` | `None` |  |
| `redis_url` | `Optional[str]` | `None` |  |
| `redis_client` | `Any` | `None` |  |
| `scopes` | `Optional[List[str]]` | `None` |  |
| `http_session` | `Optional[aiohttp.ClientSession]` | `None` |  |
| `credential_store` | `Optional[CredentialStore]` | `None` |  |
| `event_publisher` | `Any` | `None` |  |
| `callback_path` | `str` | `'/api/auth/jira/callback'` |  |

### Method `JiraOAuthManager.setup`

Mount the Jira compatibility callback route once.

`setup() -> None`

### Method `JiraOAuthManager.validate_token`

Return a live Jira token, removing it when Atlassian rejects it.

`validate_token(channel: str, user_id: str) -> Optional[JiraTokenSet]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  |  |
| `user_id` | `str` |  |  |

Returns: `Optional[JiraTokenSet]`

## Class `JiraTokenSet`

OAuth token set enriched with the selected Atlassian cloud site.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `cloud_id` | `str` |  |
| `site_url` | `str` |  |
| `available_sites` | `List[Dict[str, Any]]` |  |
| `api_base_url` | `str` | Return the Atlassian REST API base URL for this cloud. |

## Alias `OAuth2ProviderDescriptor`

Re-exported from [`parrot.auth.oauth2.descriptor.OAuth2ProviderDescriptor`](API-Reference-parrot.auth.oauth2.descriptor).

## Alias `Principal`

Re-exported from [`parrot.auth.principal.Principal`](API-Reference-parrot.auth.principal).

## Alias `RefreshPolicy`

Re-exported from [`parrot.auth.oauth2.descriptor.RefreshPolicy`](API-Reference-parrot.auth.oauth2.descriptor).

## Alias `StandardOAuth2Manager`

Re-exported from [`parrot.auth.oauth2.descriptor.StandardOAuth2Manager`](API-Reference-parrot.auth.oauth2.descriptor).

## Attribute `TOKEN_URL`

## Function `build_authorization_url`

Build the Atlassian 3LO authorization URL.

`build_authorization_url(client_id: str, redirect_uri: str, state: str, scopes: Sequence[str] = DEFAULT_SCOPES, authorization_url: str = AUTHORIZATION_URL) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client_id` | `str` |  | OAuth app client id. |
| `redirect_uri` | `str` |  | Registered callback URL. |
| `state` | `str` |  | CSRF state nonce. |
| `scopes` | `Sequence[str]` | `DEFAULT_SCOPES` | Scopes to request. |
| `authorization_url` | `str` | `AUTHORIZATION_URL` | Authorization endpoint override. |

Returns: `str` — The full authorization URL with query string.

## Function `exchange_code`

Exchange an authorization code for tokens.

`exchange_code(session: aiohttp.ClientSession, *, client_id: str, client_secret: str, code: str, redirect_uri: str, token_url: str = TOKEN_URL) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `aiohttp.ClientSession` |  |  |
| `client_id` | `str` |  |  |
| `client_secret` | `str` |  |  |
| `code` | `str` |  |  |
| `redirect_uri` | `str` |  |  |
| `token_url` | `str` | `TOKEN_URL` |  |

Returns: `Dict[str, Any]`

Raises:

- `ValueError` — If the token endpoint answers with a non-200 status.

## Function `fetch_accessible_resources`

Fetch the Atlassian sites available to an access token.

`fetch_accessible_resources(session: aiohttp.ClientSession, access_token: str, url: str = ACCESSIBLE_RESOURCES_URL) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `aiohttp.ClientSession` |  |  |
| `access_token` | `str` |  |  |
| `url` | `str` | `ACCESSIBLE_RESOURCES_URL` |  |

Returns: `List[Dict[str, Any]]`

## Function `fetch_myself`

Fetch the authenticated user's profile from an Atlassian cloud.

`fetch_myself(session: aiohttp.ClientSession, access_token: str, cloud_id: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `aiohttp.ClientSession` |  |  |
| `access_token` | `str` |  |  |
| `cloud_id` | `str` |  |  |

Returns: `Dict[str, Any]`

## Alias `post_exchange_hooks`

Re-exported from [`parrot.auth.oauth2.descriptor.post_exchange_hooks`](API-Reference-parrot.auth.oauth2.descriptor).

## Function `refresh_access_token`

Refresh an access token using the rotating refresh token.

`refresh_access_token(session: aiohttp.ClientSession, *, client_id: str, client_secret: str, refresh_token: str, token_url: str = TOKEN_URL) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `aiohttp.ClientSession` |  |  |
| `client_id` | `str` |  |  |
| `client_secret` | `str` |  |  |
| `refresh_token` | `str` |  |  |
| `token_url` | `str` | `TOKEN_URL` |  |

Returns: `Dict[str, Any]`

Raises:

- `ValueError` — If the token endpoint answers with a non-200 status.

## Alias `resolve_principal`

Re-exported from [`parrot.auth.principal.resolve_principal`](API-Reference-parrot.auth.principal).
