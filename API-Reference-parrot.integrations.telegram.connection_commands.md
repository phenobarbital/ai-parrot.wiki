# parrot.integrations.telegram.connection_commands

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-integrations/src/parrot/integrations/telegram/connection_commands.py)

Generic Telegram connection commands: /connect, /disconnect, /connections (FEAT-776 M6).

## Attribute `CALLBACK_PREFIX`

## Alias `ConnectOutcome`

Re-exported from [`parrot.integrations.core.auth.connections.ConnectOutcome`](API-Reference-parrot.integrations.core.auth.connections).

## Alias `ConnectionCommandService`

Re-exported from [`parrot.integrations.core.auth.connections.ConnectionCommandService`](API-Reference-parrot.integrations.core.auth.connections).

## Attribute `ContextSource`

## Attribute `ExtraStateFactory`

## Attribute `LOGIN_FIRST`

## Attribute `PRIVATE_ONLY`

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Alias `Principal`

Re-exported from [`parrot.auth.principal.Principal`](API-Reference-parrot.auth.principal).

## Attribute `PrincipalSource`

## Attribute `Update`

## Function `connect_handler`

Handle ``/connect [<provider>]`` with a picker when no provider is supplied.

`connect_handler(message: Message, provider_arg: str, *, commands: ConnectionCommandService, principal_source: PrincipalSource, context_source: ContextSource, extra_state_factory: ExtraStateFactory) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |
| `provider_arg` | `str` |  |  |
| `commands` | `ConnectionCommandService` |  |  |
| `principal_source` | `PrincipalSource` |  |  |
| `context_source` | `ContextSource` |  |  |
| `extra_state_factory` | `ExtraStateFactory` |  |  |

## Function `connections_handler`

Handle ``/connections`` and report each allowed provider's connection status.

`connections_handler(message: Message, *, commands: ConnectionCommandService, principal_source: PrincipalSource, context_source: ContextSource, only: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |
| `commands` | `ConnectionCommandService` |  |  |
| `principal_source` | `PrincipalSource` |  |  |
| `context_source` | `ContextSource` |  |  |
| `only` | `Optional[str]` | `None` |  |

## Function `disconnect_handler`

Handle ``/disconnect <provider>`` and invoke the disconnect callback on success.

`disconnect_handler(message: Message, provider_arg: str, *, commands: ConnectionCommandService, principal_source: PrincipalSource, context_source: ContextSource, on_disconnected: Optional[Callable[[int, str], None]] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |
| `provider_arg` | `str` |  |  |
| `commands` | `ConnectionCommandService` |  |  |
| `principal_source` | `PrincipalSource` |  |  |
| `context_source` | `ContextSource` |  |  |
| `on_disconnected` | `Optional[Callable[[int, str], None]]` | `None` |  |

## Attribute `logger`

## Function `register_connection_commands`

Register connection commands and their provider-picker callback route.

`register_connection_commands(router: Router, *, commands: ConnectionCommandService, principal_source: PrincipalSource, context_source: ContextSource, extra_state_factory: ExtraStateFactory, on_disconnected: Optional[Callable[[int, str], None]] = None) -> List[Tuple[str, str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `router` | `Router` |  |  |
| `commands` | `ConnectionCommandService` |  |  |
| `principal_source` | `PrincipalSource` |  |  |
| `context_source` | `ContextSource` |  |  |
| `extra_state_factory` | `ExtraStateFactory` |  |  |
| `on_disconnected` | `Optional[Callable[[int, str], None]]` | `None` |  |

Returns: `List[Tuple[str, str]]`

## Function `render_connect_outcome`

Return plain text and an optional URL button for a connection outcome.

`render_connect_outcome(outcome: ConnectOutcome) -> Tuple[str, Optional[InlineKeyboardMarkup]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `outcome` | `ConnectOutcome` |  |  |

Returns: `Tuple[str, Optional[InlineKeyboardMarkup]]`
