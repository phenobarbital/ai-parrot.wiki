# parrot_tools.scraping.tool

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/scraping/tool.py)

WebScrapingTool for AI-Parrot
Combines Selenium/Playwright automation with LLM-directed scraping

## Alias `AbstractTool`

Re-exported from `parrot_tools.abstract.AbstractTool`.

## Alias `Authenticate`

Re-exported from [`parrot_tools.scraping.models.Authenticate`](API-Reference-parrot_tools.scraping.models).

## Alias `AwaitBrowserEvent`

Re-exported from [`parrot_tools.scraping.models.AwaitBrowserEvent`](API-Reference-parrot_tools.scraping.models).

## Alias `AwaitHuman`

Re-exported from [`parrot_tools.scraping.models.AwaitHuman`](API-Reference-parrot_tools.scraping.models).

## Alias `AwaitKeyPress`

Re-exported from [`parrot_tools.scraping.models.AwaitKeyPress`](API-Reference-parrot_tools.scraping.models).

## Alias `BFSStrategy`

Re-exported from [`parrot_tools.scraping.crawl_strategy.BFSStrategy`](API-Reference-parrot_tools.scraping.crawl_strategy).

## Alias `Back`

Re-exported from [`parrot_tools.scraping.models.Back`](API-Reference-parrot_tools.scraping.models).

## Alias `Click`

Re-exported from [`parrot_tools.scraping.models.Click`](API-Reference-parrot_tools.scraping.models).

## Alias `Conditional`

Re-exported from [`parrot_tools.scraping.models.Conditional`](API-Reference-parrot_tools.scraping.models).

## Alias `CrawlEngine`

Re-exported from [`parrot_tools.scraping.crawler.CrawlEngine`](API-Reference-parrot_tools.scraping.crawler).

## Alias `CrawlResult`

Re-exported from [`parrot_tools.scraping.crawl_graph.CrawlResult`](API-Reference-parrot_tools.scraping.crawl_graph).

## Alias `CrawlStrategy`

Re-exported from [`parrot_tools.scraping.crawl_strategy.CrawlStrategy`](API-Reference-parrot_tools.scraping.crawl_strategy).

## Alias `DriverFactory`

Re-exported from [`parrot_tools.scraping.driver_factory.DriverFactory`](API-Reference-parrot_tools.scraping.driver_factory).

## Alias `Evaluate`

Re-exported from [`parrot_tools.scraping.models.Evaluate`](API-Reference-parrot_tools.scraping.models).

## Alias `Fill`

Re-exported from [`parrot_tools.scraping.models.Fill`](API-Reference-parrot_tools.scraping.models).

## Alias `GetCookies`

Re-exported from [`parrot_tools.scraping.models.GetCookies`](API-Reference-parrot_tools.scraping.models).

## Alias `GetHTML`

Re-exported from [`parrot_tools.scraping.models.GetHTML`](API-Reference-parrot_tools.scraping.models).

## Alias `GetText`

Re-exported from [`parrot_tools.scraping.models.GetText`](API-Reference-parrot_tools.scraping.models).

## Alias `Loop`

Re-exported from [`parrot_tools.scraping.models.Loop`](API-Reference-parrot_tools.scraping.models).

## Alias `Navigate`

Re-exported from [`parrot_tools.scraping.models.Navigate`](API-Reference-parrot_tools.scraping.models).

## Attribute `PLAYWRIGHT_AVAILABLE`

## Alias `PlanRegistry`

Re-exported from [`parrot_tools.scraping.registry.PlanRegistry`](API-Reference-parrot_tools.scraping.registry).

## Alias `PressKey`

Re-exported from [`parrot_tools.scraping.models.PressKey`](API-Reference-parrot_tools.scraping.models).

## Alias `Refresh`

Re-exported from [`parrot_tools.scraping.models.Refresh`](API-Reference-parrot_tools.scraping.models).

## Alias `ScrapingPlan`

Re-exported from [`parrot_tools.scraping.plan.ScrapingPlan`](API-Reference-parrot_tools.scraping.plan).

## Alias `ScrapingResult`

Re-exported from [`parrot_tools.scraping.models.ScrapingResult`](API-Reference-parrot_tools.scraping.models).

## Alias `ScrapingSelector`

Re-exported from [`parrot_tools.scraping.models.ScrapingSelector`](API-Reference-parrot_tools.scraping.models).

## Alias `ScrapingStep`

Re-exported from [`parrot_tools.scraping.models.ScrapingStep`](API-Reference-parrot_tools.scraping.models).

## Alias `Screenshot`

