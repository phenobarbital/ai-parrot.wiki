# parrot.bots.studio.tools.agents

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/bots/studio/tools/agents.py)

YAML-agent factory tool (absorbs AgentFactory) and its database-mode path.

## Function `create_yaml_agent`

Create + register a YAML-defined agent (absorbs AgentFactory's
finalize step — TASK-2521).

`create_yaml_agent(name: str, bot_class: str = 'BasicBot', llm: str | None = None, description: str | None = None, category: str = 'general') -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Agent slug. |
| `bot_class` | `str` | `'BasicBot'` | Base class name (e.g. ``"BasicBot"``, ``"Agent"``). |
| `llm` | `str \| None` | `None` | Optional ``"provider:model"`` string. |
| `description` | `str \| None` | `None` | Optional human-readable description. |
| `category` | `str` | `'general'` | YAML category sub-directory. |

Returns: `dict` — The ``finalize_agent_registration`` result dict (``yaml_path``, ``registered``, ``agent_name``, ...).

## Alias `tool`

Re-exported from [`parrot.tools.tool`](API-Reference-parrot.tools).
