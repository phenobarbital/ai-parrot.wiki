# parrot.cli.tui.app

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/cli/tui/app.py)

Full-screen Textual workspace for ``parrot agent`` (spec §3 Module 11).

## Class `AgentWorkspaceApp`

Full-screen agent workspace. The return value is the process exit code.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot` | `Any` |  | The bot-like backend, threaded through only to build the ``TUICommandContext`` (spec: the app itself never calls it, AC5). |
| `config` | `REPLConfig` |  | The session's ``REPLConfig``. |
| `runner` | `TurnRunner` |  | The ``TurnRunner`` driving turn execution (spec §3 M5). |
| `dispatcher` | `SlashCommandDispatcher` |  | The shared ``SlashCommandDispatcher``. |
| `history` | `History` |  | ``prompt_toolkit`` history backing the composer. |
| `resume_turns` | `Optional[List[ConversationTurn]]` | `None` | Optional resumed turns rendered on mount. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `command_context` | `Optional[TUICommandContext]` |  |

### Method `AgentWorkspaceApp.compose`

Build the fixed widget tree whose ids ``app.tcss`` (TASK-3410) targets.

`compose() -> ComposeResult`

Returns: `ComposeResult`

### Method `AgentWorkspaceApp.on_mount`

Render any resumed turns, install the drawer log handler, and focus the composer.

`on_mount() -> None`

### Method `AgentWorkspaceApp.on_unmount`

Remove the drawer log handler so it never outlives this screen.

`on_unmount() -> None`

### Method `AgentWorkspaceApp.on_composer_submitted`

Forward a composer submission to :meth:`submit`.

`on_composer_submitted(message: Composer.Submitted) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Composer.Submitted` |  |  |

### Method `AgentWorkspaceApp.submit`

Slash command → dispatcher; otherwise start the turn worker (one at a time, AC4).

`submit(text: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

### Method `AgentWorkspaceApp.action_cancel_turn`

Ctrl+C: cancel an active turn via the runner; idle double-press within 2s quits (AC18).

`action_cancel_turn() -> None`

### Method `AgentWorkspaceApp.action_quit_app`

Ctrl+D: quit unconditionally.

`action_quit_app() -> None`

### Method `AgentWorkspaceApp.action_toggle_tools`

F2: flip ``collapsed`` on every ``ToolActivity`` panel in the transcript.

`action_toggle_tools() -> None`

### Method `AgentWorkspaceApp.action_toggle_logs`

F3: show/hide the log drawer.

`action_toggle_logs() -> None`

### Method `AgentWorkspaceApp.action_resume_follow`

End: re-enable auto-follow on the transcript.

`action_resume_follow() -> None`

### Method `AgentWorkspaceApp.action_scroll_transcript`

PageUp/PageDown: page the transcript; paging up also disengages auto-follow (AC3).

`action_scroll_transcript(direction: int) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `direction` | `int` |  |  |

### Method `AgentWorkspaceApp.action_clear_session`

Ctrl+L: alias for ``/clear`` so both paths go through the shared handler (AC20).

`action_clear_session() -> None`

### Method `AgentWorkspaceApp.on_resize`

Narrow terminals (< 60 cols): collapse tool panels and mark the status bar compact.

`on_resize(event: events.Resize) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `events.Resize` |  |  |

## Alias `Composer`

Re-exported from [`parrot.cli.tui.widgets.Composer`](API-Reference-parrot.cli.tui.widgets).

## Alias `ConversationTurn`

Re-exported from [`parrot.cli.commands.ConversationTurn`](API-Reference-parrot.cli.commands).

## Alias `DrawerLogHandler`

Re-exported from [`parrot.cli.tui.adapter.DrawerLogHandler`](API-Reference-parrot.cli.tui.adapter).

## Alias `LogDrawer`

Re-exported from [`parrot.cli.tui.widgets.LogDrawer`](API-Reference-parrot.cli.tui.widgets).

## Attribute `NARROW_WIDTH`

## Attribute `QUIT_DOUBLE_PRESS_S`

## Alias `REPLConfig`

Re-exported from [`parrot.cli.repl.REPLConfig`](API-Reference-parrot.cli.repl).

## Alias `SlashCommandDispatcher`

Re-exported from [`parrot.cli.commands.SlashCommandDispatcher`](API-Reference-parrot.cli.commands).

## Alias `StatusBar`

Re-exported from [`parrot.cli.tui.widgets.StatusBar`](API-Reference-parrot.cli.tui.widgets).

## Alias `TUICommandContext`

Re-exported from [`parrot.cli.tui.adapter.TUICommandContext`](API-Reference-parrot.cli.tui.adapter).

## Alias `TUIRenderer`

Re-exported from [`parrot.cli.tui.adapter.TUIRenderer`](API-Reference-parrot.cli.tui.adapter).

## Alias `ToolActivity`

Re-exported from [`parrot.cli.tui.widgets.ToolActivity`](API-Reference-parrot.cli.tui.widgets).

## Alias `TranscriptView`

Re-exported from [`parrot.cli.tui.widgets.TranscriptView`](API-Reference-parrot.cli.tui.widgets).

## Alias `TurnCancelled`

Re-exported from [`parrot.cli.events.TurnCancelled`](API-Reference-parrot.cli.events).

## Alias `TurnCompleted`

Re-exported from [`parrot.cli.events.TurnCompleted`](API-Reference-parrot.cli.events).

## Alias `TurnFailed`

Re-exported from [`parrot.cli.events.TurnFailed`](API-Reference-parrot.cli.events).

## Alias `TurnRunner`

Re-exported from [`parrot.cli.session.TurnRunner`](API-Reference-parrot.cli.session).
