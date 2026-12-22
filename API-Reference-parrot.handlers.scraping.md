# parrot.handlers.scraping

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/handlers/scraping/__init__.py)

Scraping HTTP handlers for exposing WebScrapingToolkit over REST API.

## Alias `ActionInfo`

Re-exported from [`parrot.handlers.scraping.models.ActionInfo`](API-Reference-parrot.handlers.scraping.models).

## Alias `CrawlRequest`

Re-exported from [`parrot.handlers.scraping.models.CrawlRequest`](API-Reference-parrot.handlers.scraping.models).

## Alias `DriverTypeInfo`

Re-exported from [`parrot.handlers.scraping.models.DriverTypeInfo`](API-Reference-parrot.handlers.scraping.models).

## Alias `PlanCreateRequest`

Re-exported from [`parrot.handlers.scraping.models.PlanCreateRequest`](API-Reference-parrot.handlers.scraping.models).

## Alias `PlanSaveRequest`

Re-exported from [`parrot.handlers.scraping.models.PlanSaveRequest`](API-Reference-parrot.handlers.scraping.models).

## Alias `ScrapeRequest`

Re-exported from [`parrot.handlers.scraping.models.ScrapeRequest`](API-Reference-parrot.handlers.scraping.models).

## Alias `ScrapingHandler`

Re-exported from [`parrot.handlers.scraping.handler.ScrapingHandler`](API-Reference-parrot.handlers.scraping.handler).

## Alias `ScrapingInfoHandler`

Re-exported from [`parrot.handlers.scraping.info.ScrapingInfoHandler`](API-Reference-parrot.handlers.scraping.info).

## Alias `StrategyInfo`

Re-exported from [`parrot.handlers.scraping.models.StrategyInfo`](API-Reference-parrot.handlers.scraping.models).

## Function `setup_scraping_routes`

Register all scraping handler routes on the aiohttp application.

This is the single entry point for integrating scraping endpoints
into an aiohttp app. It registers:
- ScrapingHandler class-based view routes (plan CRUD, scrape, crawl, jobs)
- ScrapingInfoHandler method-based routes (actions, drivers, config, strategies)
- Startup/cleanup signals for toolkit and job manager lifecycle

`setup_scraping_routes(app: web.Application) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | The aiohttp web application. |
