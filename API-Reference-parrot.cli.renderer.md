# parrot.cli.renderer

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/cli/renderer.py)

Response renderer for AI-Parrot CLI agent REPL.

Renders ``AIMessage`` objects to the terminal using Rich for markdown,
code blocks, tool call panels, usage stats, and streaming live display.

## Alias `AIMessage`

Re-exported from [`parrot.models.responses.AIMessage`](API-Reference-parrot.models.responses).

## Alias `ConversationTurn`

Re-exported from [`parrot.cli.commands.ConversationTurn`](API-Reference-parrot.cli.commands).

## Alias `LiveRegion`

Re-exported from [`parrot.cli.console.LiveRegion`](API-Reference-parrot.cli.console).

## Class `ResponseRenderer`

Renders AIMessage responses to the terminal via Rich.

Supports both batch mode (full response rendered at once) and streaming
mode (incremental Markdown repaints inside a shared ``LiveRegion``).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `console` | `Optional[Console]` | `None` | Rich console; defaults to the process-wide ``get_console()``. |
| `region` | `Optional[LiveRegion]` | `None` | Live region for streaming; created lazily from ``self.console`` when omitted, so a console swapped in after construction (tests) is honoured. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `console` | `Console` | Rich Console instance used for all output. |
| `region` | `LiveRegion` | The streaming region, built on first access from ``self.console``. |

### Method `ResponseRenderer.render`

Render a complete AIMessage to the terminal.

Displays the response output as Markdown, tool calls in panels,
and token usage stats if available.

`render(response: AIMessage) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `AIMessage` |  | The AIMessage to render. |

### Method `ResponseRenderer.render_error`

Render an exception in a styled Rich panel.

`render_error(error: Exception) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `error` | `Exception` |  | The exception to display. |

### Method `ResponseRenderer.render_table`

Render tabular data using Rich Table.

`render_table(headers: List[str], rows: List[List[str]], title: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `headers` | `List[str]` |  | Column header labels. |
| `rows` | `List[List[str]]` |  | List of row data (each row is a list of cell strings). |
| `title` | `Optional[str]` | `None` | Optional table title. |

### Method `ResponseRenderer.render_info`

Render key-value info lines.

`render_info(lines: List[tuple[str, str]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `lines` | `List[tuple[str, str]]` |  | List of (key, value) tuples to display. |

### Method `ResponseRenderer.render_stream_start`

Begin a streaming session: reset the buffer and start the live region.

`render_stream_start() -> None`

### Method `ResponseRenderer.render_stream_chunk`

Append a streamed chunk and repaint the region (throttled by its refresh tick). Never touches stdout.

`render_stream_chunk(text: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The text chunk to append to the output. |

### Method `ResponseRenderer.render_stream_end`

Stop the region, then render tool panels and usage exactly as before.

`render_stream_end(response: Optional[AIMessage] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Optional[AIMessage]` | `None` | The final AIMessage (used for tool calls and usage stats).       May be ``None`` if only streaming text was available. |

### Method `ResponseRenderer.print`

Forward arbitrary print calls to the Rich console.

`print(*args: Any, **kwargs: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` | Positional arguments passed to ``Console.print``. |
| `**kwargs` | `Any` | `{}` | Keyword arguments passed to ``Console.print``. |

### Method `ResponseRenderer.render_usage_unknown`

Render a placeholder for unknown usage; never shown as zero (AC8).

`render_usage_unknown() -> None`

### Method `ResponseRenderer.render_tool_started`

Print one dim status line when a tool starts running.

`render_tool_started(event: ToolStarted) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `ToolStarted` |  | The ``ToolStarted`` event. |

### Method `ResponseRenderer.render_turn_event`

Dispatch a ``TurnEvent`` to the inline rendering primitives.

`render_turn_event(event: TurnEvent) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `TurnEvent` |  | The turn-lifecycle event to render. |

### Method `ResponseRenderer.render_history`

Render a resumed transcript: header, then each turn as ``you> …`` plus its response.

`render_history(turns: List[ConversationTurn], *, session_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turns` | `List[ConversationTurn]` |  | Prior conversation turns to render, in order. |
| `session_id` | `str` |  | The session id the transcript belongs to. |

## Alias `TextDelta`

Re-exported from [`parrot.cli.events.TextDelta`](API-Reference-parrot.cli.events).

## Alias `ToolFailed`

Re-exported from [`parrot.cli.events.ToolFailed`](API-Reference-parrot.cli.events).

## Alias `ToolFinished`

Re-exported from [`parrot.cli.events.ToolFinished`](API-Reference-parrot.cli.events).

## Alias `ToolStarted`

Re-exported from [`parrot.cli.events.ToolStarted`](API-Reference-parrot.cli.events).

## Alias `TurnCancelled`

Re-exported from [`parrot.cli.events.TurnCancelled`](API-Reference-parrot.cli.events).

## Alias `TurnCompleted`

Re-exported from [`parrot.cli.events.TurnCompleted`](API-Reference-parrot.cli.events).

## Alias `TurnEvent`

Re-exported from [`parrot.cli.events.TurnEvent`](API-Reference-parrot.cli.events).

## Alias `TurnFailed`

Re-exported from [`parrot.cli.events.TurnFailed`](API-Reference-parrot.cli.events).

## Alias `get_console`

Re-exported from [`parrot.cli.console.get_console`](API-Reference-parrot.cli.console).
