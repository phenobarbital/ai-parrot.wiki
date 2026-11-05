# parrot_tools.serpapi

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-tools/src/parrot_tools/serpapi.py)

SerpApi Search Tool implementation for the ai-parrot framework.

## Class `SerpApiSearchArgs`

Arguments for the SerpApi Search Tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | The search query to execute via SerpApi. |
| `engine` | `Optional[str]` | `'google'` | The search engine to use (e.g., 'google', 'bing', 'baidu', 'yahoo'). |
| `num` | `Optional[int]` | `10` | The number of search results to return. |
| `gl` | `Optional[str]` | `'us'` | Country for geolocation. |
| `hl` | `Optional[str]` | `'en'` | Language of the search results. |

## Class `SerpApiSearchTool`

Tool to execute web searches using SerpApi.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |
