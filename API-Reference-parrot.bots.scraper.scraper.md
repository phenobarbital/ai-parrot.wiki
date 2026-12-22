# parrot.bots.scraper.scraper

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/scraper/scraper.py)

ScrapingAgent for AI-Parrot
LLM-powered agent that makes intelligent decisions about web scraping
Updated to better integrate with current WebScrapingTool architecture

## Alias `AMAZON_TEMPLATE`

Re-exported from [`parrot.bots.scraper.templates.AMAZON_TEMPLATE`](API-Reference-parrot.bots.scraper.templates).

## Alias `BESTBUY_TEMPLATE`

Re-exported from [`parrot.bots.scraper.templates.BESTBUY_TEMPLATE`](API-Reference-parrot.bots.scraper.templates).

## Alias `BaseBot`

Re-exported from [`parrot.bots.base.BaseBot`](API-Reference-parrot.bots.base).

## Alias `Document`

Re-exported from [`parrot.stores.models.Document`](API-Reference-parrot.stores.models).

## Alias `EBAY_TEMPLATE`

Re-exported from [`parrot.bots.scraper.templates.EBAY_TEMPLATE`](API-Reference-parrot.bots.scraper.templates).

## Class `ScrapingAgent`

Intelligent web scraping agent that uses LLM to:
- Analyze web pages and determine optimal scraping strategies
- Generate navigation steps based on page structure
- Adapt selectors based on content analysis
- Handle dynamic content and authentication flows
- Recommend optimal browser configurations

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `'WebScrapingAgent'` |  |
| `browser` | `Literal['chrome', 'firefox', 'edge', 'safari', 'undetected']` | `'chrome'` |  |
| `driver_type` | `Literal['selenium', 'playwright']` | `'selenium'` |  |
| `headless` | `bool` | `True` |  |
| `mobile` | `bool` | `False` |  |
| `mobile_device` | `Optional[str]` | `None` |  |
| `auto_install` | `bool` | `True` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `scraping_history` | `List[Dict[str, Any]]` |  |
| `site_knowledge` | `Dict[str, Dict[str, Any]]` |  |

### Method `ScrapingAgent.analyze_scraping_request`

Analyze a scraping request and generate an execution plan with browser recommendations

`analyze_scraping_request(request: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `Dict[str, Any]` |  | Dictionary containing: - target_url: URL to scrape - objective: What data to extract - authentication: Login details if needed - constraints: Rate limiting, ethical guidelines - preferred_browser: Optional browser preference - use_template: Whether to use site-specific templates (default: True) |

Returns: `Dict[str, Any]` — Dictionary with execution plan including steps, selectors, and browser config

### Method `ScrapingAgent.add_scraping_template`

Add or update a scraping template for a specific domain

`add_scraping_template(domain: str, template: Dict[str, Any])`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `domain` | `str` |  |  |
| `template` | `Dict[str, Any]` |  |  |

### Method `ScrapingAgent.execute_intelligent_scraping`

Execute intelligent scraping with LLM-driven adaptations and browser optimization

`execute_intelligent_scraping(request: Dict[str, Any], adaptive_config: bool = True) -> List[ScrapingResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `Dict[str, Any]` |  | Scraping request dictionary |
| `adaptive_config` | `bool` | `True` | Whether to adapt browser configuration based on LLM recommendations |

Returns: `List[ScrapingResult]` — List of ScrapingResult objects

### Method `ScrapingAgent.recommend_browser_for_site`

Analyze a site and recommend optimal browser configuration

`recommend_browser_for_site(url: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |

Returns: `Dict[str, Any]`

### Method `ScrapingAgent.get_site_recommendations`

Get comprehensive recommendations for scraping a specific site

`get_site_recommendations(url: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |

Returns: `Dict[str, Any]`

### Method `ScrapingAgent.cleanup`

Clean up resources

`cleanup()`

### Method `ScrapingAgent.get_available_templates`

Get list of available scraping templates

`get_available_templates() -> Dict[str, str]`

Returns: `Dict[str, str]`

### Method `ScrapingAgent.get_template_for_url`

Get the best matching template for a given URL

`get_template_for_url(url: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |

Returns: `Optional[Dict[str, Any]]`

### Method `ScrapingAgent.extract_documents`

High-level entry point: scrape + extract + recall + return Documents.

Orchestrates the intelligent scraping pipeline:
1. Plan Resolution — check registry/pre-built cache
2. Navigate & Download — scrape the target URL
3. LLM Recon — generate ExtractionPlan if none available
4. Mechanical Extraction — apply CSS selectors
5. LLM Recall — enrich entities with rag_text and gap-filling
6. Document Assembly — convert entities to Documents

`extract_documents(url: str, objective: str, extraction_plan: Optional[Any] = None, scraping_plan: Optional[Any] = None, save_plan: bool = True, crawl: bool = False, depth: int = 0, max_pages: int = 10, follow_pattern: Optional[str] = None) -> List[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  | Target URL to scrape. |
| `objective` | `str` |  | Natural language description of what to extract. |
| `extraction_plan` | `Optional[Any]` | `None` | Optional pre-built ExtractionPlan (skips recon if provided). |
| `scraping_plan` | `Optional[Any]` | `None` | Optional ScrapingPlan for navigation. |
| `save_plan` | `bool` | `True` | Whether to save successful ExtractionPlans to registry. |
| `crawl` | `bool` | `False` | Whether to crawl multiple pages. |
| `depth` | `int` | `0` | Crawl depth (only used if crawl=True). |
| `max_pages` | `int` | `10` | Maximum pages to crawl (only used if crawl=True). |
| `follow_pattern` | `Optional[str]` | `None` | URL pattern filter for crawling. |

Returns: `List[Any]` — List of Documents with entity-level granularity.

Raises:

- `RuntimeError` — If intelligent scraping components are not available.

## Alias `ScrapingPlanSchema`

Re-exported from [`parrot.bots.scraper.models.ScrapingPlanSchema`](API-Reference-parrot.bots.scraper.models).
