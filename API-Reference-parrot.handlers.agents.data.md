# parrot.handlers.agents.data

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-server/src/parrot/handlers/agents/data.py)

## Class `DataAnalystHandler`

Handler for creating in-memory empty PandasAgent instances.

This handles spinning up instances of empty PandasAgents which are 
used for in-session data analysis (Dataframes can be appended later).
These agents are intentionally ephemeral and not persistent unless specified.

### Method `DataAnalystHandler.post`

`post(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Alias `PandasAgent`

Re-exported from [`parrot.bots.data.PandasAgent`](ref:parrot.bots.data).

## Alias `agent_registry`

Re-exported from [`parrot.registry.agent_registry`](ref:parrot.registry).

## Alias `validate_path_segment`

Re-exported from [`parrot.utils.paths.validate_path_segment`](ref:parrot.utils.paths).
