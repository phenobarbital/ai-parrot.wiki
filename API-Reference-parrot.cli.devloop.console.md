# parrot.cli.devloop.console

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/cli/devloop/console.py)

Console engine — session, slash commands, gates for ``parrot devloop``.

``DevLoopConsole`` orchestrates: wizard → dispatch → Rich Live rendering →
interactive gate resolution → slash commands. Modal terminal discipline:
one writer at a time (pause/resume Live around prompts).

## Alias `BackendInfo`

Re-exported from [`parrot.flows.dev_loop.catalog.BackendInfo`](API-Reference-parrot.flows.dev_loop.catalog).

## Alias `DevAgentSpec`

Re-exported from [`parrot.flows.dev_loop.models.DevAgentSpec`](API-Reference-parrot.flows.dev_loop.models).

## Class `DevLoopConsole`

Interactive console session for dev-loop flows.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `console` | `Optional[Console]` | `None` |  |
| `session` | `Optional[PromptSession]` | `None` |  |

### Method `DevLoopConsole.start`

Run the interactive console session.

`start(*, brief_file: str | None = None, revision: bool = False, dev_agents: list[DevAgentSpec] | None = None, intake_text: str | None = None, skip_confirm: bool = False) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief_file` | `str \| None` | `None` | Optional path to a YAML/JSON brief file. |
| `revision` | `bool` | `False` | Whether to collect a ``RevisionBrief`` instead. |
| `dev_agents` | `list[DevAgentSpec] \| None` | `None` | Optional ``--dev-agent`` pool rows (FEAT-388 G2). Merges into whichever brief is built; a ``--brief`` file's own ``dev_agents`` (if set) wins over this. |
| `intake_text` | `str \| None` | `None` | Optional ``--text`` free-text feature request (FEAT-388 G4) — non-interactive intake, skipping the kind picker and the multiline prompt. |
| `skip_confirm` | `bool` | `False` | ``--yes`` — skip the intake accept/edit/redo/ cancel confirm loop (FEAT-388 G5); only meaningful with ``intake_text``. |

Returns: `int` — Exit code (0 = success, 1 = preflight failure or invalid brief).

## Alias `FeatureDraft`

Re-exported from [`parrot.cli.devloop.intake.FeatureDraft`](API-Reference-parrot.cli.devloop.intake).

## Alias `JudgePanelConfig`

Re-exported from [`parrot.flows.dev_loop.models.JudgePanelConfig`](API-Reference-parrot.flows.dev_loop.models).

## Alias `RunView`

Re-exported from [`parrot.cli.devloop.renderer.RunView`](API-Reference-parrot.cli.devloop.renderer).

## Alias `get_console`

Re-exported from [`parrot.cli.console.get_console`](API-Reference-parrot.cli.console).

## Attribute `logger`
