# parrot_tools.prophetforecast

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/prophetforecast.py)

ProphetForecastTool for time series forecasting using Facebook Prophet.

## Alias `AbstractTool`

Re-exported from [`parrot_tools.abstract.AbstractTool`](ref:parrot_tools.abstract).

## Alias `AbstractToolArgsSchema`

Re-exported from [`parrot_tools.abstract.AbstractToolArgsSchema`](ref:parrot_tools.abstract).

## Class `ProphetForecastArgs`

Arguments for :class:`ProphetForecastTool`.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `dataframe` | `str` |  |
| `ds_column` | `str` |  |
| `y_column` | `str` |  |
| `periods` | `int` |  |
| `freq` | `str` |  |
| `include_history` | `bool` |  |

### Method `ProphetForecastArgs.validate_periods`

`validate_periods(value: int) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `int` |  |  |

Returns: `int`

## Class `ProphetForecastTool`

Generate time series forecasts with Facebook Prophet and return plots.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dataframes` | `Optional[Dict[str, pd.DataFrame]]` | `None` |  |
| `alias_map` | `Optional[Dict[str, str]]` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `dataframes` | `Dict[str, pd.DataFrame]` |  |
| `alias_map` | `Dict[str, str]` |  |

### Method `ProphetForecastTool.update_context`

Update internal references to available DataFrames and aliases.

`update_context(dataframes: Dict[str, pd.DataFrame], alias_map: Optional[Dict[str, str]] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dataframes` | `Dict[str, pd.DataFrame]` |  |  |
| `alias_map` | `Optional[Dict[str, str]]` | `None` |  |

## Alias `ToolResult`

Re-exported from [`parrot_tools.abstract.ToolResult`](ref:parrot_tools.abstract).
