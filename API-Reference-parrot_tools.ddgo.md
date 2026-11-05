# parrot_tools.ddgo

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/ddgo.py)

DuckDuckGo Search Toolkit for AI-Parrot.

This toolkit provides web search capabilities using the ddgs library directly,
removing all Langchain dependencies and implementing proper backoff retry for rate limiting.

## Alias `AbstractToolkit`

Re-exported from [`parrot_tools.toolkit.AbstractToolkit`](ref:parrot_tools.toolkit).

## Class `DuckDuckGoToolkit`

DuckDuckGo Search Toolkit providing comprehensive search capabilities.

This toolkit uses the ddgs library directly for improved performance and reliability,
with built-in backoff retry mechanisms for handling rate limits.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

### Method `DuckDuckGoToolkit.web_search`

Search the web using DuckDuckGo.

`web_search(query: str, region: str = 'us-en', safesearch: str = 'moderate', timelimit: Optional[str] = None, max_results: int = 10, page: int = 1) -> ToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Search query |
| `region` | `str` | `'us-en'` | Search region (e.g., us-en, uk-en, ru-ru) |
| `safesearch` | `str` | `'moderate'` | Safe search level (on, moderate, off) |
| `timelimit` | `Optional[str]` | `None` | Time limit (d, w, m, y) |
| `max_results` | `int` | `10` | Maximum number of results |
| `page` | `int` | `1` | Page number for results |

Returns: `ToolResult` — ToolResult containing search results

### Method `DuckDuckGoToolkit.news_search`

Search for news using DuckDuckGo.

`news_search(query: str, region: str = 'us-en', safesearch: str = 'moderate', timelimit: Optional[str] = None, max_results: int = 10) -> ToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | News search query |
| `region` | `str` | `'us-en'` | Search region |
| `safesearch` | `str` | `'moderate'` | Safe search level |
| `timelimit` | `Optional[str]` | `None` | Time limit for news |
| `max_results` | `int` | `10` | Maximum number of results |

Returns: `ToolResult` — ToolResult containing news results

### Method `DuckDuckGoToolkit.image_search`

Search for images using DuckDuckGo.

`image_search(query: str, region: str = 'us-en', safesearch: str = 'moderate', size: Optional[str] = None, color: Optional[str] = None, type_image: Optional[str] = None, layout: Optional[str] = None, license_image: Optional[str] = None, max_results: int = 10) -> ToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Image search query |
| `region` | `str` | `'us-en'` | Search region |
| `safesearch` | `str` | `'moderate'` | Safe search level |
| `size` | `Optional[str]` | `None` | Image size filter |
| `color` | `Optional[str]` | `None` | Color filter |
| `type_image` | `Optional[str]` | `None` | Image type filter |
| `layout` | `Optional[str]` | `None` | Layout filter |
| `license_image` | `Optional[str]` | `None` | License filter |
| `max_results` | `int` | `10` | Maximum number of results |

Returns: `ToolResult` — ToolResult containing image results

### Method `DuckDuckGoToolkit.video_search`

Search for videos using DuckDuckGo.

`video_search(query: str, region: str = 'us-en', safesearch: str = 'moderate', timelimit: Optional[str] = None, resolution: Optional[str] = None, duration: Optional[str] = None, license_videos: Optional[str] = None, max_results: int = 10) -> ToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Video search query |
| `region` | `str` | `'us-en'` | Search region |
| `safesearch` | `str` | `'moderate'` | Safe search level |
| `timelimit` | `Optional[str]` | `None` | Time limit for videos |
| `resolution` | `Optional[str]` | `None` | Video resolution filter |
| `duration` | `Optional[str]` | `None` | Video duration filter |
| `license_videos` | `Optional[str]` | `None` | Video license filter |
| `max_results` | `int` | `10` | Maximum number of results |

Returns: `ToolResult` — ToolResult containing video results

## Class `ImageSearchArgs`

Arguments for image search.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Image search query |
| `region` | `str` | `'us-en'` | Search region |
| `safesearch` | `str` | `'moderate'` | Safe search level |
| `size` | `Optional[str]` | `None` | Image size filter: Small, Medium, Large, Wallpaper |
| `color` | `Optional[str]` | `None` | Color filter: color, Monochrome, Red, Orange, etc. |
| `type_image` | `Optional[str]` | `None` | Image type: photo, clipart, gif, transparent, line |
| `layout` | `Optional[str]` | `None` | Layout: Square, Tall, Wide |
| `license_image` | `Optional[str]` | `None` | License: any, Public, Share, ShareCommercially, Modify |
| `max_results` | `int` | `10` | Maximum number of image results |

## Class `NewsSearchArgs`

Arguments for news search.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | News search query |
| `region` | `str` | `'us-en'` | Search region |
| `safesearch` | `str` | `'moderate'` | Safe search level |
| `timelimit` | `Optional[str]` | `None` | Time limit for news |
| `max_results` | `int` | `10` | Maximum number of news results |

## Alias `ToolResult`

Re-exported from [`parrot_tools.abstract.ToolResult`](ref:parrot_tools.abstract).

## Class `VideoSearchArgs`

Arguments for video search.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Video search query |
| `region` | `str` | `'us-en'` | Search region |
| `safesearch` | `str` | `'moderate'` | Safe search level |
| `timelimit` | `Optional[str]` | `None` | Time limit for videos |
| `resolution` | `Optional[str]` | `None` | Video resolution: high, standard |
| `duration` | `Optional[str]` | `None` | Video duration: short, medium, long |
| `license_videos` | `Optional[str]` | `None` | Video license filter |
| `max_results` | `int` | `10` | Maximum number of video results |

## Class `WebSearchArgs`

Arguments for web search.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Search query |
| `region` | `str` | `'us-en'` | Search region (e.g., us-en, uk-en, ru-ru) |
| `safesearch` | `str` | `'moderate'` | Safe search level: on, moderate, off |
| `timelimit` | `Optional[str]` | `None` | Time limit: d(day), w(week), m(month), y(year) |
| `max_results` | `int` | `10` | Maximum number of results to return |
| `page` | `int` | `1` | Page number for results |
