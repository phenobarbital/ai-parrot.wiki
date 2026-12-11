# parrot.memory.dynamics.cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/memory/dynamics/cli.py)

Lazy memory CLI registration; resource acquisition belongs to command execution.

## Alias `AgentMemoryToolkit`

Re-exported from [`parrot.memory.agent_memory.toolkit.AgentMemoryToolkit`](API-Reference-parrot.memory.agent_memory.toolkit).

## Alias `MemoryNamespace`

Re-exported from [`parrot.memory.episodic.models.MemoryNamespace`](API-Reference-parrot.memory.episodic.models).

## Function `register_memory_commands`

Attach status/recall/cite/review/forget/sync/import-feedback/export-reviews commands.

`register_memory_commands(group: click.Group) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `group` | `click.Group` |  |  |