Re-exported from [`parrot_tools.scraping.models.Screenshot`](API-Reference-parrot_tools.scraping.models).

## Alias `Scroll`

Re-exported from [`parrot_tools.scraping.models.Scroll`](API-Reference-parrot_tools.scraping.models).

## Alias `Select`

Re-exported from [`parrot_tools.scraping.models.Select`](API-Reference-parrot_tools.scraping.models).

## Alias `SeleniumSetup`

Re-exported from [`parrot_tools.scraping.driver.SeleniumSetup`](API-Reference-parrot_tools.scraping.driver).

## Alias `SetCookies`

Re-exported from [`parrot_tools.scraping.models.SetCookies`](API-Reference-parrot_tools.scraping.models).

## Alias `UploadFile`

Re-exported from [`parrot_tools.scraping.models.UploadFile`](API-Reference-parrot_tools.scraping.models).

## Alias `Wait`

Re-exported from [`parrot_tools.scraping.models.Wait`](API-Reference-parrot_tools.scraping.models).

## Alias `WaitForDownload`

Re-exported from [`parrot_tools.scraping.models.WaitForDownload`](API-Reference-parrot_tools.scraping.models).

## Class `WebScrapingTool`

Advanced web scraping tool with LLM integration support.

Features:
- Support for both Selenium and Playwright
- Step-by-step navigation instructions
- Flexible content extraction
- Intermediate result storage
- Error handling and retry logic

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `browser` | `Literal['chrome', 'firefox', 'edge', 'safari', 'undetected']` | `'chrome'` |  |
| `driver_type` | `Literal['selenium', 'playwright', 'obscura']` | `'selenium'` |  |
| `full_page` | `bool` | `False` |  |
| `headless` | `bool` | `True` |  |
| `mobile` | `bool` | `False` |  |
| `mobile_device` | `Optional[str]` | `None` |  |
| `browser_binary` | `Optional[str]` | `None` |  |
| `driver_binary` | `Optional[str]` | `None` |  |
| `auto_install` | `bool` | `True` |  |
| `plans_dir` | `Optional[Path]` | `None` |  |
| `driver_config` | `Optional[Dict[str, Any]]` | `None` |  |
| `confine_paths` | `bool` | `False` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `results` | `List[ScrapingResult]` |  |
| `overlay_housekeeping` | `bool` |  |
| `extracted_cookies` | `Dict[str, str]` |  |
| `extracted_headers` | `Dict[str, str]` |  |
| `extracted_authorization` | `str` |  |
| `files_root` | `Path` | Where the actions of a confined tool may read and write files: ``<plans_dir>/files`` (PA-14). |

### Method `WebScrapingTool.initialize_driver`

Initialize the web driver based on configuration.

Uses the ``AbstractDriver`` created by ``DriverFactory`` at
construction time.  After starting, raw driver handles are
extracted for backward compatibility with existing Selenium/
Playwright-specific code paths.

`initialize_driver(config_overrides: Optional[Dict[str, Any]] = None)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config_overrides` | `Optional[Dict[str, Any]]` | `None` |  |

### Method `WebScrapingTool.execute_scraping_workflow`

Execute a complete scraping workflow

`execute_scraping_workflow(steps: List[ScrapingStep], selectors: Optional[List[ScrapingSelector]] = None, base_url: str = '') -> List[ScrapingResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `steps` | `List[ScrapingStep]` |  | List of navigation/interaction steps |
| `selectors` | `Optional[List[ScrapingSelector]]` | `None` | List of content selectors to extract |
| `base_url` | `str` | `''` | Base URL for relative links |

Returns: `List[ScrapingResult]` — List of ScrapingResult objects

### Method `WebScrapingTool.js_click`

`js_click(driver, element)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `driver` |  |  |  |
| `element` |  |  |  |

### Method `WebScrapingTool.crawl`

Multi-page crawl starting from *start_url*.

Instantiates a :class:`CrawlEngine` whose ``scrape_fn`` navigates the
already-initialised browser to each URL, extracts the full-page
content, and returns a :class:`ScrapingResult`.

