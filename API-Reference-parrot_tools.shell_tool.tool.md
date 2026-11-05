# parrot_tools.shell_tool.tool

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/shell_tool/tool.py)

## Alias `AbstractTool`

Re-exported from [`parrot_tools.abstract.AbstractTool`](ref:parrot_tools.abstract).

## Alias `ActionResult`

Re-exported from [`parrot_tools.shell_tool.actions.ActionResult`](ref:parrot_tools.shell_tool.actions).

## Alias `BaseAction`

Re-exported from [`parrot_tools.shell_tool.actions.BaseAction`](ref:parrot_tools.shell_tool.actions).

## Alias `CheckExists`

Re-exported from [`parrot_tools.shell_tool.actions.CheckExists`](ref:parrot_tools.shell_tool.actions).

## Alias `CommandObject`

Re-exported from [`parrot_tools.shell_tool.models.CommandObject`](ref:parrot_tools.shell_tool.models).

## Alias `CopyFile`

Re-exported from [`parrot_tools.shell_tool.actions.CopyFile`](ref:parrot_tools.shell_tool.actions).

## Alias `DeleteFile`

Re-exported from [`parrot_tools.shell_tool.actions.DeleteFile`](ref:parrot_tools.shell_tool.actions).

## Alias `EvalAction`

Re-exported from [`parrot_tools.shell_tool.engine.EvalAction`](ref:parrot_tools.shell_tool.engine).

## Alias `ExecFile`

Re-exported from [`parrot_tools.shell_tool.actions.ExecFile`](ref:parrot_tools.shell_tool.actions).

## Alias `ListFiles`

Re-exported from [`parrot_tools.shell_tool.actions.ListFiles`](ref:parrot_tools.shell_tool.actions).

## Alias `MoveFile`

Re-exported from [`parrot_tools.shell_tool.actions.MoveFile`](ref:parrot_tools.shell_tool.actions).

## Alias `PlanStep`

Re-exported from [`parrot_tools.shell_tool.models.PlanStep`](ref:parrot_tools.shell_tool.models).

## Alias `ReadFile`

Re-exported from [`parrot_tools.shell_tool.actions.ReadFile`](ref:parrot_tools.shell_tool.actions).

## Alias `RunCommand`

Re-exported from [`parrot_tools.shell_tool.actions.RunCommand`](ref:parrot_tools.shell_tool.actions).

## Alias `SecureShellMixin`

Re-exported from [`parrot_tools.shell_tool.security.SecureShellMixin`](ref:parrot_tools.shell_tool.security).

## Alias `SecurityPolicy`

Re-exported from [`parrot_tools.shell_tool.security.SecurityPolicy`](ref:parrot_tools.shell_tool.security).

## Class `ShellTool`

Interactive Shell tool with optional PTY support.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `security_policy` | `Any` | `_NO_POLICY` | A ``SecurityPolicy`` instance to enforce. If omitted, defaults to ``SecurityPolicy.moderate()``. If ``None`` explicitly, no policy is applied (backward compat). |
| `**kwargs` | `Any` | `{}` | Forwarded to ``AbstractTool.__init__``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |

## Alias `ShellToolArgs`

Re-exported from [`parrot_tools.shell_tool.models.ShellToolArgs`](ref:parrot_tools.shell_tool.models).

## Alias `WriteFile`

Re-exported from [`parrot_tools.shell_tool.actions.WriteFile`](ref:parrot_tools.shell_tool.actions).
