# parrot.autonomous.transport.filesystem.cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-server/src/parrot/autonomous/transport/filesystem/cli.py)

CLI overlay for FilesystemTransport — human-in-the-loop observation and messaging.

## Alias `ActivityFeed`

Re-exported from [`parrot.autonomous.transport.filesystem.feed.ActivityFeed`](API-Reference-parrot.autonomous.transport.filesystem.feed).

## Alias `AgentRegistry`

Re-exported from [`parrot.autonomous.transport.filesystem.registry.AgentRegistry`](API-Reference-parrot.autonomous.transport.filesystem.registry).

## Class `CrewCLI`

Read-only CLI view into the FilesystemTransport state.

Reads directly from the filesystem — no running transport process
is required.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root_dir` | `Path` |  | Root directory of the FilesystemTransport data. |

### Method `CrewCLI.get_state`

Read current system state from the filesystem.

`get_state() -> Dict[str, Any]`

Returns: `Dict[str, Any]` — Dict with ``agents`` (list of agent dicts) and ``feed`` (list of recent event dicts).

### Method `CrewCLI.render_text`

Render state as plain text.

`render_text(state: Dict[str, Any]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `Dict[str, Any]` |  | State dict from ``get_state()``. |

Returns: `str` — Human-readable text representation.

### Method `CrewCLI.render_rich`

Render state using ``rich`` for formatted terminal output.

`render_rich(state: Dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `Dict[str, Any]` |  | State dict from ``get_state()``. |

## Alias `FilesystemTransportConfig`

Re-exported from [`parrot.autonomous.transport.filesystem.config.FilesystemTransportConfig`](API-Reference-parrot.autonomous.transport.filesystem.config).

## Attribute `logger`

## Function `main`

CLI requires click. Install with: uv pip install click

`main() -> None`
