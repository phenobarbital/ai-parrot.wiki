# parrot.cli.tui

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/cli/tui/__init__.py)

Textual full-screen workspace for ``parrot agent`` (FEAT-573, spec §3 M11-M12).

Import cost matters: ``parrot.cli.agent_repl`` imports ``parrot.cli.tui.app``
lazily and only when the resolved UI mode is TUI (AC22). This package module
therefore re-exports its public names through ``__getattr__`` so importing the
package itself never imports ``textual``.

## Exports

This package resolves its public names from its submodules, so they are documented on the
pages listed below rather than here.

- `AgentWorkspaceApp`
- `Composer`
- `LogDrawer`
- `StatusBar`
- `ToolActivity`
- `TranscriptView`
- `TurnPanel`

## Submodules

- [`parrot.cli.tui.adapter`](API-Reference-parrot.cli.tui.adapter)
- [`parrot.cli.tui.app`](API-Reference-parrot.cli.tui.app)
- [`parrot.cli.tui.widgets`](API-Reference-parrot.cli.tui.widgets)
