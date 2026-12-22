# parrot_tools.shell_tool.tool

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/shell_tool/tool.py)

## Alias `AbstractTool`

Re-exported from `parrot_tools.abstract.AbstractTool`.

## Alias `ActionResult`

Re-exported from [`parrot_tools.shell_tool.actions.ActionResult`](API-Reference-parrot_tools.shell_tool.actions).

## Alias `BaseAction`

Re-exported from [`parrot_tools.shell_tool.actions.BaseAction`](API-Reference-parrot_tools.shell_tool.actions).

## Alias `CheckExists`

Re-exported from [`parrot_tools.shell_tool.actions.CheckExists`](API-Reference-parrot_tools.shell_tool.actions).

## Alias `CommandObject`

Re-exported from [`parrot_tools.shell_tool.models.CommandObject`](API-Reference-parrot_tools.shell_tool.models).

## Alias `CopyFile`

Re-exported from [`parrot_tools.shell_tool.actions.CopyFile`](API-Reference-parrot_tools.shell_tool.actions).

## Alias `DeleteFile`

Re-exported from [`parrot_tools.shell_tool.actions.DeleteFile`](API-Reference-parrot_tools.shell_tool.actions).

## Alias `EvalAction`

Re-exported from [`parrot_tools.shell_tool.engine.EvalAction`](API-Reference-parrot_tools.shell_tool.engine).

## Alias `ExecFile`

Re-exported from [`parrot_tools.shell_tool.actions.ExecFile`](API-Reference-parrot_tools.shell_tool.actions).

## Alias `ListFiles`

Re-exported from [`parrot_tools.shell_tool.actions.ListFiles`](API-Reference-parrot_tools.shell_tool.actions).

## Alias `MoveFile`

Re-exported from [`parrot_tools.shell_tool.actions.MoveFile`](API-Reference-parrot_tools.shell_tool.actions).

## Alias `PlanStep`

Re-exported from [`parrot_tools.shell_tool.models.PlanStep`](API-Reference-parrot_tools.shell_tool.models).

## Alias `ReadFile`

Re-exported from [`parrot_tools.shell_tool.actions.ReadFile`](API-Reference-parrot_tools.shell_tool.actions).

## Alias `RunCommand`

Re-exported from [`parrot_tools.shell_tool.actions.RunCommand`](API-Reference-parrot_tools.shell_tool.actions).

## Alias `SecureShellMixin`

Re-exported from [`parrot_tools.shell_tool.security.SecureShellMixin`](API-Reference-parrot_tools.shell_tool.security).

## Alias `SecurityPolicy`

Re-exported from [`parrot_tools.shell_tool.security.SecurityPolicy`](API-Reference-parrot_tools.shell_tool.security).

## Class `ShellTool`

Interactive Shell tool with optional PTY support.

Under a security policy with ``sandbox_dir``, commands run in the sandbox
root by default; every ``work_dir`` (tool, command or plan step) must
resolve inside the sandbox, and ``env`` may only set the keys in
``SecureShellMixin.allowed_env_keys`` / ``allowed_env_prefixes``. Commands
run through ``/bin/sh -c`` (not a login shell) with ``HOME`` set to
``SANDBOX_HOME``.

``sandbox_dir`` is a check of the command's words, not a containment
boundary: while the policy allows a program that runs code (an
interpreter, or anything at PERMISSIVE), that code reaches every file the
process can. ``SecurityPolicy.moderate()`` leaves the interpreters out of
its defaults under a ``sandbox_dir`` for that reason.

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

Re-exported from [`parrot_tools.shell_tool.models.ShellToolArgs`](API-Reference-parrot_tools.shell_tool.models).

## Alias `WriteFile`

Re-exported from [`parrot_tools.shell_tool.actions.WriteFile`](API-Reference-parrot_tools.shell_tool.actions).
