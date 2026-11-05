# parrot_tools.fred_api

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/fred_api.py)

FredAPITool for interacting with Federal Reserve Economic Data (FRED) API.

## Alias `AbstractTool`

Re-exported from [`parrot_tools.abstract.AbstractTool`](ref:parrot_tools.abstract).

## Alias `AbstractToolArgsSchema`

Re-exported from [`parrot_tools.abstract.AbstractToolArgsSchema`](ref:parrot_tools.abstract).

## Alias `DEFAULT_TOOL_CACHE_TTL`

Re-exported from [`parrot_tools.cache.DEFAULT_TOOL_CACHE_TTL`](ref:parrot_tools.cache).

## Class `FredAPITool`

Tool for fetching economic data from the Federal Reserve Economic Data (FRED) API.

This tool uses the requests-based HTTPService to interact with the FRED API
in an async manner, avoiding blocking calls.

Common endpoints:
- series/observations: Get data for a specific series.
- releases/dates: Get release dates.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cache_ttl` | `int` | `DEFAULT_TOOL_CACHE_TTL` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |
| `args_schema` | `Type[BaseModel]` |  |
| `BASE_URL` | `str` |  |

## Class `FredToolArgsSchema`

Schema for FredAPITool arguments.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `series_id` | `str` |  |
| `endpoint` | `str` |  |
| `api_key` | `Optional[str]` |  |
| `start_date` | `Optional[str]` |  |
| `end_date` | `Optional[str]` |  |
| `params` | `Optional[Dict[str, Any]]` |  |

## Alias `ToolCache`

Re-exported from [`parrot_tools.cache.ToolCache`](ref:parrot_tools.cache).

## Alias `ToolResult`

Re-exported from [`parrot_tools.abstract.ToolResult`](ref:parrot_tools.abstract).
