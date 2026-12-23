# parrot.handlers.scraping.handler

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/handlers/scraping/handler.py)

ScrapingHandler — Class-based HTTP view for plan CRUD and scrape/crawl execution.

Exposes the WebScrapingToolkit API over HTTP at /api/v1/scraping/.
Manages its own WebScrapingToolkit instance, JobManager for async execution,
and integrates with a BasicAgent for LLM-powered plan generation.

## Alias `CrawlRequest`

Re-exported from [`parrot.handlers.scraping.models.CrawlRequest`](API-Reference-parrot.handlers.scraping.models).

## Alias `JobManager`

Re-exported from [`parrot.handlers.jobs.job.JobManager`](API-Reference-parrot.handlers.jobs.job).

## Alias `PlanCreateRequest`

Re-exported from [`parrot.handlers.scraping.models.PlanCreateRequest`](API-Reference-parrot.handlers.scraping.models).

## Alias `PlanSaveRequest`

Re-exported from [`parrot.handlers.scraping.models.PlanSaveRequest`](API-Reference-parrot.handlers.scraping.models).

## Alias `ScrapeRequest`

Re-exported from [`parrot.handlers.scraping.models.ScrapeRequest`](API-Reference-parrot.handlers.scraping.models).

## Class `ScrapingHandler`

Class-based HTTP view for /api/v1/scraping/.

Handles plan CRUD (create via LLM, list, load, save, delete) and
scrape/crawl execution via JobManager for async processing.

### Method `ScrapingHandler.post_init`

Post-initialization hook called by BaseView.

`post_init(*args, **kwargs)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

### Method `ScrapingHandler.get`

Handle GET requests.

GET /plans           — list all plans (optional: ?domain_filter=&tag_filter=)
GET /plans/{name}    — load a specific plan by name

`get() -> web.Response`

Returns: `web.Response`

### Method `ScrapingHandler.post`

Handle POST requests.

POST /plans   — create a plan via LLM
POST /scrape  — submit a scraping job
POST /crawl   — submit a crawl job

`post() -> web.Response`

Returns: `web.Response`

### Method `ScrapingHandler.put`

PUT /plans/{name} — save or update a plan.

`put() -> web.Response`

Returns: `web.Response`

### Method `ScrapingHandler.patch`

PATCH /{job_id} — check job status and retrieve results.
PATCH /plans/{name} — partial plan update (reserved).

`patch() -> web.Response`

Returns: `web.Response`

### Method `ScrapingHandler.delete`

DELETE /plans/{name} — delete a plan by name.

`delete() -> web.Response`

Returns: `web.Response`

### Method `ScrapingHandler.setup`

Register routes and lifecycle signals on the aiohttp application.

`setup(app: web.Application) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | The aiohttp web application. |

## Alias `WebScrapingToolkit`

Re-exported from `parrot.tools.scraping.WebScrapingToolkit`.
