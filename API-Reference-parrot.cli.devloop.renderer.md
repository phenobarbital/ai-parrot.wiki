# parrot.cli.devloop.renderer

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/cli/devloop/renderer.py)

Run renderer — Rich Live envelope painter for ``parrot devloop``.

Polls ``SessionHost.replay_since(last_seq)`` on a ticker and maps action
types to Rich renderables in a scrolling Live region. Read-only
relationship with the host — never calls ``apply`` or ``resolve_gate``.

## Alias `LiveRegion`

Re-exported from [`parrot.cli.console.LiveRegion`](API-Reference-parrot.cli.console).

## Class `RunView`

Renders a single dev-loop run's action stream in the terminal.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `host` | `Any` |  |  |
| `console` | `Optional[Console]` | `None` |  |
| `run_id` | `str` | `''` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `region` | `LiveRegion` |  |

### Method `RunView.poll_once`

Poll for new envelopes since last seen sequence.

`poll_once() -> List[Any]`

Returns: `List[Any]`

### Method `RunView.pending_gates`

Return currently pending gates from host state.

`pending_gates() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

### Method `RunView.pause`

Pause the live display (for modal prompts) — delegates to ``LiveRegion.pause``.

`pause() -> None`

### Method `RunView.resume`

Resume the live display after a modal prompt — delegates to ``LiveRegion.resume``.

`resume() -> None`

### Method `RunView.stop`

Signal the run_live loop to stop.

`stop() -> None`

### Method `RunView.run_live`

Run the Rich Live display loop, polling for new envelopes.

`run_live(stop_event: Optional[asyncio.Event] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `stop_event` | `Optional[asyncio.Event]` | `None` |  |

## Alias `get_console`

Re-exported from [`parrot.cli.console.get_console`](API-Reference-parrot.cli.console).

## Attribute `logger`
