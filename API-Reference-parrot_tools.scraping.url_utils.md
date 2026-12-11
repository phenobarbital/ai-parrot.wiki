# parrot_tools.scraping.url_utils

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/scraping/url_utils.py)

URL normalization utilities for the CrawlEngine.

Provides consistent URL normalization for deduplication across
crawl sessions. All discovered URLs pass through normalize_url()
before being added to the visited set or frontier queue.

## Function `normalize_url`

Normalize a URL for deduplication.

`normalize_url(url: str, base: str = '') -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  | The URL to normalize (absolute or relative). |
| `base` | `str` | `''` | Base URL used to resolve relative references. |

Returns: `Optional[str]` — The normalized URL string, or ``None`` if the URL should be discarded (empty, malformed, or non-HTTP scheme).
