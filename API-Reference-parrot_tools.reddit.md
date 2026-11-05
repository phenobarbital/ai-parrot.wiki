# parrot_tools.reddit

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/reddit.py)

Reddit Toolkit for AI-Parrot.

This toolkit provides Reddit data extraction capabilities using PRAW (Python Reddit API Wrapper),
implementing proper backoff retry for rate limiting and OAuth2 authentication.

## Alias `AbstractToolkit`

Re-exported from [`parrot_tools.toolkit.AbstractToolkit`](ref:parrot_tools.toolkit).

## Class `Forbidden`

## Class `NotFound`

## Attribute `PRAW_AVAILABLE`

## Class `RedditToolkit`

Reddit Toolkit for extracting data from Reddit using PRAW.

Requires PRAW to be installed (`pip install praw`).

Authentication configuration (environment variables recommended):
- REDDIT_CLIENT_ID
- REDDIT_CLIENT_SECRET
- REDDIT_USER_AGENT
- REDDIT_USERNAME (optional)
- REDDIT_PASSWORD (optional)

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

### Method `RedditToolkit.reddit_extract_subreddit_posts`

Extract posts and optionally comments from a subreddit based on a search query.

`reddit_extract_subreddit_posts(subreddit_name: str, query: str, limit: int = 10, search_sort: str = 'new', time_filter: str = 'year', fetch_comments: bool = True, max_top_level_comments: int = 10) -> ToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `subreddit_name` | `str` |  | Name of the subreddit (e.g. "python") |
| `query` | `str` |  | Search query (e.g. "asyncio") |
| `limit` | `int` | `10` | Maximum number of posts to retrieve |
| `search_sort` | `str` | `'new'` | Sort order ("new", "relevance", "hot", "top", "comments") |
| `time_filter` | `str` | `'year'` | Time filter ("hour", "day", "week", "month", "year", "all") |
| `fetch_comments` | `bool` | `True` | Whether to fetch top-level comments |
| `max_top_level_comments` | `int` | `10` | Max top-level comments to fetch per post |

Returns: `ToolResult` — ToolResult with a list of flattened records (submissions and comments)

## Class `Redirect`

## Class `RequestException`

## Class `ResponseException`

## Class `SubredditSearchInput`

Input parameters for searching a subreddit.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `subreddit_name` | `str` |  | Name of the subreddit to search (without r/) |
| `query` | `str` |  | Search query (e.g. \ |
| `limit` | `int` | `10` | Maximum number of posts to retrieve |
| `search_sort` | `str` | `'new'` | Sort order: new, relevance, hot, top, comments |
| `time_filter` | `str` | `'year'` | Time filter: hour, day, week, month, year, all |
| `fetch_comments` | `bool` | `True` | Whether to fetch top-level comments for each post |
| `max_top_level_comments` | `int` | `10` | Max top-level comments to fetch per post |

## Class `TooManyRequests`

## Alias `ToolResult`

Re-exported from [`parrot_tools.abstract.ToolResult`](ref:parrot_tools.abstract).

## Function `safe_author`

Safely get author name, handling deleted users.

`safe_author(author) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `author` |  |  |  |

Returns: `Optional[str]`

## Function `utc_iso`

Convert a timestamp to an ISO 8601 string (UTC).

`utc_iso(ts: Optional[float]) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ts` | `Optional[float]` |  |  |

Returns: `Optional[str]`
