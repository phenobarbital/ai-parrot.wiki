# parrot.handlers.scraping.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-server/src/parrot/handlers/scraping/models.py)

Pydantic request/response models for the Scraping HTTP API.

These models define the data contract between the navigator-frontend-next
ScrapingToolkit Svelte UI and the scraping handler endpoints at /api/v1/scraping/.

## Class `ActionInfo`

Description of a single browser action type for the UI.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Action identifier (e.g. 'click', 'navigate') |
| `description` | `str` | `''` | Human-readable description from docstring |
| `fields` | `Dict[str, Any]` |  | JSON schema of action parameters |
| `required` | `List[str]` |  | List of required field names |

## Class `CrawlRequest`

Request body for POST /api/v1/scraping/crawl.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `start_url` | `str` |  | Starting URL for the crawl |
| `depth` | `int` | `1` | Maximum crawl depth |
| `max_pages` | `Optional[int]` | `None` | Maximum number of pages to crawl |
| `follow_selector` | `Optional[str]` | `None` | CSS selector for links to follow |
| `follow_pattern` | `Optional[str]` | `None` | Regex pattern for URLs to follow |
| `plan_name` | `Optional[str]` | `None` | Name of a saved plan to apply to each crawled page |
| `plan` | `Optional[Dict[str, Any]]` | `None` | Inline plan definition to apply to each crawled page |
| `objective` | `Optional[str]` | `None` | Objective for auto-generating a plan if no plan is provided |
| `save_plan` | `bool` | `False` | Save the resolved plan after successful execution |
| `strategy` | `Literal['bfs', 'dfs']` | `'bfs'` | Crawl traversal strategy |
| `concurrency` | `int` | `1` | Number of concurrent scraping workers |

## Class `DriverTypeInfo`

Available driver type and its supported browsers.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Driver type identifier (e.g. 'selenium', 'playwright') |
| `browsers` | `List[str]` |  | List of supported browser names |

## Class `PlanCreateRequest`

Request body for POST /api/v1/scraping/plans (create a new plan via LLM).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  | Target URL for the scraping plan |
| `objective` | `str` |  | What data to extract from the page |
| `hints` | `Optional[Dict[str, Any]]` | `None` | Optional hints for the LLM plan generator (e.g. pagination, auth) |
| `force_regenerate` | `bool` | `False` | Force plan regeneration even if a cached plan exists |
| `save` | `bool` | `False` | Persist the generated plan to disk immediately |

## Class `PlanSaveRequest`

Request body for PUT /api/v1/scraping/plans/{name} (save/update a plan).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `plan` | `Dict[str, Any]` |  | Full plan data to save |
| `overwrite` | `bool` | `False` | Overwrite existing plan with same fingerprint |

## Class `ScrapeRequest`

Request body for POST /api/v1/scraping/scrape.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  | URL to scrape |
| `plan_name` | `Optional[str]` | `None` | Name of a saved plan to use |
| `plan` | `Optional[Dict[str, Any]]` | `None` | Inline plan definition (overrides plan_name) |
| `objective` | `Optional[str]` | `None` | Objective for auto-generating a plan if no plan is provided |
| `steps` | `Optional[List[Dict[str, Any]]]` | `None` | Raw action steps for ad-hoc execution (bypasses plan resolution) |
| `selectors` | `Optional[List[Dict[str, Any]]]` | `None` | CSS/XPath selectors to apply after step execution |
| `save_plan` | `bool` | `False` | Save the resolved plan after successful execution |
| `browser_config_override` | `Optional[Dict[str, Any]]` | `None` | Override default DriverConfig settings for this request |

## Class `StrategyInfo`

Crawl strategy description for the UI.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Strategy identifier (e.g. 'bfs', 'dfs') |
| `description` | `str` | `''` | Human-readable description |
