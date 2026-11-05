# parrot.flows.dev_loop.models.llm

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/flows/dev_loop/models/llm.py)

Local OpenAI-compatible coding-agent dispatch profile (FEAT-129).

## Class `LLMCodeDispatchProfile`

Declarative profile consumed by ``LLMCodeDispatcher.dispatch()``.

This profile targets OpenAI-compatible ``AbstractClient`` implementations
via ``LLMFactory``. The dispatcher supplies the coding-agent loop locally,
so the model only needs standard chat/tool-calling support.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `subagent` | `Literal['sdd-worker', 'sdd-coder']` | `'sdd-worker'` |  |
| `llm` | `str` | `'nvidia:minimaxai/minimax-m3'` |  |
| `sandbox` | `Literal['workspace-write']` | `'workspace-write'` |  |
| `approval_policy` | `Literal['never']` | `'never'` |  |
| `timeout_seconds` | `int` | `1800` |  |
| `max_turns` | `int` | `40` |  |
| `max_tokens` | `int` | `8192` |  |
| `temperature` | `float` | `0.0` |  |
| `command_timeout_seconds` | `int` | `300` |  |
| `parallel_tool_calls` | `bool` | `True` | Let the model request several tools in ONE turn. The dispatch loop already executes every call in a turn sequentially, so this only changes how much work fits in a turn — and a turn is the scarce resource: with it disabled, reading five files costs five turns of a `max_turns` budget that whole tasks were dying against. Set False for a backend that mis-handles multi-call turns. |
| `restrict_command_paths` | `bool` | `True` | Reject a run_command argv whose path arguments point outside the worktree. This provides early feedback for accidental cross-checkout access (a seat running pytest/sed/git against the main clone by absolute path, or an inline `python -c` that writes there), which is the one that actually happens. Independently, command execution uses Bubblewrap filesystem protection, including read-only shared environments. |
| `allowed_commands` | `List[str]` |  | Executable names allowed through the run_command tool. The sdd-coder engine extends this list per attempt with the validation registry's runner binaries (FEAT-709); the default list itself is unchanged. Everything past `find` is here because seats reached for it constantly and every rejection cost a whole turn: `ruff`/`mypy` ARE this repo's lint gate, `mkdir`/`mv` are how a task creates a package or files a completed TASK, `grep` is what a model falls back to when search_files fails, `head`/`tail`/`wc` are how it samples or sizes a file it does not want to read whole, and `awk`/`jq` are how it slices text or reads the per-spec task index without burning a turn on a `python -c` one-liner. None of these tokens collide with `restrict_command_paths`: an `awk` program (`{print $1}`) or a `jq` filter (`.tasks[].id`) is not path-shaped, since that check only inspects tokens starting with `/`, `./`, `../` or `~/`. This list is an ergonomics guard, not a security boundary — `python` and `git` are already on it. |
| `enable_thinking` | `bool` | `False` | Forward Nvidia reasoning flags for models such as z-ai/glm-5.2. |
| `clear_thinking` | `bool` | `False` |  |
