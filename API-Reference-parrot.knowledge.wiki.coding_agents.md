# parrot.knowledge.wiki.coding_agents

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/coding_agents.py)

Native Codex, Claude Code and Gemini CLI wiring for the LLM Wiki.

The installer is intentionally stdlib-only: it can run in a repository before
the optional wiki indexing dependencies are available.  Existing settings are
merged, managed instruction blocks are marker-delimited, and hooks are
advisory (they never deny or rewrite a tool call).

## Attribute `NUDGE`

## Attribute `SKILL`

## Function `hook`

Emit an advisory hook response; malformed input is always fail-silent.

`hook(agent: str, stdin: TextIO | None = None, stdout: TextIO | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `str` |  |  |
| `stdin` | `TextIO \| None` | `None` |  |
| `stdout` | `TextIO \| None` | `None` |  |

Returns: `int`

## Function `install`

Install one agent integration and return changed asset descriptions.

`install(agent: str, root: Path = Path.cwd()) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `str` |  |  |
| `root` | `Path` | `Path.cwd()` |  |

Returns: `list[str]`
