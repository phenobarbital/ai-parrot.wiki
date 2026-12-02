# parrot.interfaces.rss_content

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/interfaces/rss_content.py)

RSSContentInterface - RSS parsing with content extraction from linked pages.

## Class `RSSContentInterface`

Extends RSSInterface to fetch and summarize content from linked pages.

### Method `RSSContentInterface.read_rss_with_content`

Read RSS feed and fetch content summaries from linked pages.

:param url: URL of the RSS feed.
:param limit: Maximum number of items to return.
:param max_chars: Maximum characters for content summary (~1000 default).
:param output_format: Output format ('dict', 'markdown', 'yaml').
:param fetch_content: If False, skip content fetching (just RSS parsing).
:return: Parsed feed with content summaries.

`read_rss_with_content(url: str, limit: int = 10, max_chars: int = 1000, output_format: str = 'dict', fetch_content: bool = True) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |
| `limit` | `int` | `10` |  |
| `max_chars` | `int` | `1000` |  |
| `output_format` | `str` | `'dict'` |  |
| `fetch_content` | `bool` | `True` |  |

Returns: `Any`

## Alias `RSSInterface`

Re-exported from [`parrot.interfaces.rss.RSSInterface`](API-Reference-parrot.interfaces.rss).

## Alias `cPrint`

Re-exported from [`parrot.utils.cPrint`](API-Reference-parrot.utils).
