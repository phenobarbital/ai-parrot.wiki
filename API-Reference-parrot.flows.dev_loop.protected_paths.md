# parrot.flows.dev_loop.protected_paths

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/flows/dev_loop/protected_paths.py)

Host-applied agent configuration a delegated coder must never change (issue:5c75ea61aceb).

The host sandbox denies a worker the agent definitions, slash commands, skills, hooks, workflows and
settings under ``.claude/``. In-process coder seats and the engine merge run outside that sandbox, so the
same list is enforced by the coder file tools and by the merge fidelity gate. Standard library only.

## Attribute `PROTECTED_AGENT_CONFIG_DIRS`

Type: `tuple[str, ...]`

## Attribute `PROTECTED_AGENT_CONFIG_FILES`

Type: `tuple[str, ...]`

## Function `is_protected_agent_config`

Return whether the repository-relative ``path`` is host-applied agent configuration.

`is_protected_agent_config(path: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |

Returns: `bool`

## Function `refuse_protected_write`

Reject a delegated coder's file-tool write to agent configuration, through aliases too.

`refuse_protected_write(cwd: Path, path: Path) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cwd` | `Path` |  | The coder's worktree root. |
| `path` | `Path` |  | The file the tool is about to write. |

Raises:

- `ValueError` — If the resolved target is host-applied agent configuration.
