# parrot.cli.tui.widgets

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/cli/tui/widgets.py)

Widgets for the ``parrot agent`` Textual workspace (spec §3 Module 11).

## Class `Composer`

Multiline composer: Enter sends, ctrl+j / shift+enter newline, Up/Down history, Tab completion.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `history` | `History` |  |  |
| `completions` | `Callable[[], List[str]]` |  |  |
| `**kwargs` | `Any` | `{}` |  |

### Class `Composer.Submitted`

Posted when the user submits text.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

## Class `LogDrawer`

Hidden-by-default drawer receiving log records routed by ``DrawerLogHandler`` (TASK-3411).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` |  |

## Attribute `MAX_PANELS`

## Attribute `MAX_TURN_TEXT`

## Class `StatusBar`

One-line state: idle · waiting · streaming · running tool <name> · cancelling · tokens or n/a.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` |  |

### Method `StatusBar.apply`

Map an event to the state text (waiting until the first delta — spec: distinguish waiting from streaming).

`apply(event: TurnEvent) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `TurnEvent` |  |  |

### Method `StatusBar.set_cancelling`

`set_cancelling() -> None`

## Attribute `TRUNCATION_MARKER`

## Alias `TextDelta`

Re-exported from [`parrot.cli.events.TextDelta`](API-Reference-parrot.cli.events).

## Class `ToolActivity`

Collapsible list of tool rows keyed by ``call_id`` (⏵ running · ✓ done (ms) · ✗ failed).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` |  |

### Method `ToolActivity.start`

`start(ev: ToolStarted) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ev` | `ToolStarted` |  |  |

### Method `ToolActivity.finish`

Update the row for ``ev.call_id`` to a "done" state, creating it if the start event was missed.

`finish(ev: ToolFinished) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ev` | `ToolFinished` |  |  |

### Method `ToolActivity.fail`

Update the row for ``ev.call_id`` to a "failed" state, creating it if the start event was missed.

`fail(ev: ToolFailed) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ev` | `ToolFailed` |  |  |

### Method `ToolActivity.finalize`

Enrich existing rows with the final result/error from ``TurnCompleted.message.tool_calls``.

Only updates rows that already exist (matched by ``call_id == ToolCall.id``, spec §2 Data
Models); never creates a row from this data (AC8: tool rows come only from ``ToolStarted``).

`finalize(tool_calls: List[Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_calls` | `List[Any]` |  |  |

## Alias `ToolFailed`

Re-exported from [`parrot.cli.events.ToolFailed`](API-Reference-parrot.cli.events).

## Alias `ToolFinished`

Re-exported from [`parrot.cli.events.ToolFinished`](API-Reference-parrot.cli.events).

## Alias `ToolStarted`

Re-exported from [`parrot.cli.events.ToolStarted`](API-Reference-parrot.cli.events).

## Class `TranscriptView`

Scrolling list of :class:`TurnPanel`; auto-follows the tail while ``following``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `following` | `reactive[bool]` |  |

### Method `TranscriptView.begin_turn`

Mount a new panel for ``event`` and enforce the 200-panel cap.

`begin_turn(event: TurnStarted) -> 'TurnPanel'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `TurnStarted` |  |  |

Returns: `'TurnPanel'`

### Method `TranscriptView.apply`

Route ``event`` to the current panel; re-anchor when following.

`apply(event: TurnEvent) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `TurnEvent` |  |  |

### Method `TranscriptView.append_renderable`

Mount command output / notices between turns as a Static.

`append_renderable(renderable: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `renderable` | `Any` |  |  |

### Method `TranscriptView.resume_follow`

Re-enable auto-follow and jump to the end (``end`` key / new submission).

`resume_follow() -> None`

### Method `TranscriptView.action_scroll_up`

Keyboard scroll-up (Up arrow) also disengages auto-follow (AC3).

`action_scroll_up() -> None`

### Method `TranscriptView.action_page_up`

Keyboard page-up also disengages auto-follow (AC3).

`action_page_up() -> None`

## Alias `TurnCancelled`

Re-exported from [`parrot.cli.events.TurnCancelled`](API-Reference-parrot.cli.events).

## Alias `TurnCompleted`

Re-exported from [`parrot.cli.events.TurnCompleted`](API-Reference-parrot.cli.events).

## Alias `TurnEvent`

Re-exported from [`parrot.cli.events.TurnEvent`](API-Reference-parrot.cli.events).

## Alias `TurnFailed`

Re-exported from [`parrot.cli.events.TurnFailed`](API-Reference-parrot.cli.events).

## Class `TurnPanel`

One conversation turn: user text, streamed assistant Markdown, tool rows, footer line.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `started` | `TurnStarted` |  |  |
| `**kwargs` | `Any` | `{}` |  |

### Method `TurnPanel.compose`

`compose()`

### Method `TurnPanel.apply`

Apply one event; each branch is idempotent for repeated terminal events.

`apply(event: TurnEvent) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `TurnEvent` |  |  |

## Alias `TurnStarted`

Re-exported from [`parrot.cli.events.TurnStarted`](API-Reference-parrot.cli.events).

## Attribute `logger`