`crawl(start_url: str, plan: Optional[ScrapingPlan] = None, depth: int = 1, max_pages: Optional[int] = None, strategy: Optional[CrawlStrategy] = None, concurrency: int = 1, browser_config: Optional[Dict[str, Any]] = None) -> CrawlResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `start_url` | `str` |  | Seed URL. |
| `plan` | `Optional[ScrapingPlan]` | `None` | Optional scraping plan whose ``follow_selector`` and ``follow_pattern`` are forwarded to the engine. |
| `depth` | `int` | `1` | Maximum crawl depth (0 = only *start_url*). |
| `max_pages` | `Optional[int]` | `None` | Hard cap on total pages scraped. |
| `strategy` | `Optional[CrawlStrategy]` | `None` | Traversal strategy; defaults to BFS. |
| `concurrency` | `int` | `1` | Number of concurrent page scrapes (1 is safe for Selenium). |
| `browser_config` | `Optional[Dict[str, Any]]` | `None` | Optional browser configuration overrides. |

Returns: `CrawlResult` — class:`CrawlResult` summarising the crawl session.

### Method `WebScrapingTool.cleanup`

Clean up resources.

`cleanup()`

### Method `WebScrapingTool.get_schema`

Define the tool schema for LLM interaction.
Provides comprehensive documentation of all available actions and their parameters.

`get_schema() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

## Class `WebScrapingToolArgs`

Arguments schema for WebScrapingTool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `operation` | `Literal['define_plan', 'scrape']` | `'scrape'` | Operation mode: 'define_plan' returns the proposed steps/selectors for review without executing, 'scrape' executes the actual scraping |
| `steps` | `List[Dict[str, Any]]` |  | List of navigation and interaction steps. Each step should have 'action' and 'description' |
| `selectors` | `Optional[List[Dict[str, Any]]]` | `None` | Content selectors for extraction. Each selector should have 'name', 'selector', and optional 'extract_type', 'multiple' |
| `base_url` | `Optional[str]` | `''` | Base URL for relative links |
| `browser_config` | `Optional[Dict[str, Any]]` | `None` | Any Selenium configuration overrides (e.g., headless, mobile, browser type) |
| `full_page` | `bool` | `False` | Whether to capture full page content |
| `headless` | `bool` | `True` | Whether to run the browser in headless mode |

## Alias `check_navigation`

Re-exported from [`parrot_tools.scraping.confine.check_navigation`](API-Reference-parrot_tools.scraping.confine).

## Alias `confine_to_files_root`

Re-exported from [`parrot_tools.scraping.confine.confine_to_files_root`](API-Reference-parrot_tools.scraping.confine).

## Alias `confined_file`

Re-exported from [`parrot_tools.scraping.confine.confined_file`](API-Reference-parrot_tools.scraping.confine).

## Alias `exec_authenticate`

Re-exported from [`parrot_tools.scraping.session_actions.exec_authenticate`](API-Reference-parrot_tools.scraping.session_actions).

## Alias `exec_await_browser_event`

Re-exported from [`parrot_tools.scraping.session_actions.exec_await_browser_event`](API-Reference-parrot_tools.scraping.session_actions).

## Alias `exec_await_human`

Re-exported from [`parrot_tools.scraping.session_actions.exec_await_human`](API-Reference-parrot_tools.scraping.session_actions).

## Alias `exec_await_keypress`

Re-exported from [`parrot_tools.scraping.session_actions.exec_await_keypress`](API-Reference-parrot_tools.scraping.session_actions).

## Alias `exec_conditional`

Re-exported from [`parrot_tools.scraping.advanced_actions.exec_conditional`](API-Reference-parrot_tools.scraping.advanced_actions).

## Alias `exec_get_cookies`

Re-exported from [`parrot_tools.scraping.session_actions.exec_get_cookies`](API-Reference-parrot_tools.scraping.session_actions).

## Alias `exec_loop`

Re-exported from [`parrot_tools.scraping.advanced_actions.exec_loop`](API-Reference-parrot_tools.scraping.advanced_actions).

## Alias `exec_set_cookies`

Re-exported from [`parrot_tools.scraping.session_actions.exec_set_cookies`](API-Reference-parrot_tools.scraping.session_actions).

## Alias `exec_upload_file`

Re-exported from [`parrot_tools.scraping.session_actions.exec_upload_file`](API-Reference-parrot_tools.scraping.session_actions).

## Alias `exec_wait_for_download`

Re-exported from [`parrot_tools.scraping.session_actions.exec_wait_for_download`](API-Reference-parrot_tools.scraping.session_actions).

## Alias `load_plan_from_disk`

Re-exported from [`parrot_tools.scraping.plan_io.load_plan_from_disk`](API-Reference-parrot_tools.scraping.plan_io).

## Alias `save_plan_to_disk`

Re-exported from [`parrot_tools.scraping.plan_io.save_plan_to_disk`](API-Reference-parrot_tools.scraping.plan_io).

## Alias `substitute_template_vars`

Re-exported from [`parrot_tools.scraping.advanced_actions.substitute_template_vars`](API-Reference-parrot_tools.scraping.advanced_actions).
