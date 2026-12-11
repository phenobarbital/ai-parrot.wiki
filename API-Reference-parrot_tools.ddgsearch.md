# parrot_tools.ddgsearch

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/ddgsearch.py)

DuckDuckGo Search Tool for AI-Parrot.

## Alias `AbstractTool`

Re-exported from `parrot_tools.abstract.AbstractTool`.

## Class `DdgSearchTool`

Tool for performing web searches using DuckDuckGo.
This tool allows agents to search the web for information.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |
| `args_schema` | `Type[BaseModel]` |  |

## Alias `DuckDuckGoToolkit`

Re-exported from [`parrot_tools.ddgo.DuckDuckGoToolkit`](API-Reference-parrot_tools.ddgo).

## Alias `WebSearchArgs`

Re-exported from [`parrot_tools.ddgo.WebSearchArgs`](API-Reference-parrot_tools.ddgo).
