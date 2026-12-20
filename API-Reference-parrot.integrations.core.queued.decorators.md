# parrot.integrations.core.queued.decorators

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-integrations/src/parrot/integrations/core/queued/decorators.py)

Declare and discover platform-neutral queued commands.

## Attribute `COMMAND_PATTERN`

## Attribute `LOGGER`

## Alias `ParseMode`

Re-exported from [`parrot.integrations.core.queued.models.ParseMode`](API-Reference-parrot.integrations.core.queued.models).

## Alias `QueuedCommand`

Re-exported from [`parrot.integrations.core.queued.models.QueuedCommand`](API-Reference-parrot.integrations.core.queued.models).

## Alias `QueuedCommandSpec`

Re-exported from [`parrot.integrations.core.queued.models.QueuedCommandSpec`](API-Reference-parrot.integrations.core.queued.models).

## Function `discover_queued_commands`

Discover public bound methods and skip commands with invalid hooks.

`discover_queued_commands(agent: Any) -> List[QueuedCommand]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `Any` |  |  |

Returns: `List[QueuedCommand]`

## Function `queued_command`

Attach validated queued-command metadata and return the original function.

`queued_command(command: str, description: str = '', parse_mode: ParseMode = 'raw', *, aliases: Sequence[str] = (), prepare: Optional[str] = None, max_runtime: float = 1800.0, max_queue_wait: float = 1800.0, max_concurrent: int = 2, concurrency_group: Optional[str] = None) -> Callable`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `str` |  | Canonical routing name. |
| `description` | `str` | `''` | User-facing command description. |
| `parse_mode` | `ParseMode` | `'raw'` | Argument parsing strategy. |
| `aliases` | `Sequence[str]` | `()` | Additional routing names, which may contain hyphens. |
| `prepare` | `Optional[str]` | `None` | Optional preparation-hook method name. |
| `max_runtime` | `float` | `1800.0` | Maximum execution time in seconds. |
| `max_queue_wait` | `float` | `1800.0` | Maximum queue wait in seconds. |
| `max_concurrent` | `int` | `2` | Maximum concurrent executions for the command or group. |
| `concurrency_group` | `Optional[str]` | `None` | Optional shared concurrency group. |

Returns: `Callable` — A decorator that returns its input function unchanged.

Raises:

- `ValueError` — If the canonical name or execution limits are invalid.

## Function `queued_spec_of`

Read queued-command metadata from bound or plain methods.

`queued_spec_of(method: Any) -> Optional[QueuedCommandSpec]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `method` | `Any` |  |  |

Returns: `Optional[QueuedCommandSpec]`
