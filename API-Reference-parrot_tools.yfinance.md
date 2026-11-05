# parrot_tools.yfinance

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/yfinance.py)

YFinance tool for retrieving market data via Yahoo Finance.

## Alias `AbstractTool`

Re-exported from [`parrot_tools.abstract.AbstractTool`](ref:parrot_tools.abstract).

## Alias `AbstractToolArgsSchema`

Re-exported from [`parrot_tools.abstract.AbstractToolArgsSchema`](ref:parrot_tools.abstract).

## Alias `DEFAULT_TOOL_CACHE_TTL`

Re-exported from [`parrot_tools.cache.DEFAULT_TOOL_CACHE_TTL`](ref:parrot_tools.cache).

## Alias `ToolCache`

Re-exported from [`parrot_tools.cache.ToolCache`](ref:parrot_tools.cache).

## Alias `ToolResult`

Re-exported from [`parrot_tools.abstract.ToolResult`](ref:parrot_tools.abstract).

## Class `YFinanceArgs`

Argument schema for :class:`YFinanceTool`.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `ticker` | `str` |  |
| `action` | `Literal['quote', 'info', 'history', 'financials', 'options']` |  |
| `period` | `Optional[str]` |  |
| `interval` | `Optional[str]` |  |
| `start` | `Optional[Union[datetime, str]]` |  |
| `end` | `Optional[Union[datetime, str]]` |  |
| `auto_adjust` | `bool` |  |
| `include_actions` | `bool` |  |

### Method `YFinanceArgs.normalize_ticker`

`normalize_ticker(value: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `str` |  |  |

Returns: `str`

## Class `YFinanceTool`

Retrieve quotes, company information, and financial statements via Yahoo Finance.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cache_ttl` | `int` | `DEFAULT_TOOL_CACHE_TTL` |  |
| `**kwargs` |  | `{}` |  |

## Attribute `logger`
