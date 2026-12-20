# parrot.flows.dev_loop.models.grok

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/models/grok.py)

Grok dispatch profile for the dev-loop flow.

## Class `GrokCodeDispatchProfile`

Declarative profile consumed by ``GrokCodeDispatcher.dispatch()``.

This profile targets Grok models. The dispatcher supplies the coding-agent
loop locally, so the model only needs standard chat/tool-calling support.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `subagent` | `Literal['sdd-worker']` | `'sdd-worker'` |  |
| `model` | `str` | `'grok-build-0.1'` |  |
| `sandbox` | `Literal['workspace-write']` | `'workspace-write'` |  |
| `approval_policy` | `Literal['never']` | `'never'` |  |
| `timeout_seconds` | `int` | `1800` |  |
| `max_turns` | `int` | `40` |  |
| `max_tokens` | `int` | `8192` |  |
| `temperature` | `float` | `0.0` |  |
| `command_timeout_seconds` | `int` | `300` |  |
| `parallel_tool_calls` | `bool` | `True` | Let the model request several tools in ONE turn. |
| `restrict_command_paths` | `bool` | `True` | Reject run_command path arguments outside the worktree. |
| `allowed_commands` | `List[str]` |  | Executable names allowed through the run_command tool. |
