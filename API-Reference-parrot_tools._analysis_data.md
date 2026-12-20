# parrot_tools._analysis_data

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/_analysis_data.py)

Dataset binding shared by the opt-in statistical analysis tools.

## Alias `AbstractTool`

Re-exported from `parrot_tools.abstract.AbstractTool`.

## Class `AnalysisDataTool`

Resolve each call against its current catalog without caching session data.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dataframes` | `dict[str, pd.DataFrame] \| None` | `None` |  |
| `alias_map` | `dict[str, str] \| None` | `None` |  |
| `context_provider` | `DataContextProvider \| None` | `None` |  |
| `parent_agent` | `Any` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

### Method `AnalysisDataTool.set_parent_agent`

Support callers using the legacy parent-agent binding API.

`set_parent_agent(agent: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `Any` |  |  |

### Method `AnalysisDataTool.execute`

Keep the failure flag consistent for errors raised before the tool body.

`execute(*args: Any, **kwargs: Any) -> ToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `ToolResult`

## Attribute `DataContextProvider`

## Alias `ToolResult`

Re-exported from `parrot_tools.abstract.ToolResult`.
