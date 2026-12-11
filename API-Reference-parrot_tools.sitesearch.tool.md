# parrot_tools.sitesearch.tool

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/sitesearch/tool.py)

SiteSearch tool for site-specific crawling with markdown output.

## Class `SiteSearch`

Perform Google-powered site searches and return rendered content as markdown.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` |  |

## Class `SiteSearchArgs`

Arguments schema for :class:`SiteSearch`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `Optional[str]` | `None` | Base URL of the site to explore (e.g., https://www.statista.com/). Required if preset is not provided. |
| `query` | `Optional[str]` | `None` | Terms to search for within the provided site |
| `preset` | `Optional[str]` | `None` | Preset name for predefined search configurations. Use 'site_presets_list' tool to discover available presets. If provided, url and selectors will be taken from preset configuration. |
| `selectors` | `Optional[List[str]]` | `None` | Optional CSS selectors to extract specific page areas after rendering |
| `max_results` | `int` | `3` | Maximum number of search results to process |

### Method `SiteSearchArgs.validate_url_or_preset`

Validate that either url or preset is provided.

`validate_url_or_preset() -> 'SiteSearchArgs'`

Returns: `'SiteSearchArgs'`
