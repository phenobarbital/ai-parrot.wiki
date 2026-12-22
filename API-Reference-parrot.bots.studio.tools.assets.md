# parrot.bots.studio.tools.assets

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/studio/tools/assets.py)

Per-agent asset file tools (TASK-2514) and their database-mode path.

## Alias `tool`

Re-exported from [`parrot.tools.tool`](API-Reference-parrot.tools).

## Function `write_identity_file`

Write a canonical identity file for ``agent_name`` (TASK-2514).

`write_identity_file(agent_name: str, filename: str, content: str) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |
| `filename` | `str` |  |  |
| `content` | `str` |  |  |

Returns: `dict`

## Function `write_kb_file`

Write a KB file for ``agent_name`` (TASK-2514).

`write_kb_file(agent_name: str, filename: str, content: str) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |
| `filename` | `str` |  |  |
| `content` | `str` |  |  |

Returns: `dict`

## Function `write_skill_file`

Write a per-agent skill file for ``agent_name`` (TASK-2514).

`write_skill_file(agent_name: str, filename: str, content: str) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |
| `filename` | `str` |  |  |
| `content` | `str` |  |  |

Returns: `dict`
