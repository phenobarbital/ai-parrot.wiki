# parrot.interfaces.rss

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/interfaces/rss.py)

## Alias `HTTPService`

Re-exported from [`parrot.interfaces.http.HTTPService`](API-Reference-parrot.interfaces.http).

## Class `RSSInterface`

RSSInterface.

Interface for reading and parsing RSS/Atom feeds.

### Method `RSSInterface.read_rss`

Reads an RSS feed from a URL and returns parsed items.

:param url: URL of the RSS feed.
:param limit: Maximum number of items to return (default: 10).
:param output_format: Output format ('dict', 'markdown', 'yaml').
:return: Parsed feed items in the requested format.

`read_rss(url: str, limit: int = 10, output_format: str = 'dict') -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |
| `limit` | `int` | `10` |  |
| `output_format` | `str` | `'dict'` |  |

Returns: `Any`

## Alias `cPrint`

Re-exported from [`parrot.utils.cPrint`](API-Reference-parrot.utils).
