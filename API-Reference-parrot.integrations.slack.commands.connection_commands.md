# parrot.integrations.slack.commands.connection_commands

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-integrations/src/parrot/integrations/slack/commands/connection_commands.py)

Provider-generic Slack connection commands (FEAT-777 M2).

## Class `AppLinkIssuer`

Resolve ``app["channel_link_issuer"]`` lazily at command time.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Mapping[str, Any]` |  |  |

### Method `AppLinkIssuer.issue`

Issue a link through the startup-configured channel-link issuer.

`issue(channel: str, channel_user_id: str, extra: Optional[Dict[str, str]] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  |  |
| `channel_user_id` | `str` |  |  |
| `extra` | `Optional[Dict[str, str]]` | `None` |  |

Returns: `str`

## Alias `IntegrationsService`

Re-exported from [`parrot.auth.oauth2.service.IntegrationsService`](API-Reference-parrot.auth.oauth2.service).

## Alias `OAuth2ProviderRegistry`

Re-exported from [`parrot.auth.oauth2.registry.OAuth2ProviderRegistry`](API-Reference-parrot.auth.oauth2.registry).

## Alias `Principal`

Re-exported from [`parrot.auth.principal.Principal`](API-Reference-parrot.auth.principal).

## Alias `SlackCommandRouter`

Re-exported from [`parrot.integrations.slack.commands.SlackCommandRouter`](API-Reference-parrot.integrations.slack.commands).

## Function `connect_handler`

Start a provider connection for the linked Slack principal.

`connect_handler(payload: Dict[str, Any], provider_id: str, service_factory: Callable[[], 'IntegrationsService']) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `Dict[str, Any]` |  |  |
| `provider_id` | `str` |  |  |
| `service_factory` | `Callable[[], 'IntegrationsService']` |  |  |

Returns: `Dict[str, Any]`

## Function `connections_handler`

List visible provider connections for the linked Slack principal.

`connections_handler(payload: Dict[str, Any], service_factory: Callable[[], 'IntegrationsService']) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `Dict[str, Any]` |  |  |
| `service_factory` | `Callable[[], 'IntegrationsService']` |  |  |

Returns: `Dict[str, Any]`

## Function `disconnect_handler`

Disconnect a provider for the linked Slack principal.

`disconnect_handler(payload: Dict[str, Any], provider_id: str, service_factory: Callable[[], 'IntegrationsService']) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `Dict[str, Any]` |  |  |
| `provider_id` | `str` |  |  |
| `service_factory` | `Callable[[], 'IntegrationsService']` |  |  |

Returns: `Dict[str, Any]`

## Attribute `logger`

## Function `login_handler`

Issue a one-time link for associating the Slack account with the web account.

`login_handler(payload: Dict[str, Any], link_issuer: Any) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `Dict[str, Any]` |  |  |
| `link_issuer` | `Any` |  |  |

Returns: `Dict[str, Any]`

## Function `register_connection_commands`

Register generic Slack connection commands and Jira aliases on ``router``.

`register_connection_commands(router: 'SlackCommandRouter', *, link_issuer: Any, service_factory: Callable[[], 'IntegrationsService']) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `router` | `'SlackCommandRouter'` |  |  |
| `link_issuer` | `Any` |  |  |
| `service_factory` | `Callable[[], 'IntegrationsService']` |  |  |

## Alias `resolve_principal`

Re-exported from [`parrot.auth.principal.resolve_principal`](API-Reference-parrot.auth.principal).

## Function `status_handler`

Report a provider connection status for the linked Slack principal.

`status_handler(payload: Dict[str, Any], provider_id: str, service_factory: Callable[[], 'IntegrationsService']) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `Dict[str, Any]` |  |  |
| `provider_id` | `str` |  |  |
| `service_factory` | `Callable[[], 'IntegrationsService']` |  |  |

Returns: `Dict[str, Any]`
