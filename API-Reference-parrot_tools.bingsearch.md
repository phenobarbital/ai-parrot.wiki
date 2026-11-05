# parrot_tools.bingsearch

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/bingsearch.py)

Bing Search Tool implementation for the ai-parrot framework.

## Class `BingSearchArgs`

Arguments for the Bing Search Tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | The search query to execute on Bing. |
| `count` | `Optional[int]` | `10` | The number of search results to return. |
| `offset` | `Optional[int]` | `0` | The zero-based offset that indicates the number of search results to skip before returning results. |
| `mkt` | `Optional[str]` | `'en-US'` | The market where the results come from. Typically, mkt is the country where the user is making the request from. |
| `safeSearch` | `Optional[str]` | `'Moderate'` | Filter search results for adult content (Off, Moderate, Strict). |

## Class `BingSearchTool`

Tool to execute web searches using the Bing Search API.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |
