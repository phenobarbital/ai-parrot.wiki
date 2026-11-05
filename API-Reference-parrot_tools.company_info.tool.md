# parrot_tools.company_info.tool

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/company_info/tool.py)

CompanyInfoToolkit - Unified toolkit for scraping company information from multiple sources.

This toolkit extends AbstractToolkit and provides methods to scrape company data from:
- explorium.ai
- leadiq.com
- rocketreach.co
- siccode.com
- zoominfo.com

Each public async method becomes a tool that:
1. Searches for the company (DDG-first, Google CSE fallback; see
   `_search_company_url`)
2. Fetches the first validated result via the Playwright driver stack
   (`driver_context` + `DriverConfig(driver_type="playwright")`)
3. Parses the page with BeautifulSoup
4. Extracts company information
5. Returns structured data (CompanyInfo model or JSON)

## Alias `AbstractToolkit`

Re-exported from [`parrot_tools.toolkit.AbstractToolkit`](ref:parrot_tools.toolkit).

## Attribute `COMPANY_SOURCES`

Type: `Dict[str, SourceConfig]`

## Class `CompanyInfo`

Structured output model for company information.
Homogenized across all scraping platforms.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `search_term` | `Optional[str]` |  | Search term used |
| `search_url` | `Optional[str]` |  | URL of the scraped page |
| `source_platform` | `Optional[str]` |  | Source platform (e.g., zoominfo, leadiq) |
| `scrape_status` | `str` |  | Status: pending, success, no_data, error |
| `company_name` | `Optional[str]` |  | Company name |
| `logo_url` | `Optional[str]` |  | Company logo URL |
| `company_description` | `Optional[str]` |  | Company description |
| `headquarters` | `Optional[str]` |  | Headquarters address |
| `address` | `Optional[str]` |  | Street address |
| `city` | `Optional[str]` |  | City |
| `state` | `Optional[str]` |  | State/Province |
| `zip_code` | `Optional[str]` |  | ZIP/Postal code |
| `country` | `Optional[str]` |  | Country |
| `metro_area` | `Optional[str]` |  | Metro area |
| `phone_number` | `Optional[str]` |  | Phone number |
| `website` | `Optional[str]` |  | Company website |
| `industry` | `Optional[Union[str, List[str]]]` |  | Industry |
| `industry_category` | `Optional[str]` |  | Industry category |
| `category` | `Optional[str]` |  | Business category |
| `keywords` | `Optional[List[str]]` |  | Business keywords |
| `naics_code` | `Optional[str]` |  | NAICS code(s) |
| `sic_code` | `Optional[str]` |  | SIC code(s) |
| `stock_symbol` | `Optional[str]` |  | Stock ticker symbol |
| `revenue_range` | `Optional[str]` |  | Revenue range |
| `employee_count` | `Optional[str]` |  | Number of employees |
| `number_employees` | `Optional[str]` |  | Employee count description |
| `company_size` | `Optional[str]` |  | Company size category |
| `founded` | `Optional[str]` |  | Year founded |
| `funding` | `Optional[str]` |  | Funding information |
| `years_in_business` | `Optional[str]` |  | Years in business |
| `executives` | `Optional[List[Dict[str, str]]]` |  | Executive team |
| `similar_companies` | `Optional[Union[str, List[Dict]]]` |  | Similar companies |
| `social_media` | `Optional[Dict[str, str]]` |  | Social media links |
| `timestamp` | `Optional[str]` |  | Scrape timestamp |
| `error_message` | `Optional[str]` |  | Error message if any |

### Method `CompanyInfo.to_json`

Convert to JSON string.

`to_json(**kwargs) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

Returns: `str`

### Method `CompanyInfo.from_dict`

Create from dictionary.

`from_dict(data: Dict[str, Any]) -> 'CompanyInfo'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `'CompanyInfo'`

## Class `CompanyInfoToolkit`

Toolkit for scraping company information from multiple platforms.

Each public async method is automatically converted to a tool by AbstractToolkit.
Methods perform:
1. Google site search for company
2. Selenium page fetch
3. BeautifulSoup parsing
4. Structured data extraction

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `google_api_key` | `Optional[str]` | `None` | Google Custom Search API key |
| `google_cse_id` | `Optional[str]` | `None` | Google Custom Search Engine ID |
| `browser` | `str` | `'chrome'` | Browser type ('chrome', 'firefox', 'edge', 'safari', 'undetected', 'webkit'). Mapped onto `DriverConfig.browser` for the Playwright fetch layer ('undetected' has no Playwright equivalent; see `use_undetected`). |
| `headless` | `bool` | `True` | Run browser in headless mode. Mapped onto `DriverConfig.headless`. |
| `timeout` | `int` | `30` | Default timeout for page loads (seconds). Mapped onto `DriverConfig.default_timeout`. |
| `auto_install` | `bool` | `True` | Auto-install webdriver if not found. Mapped onto `DriverConfig.auto_install`. |
| `mobile` | `bool` | `False` | Enable mobile emulation. Mapped onto `DriverConfig.mobile`. |
| `mobile_device` | `Optional[str]` | `None` | Specific mobile device to emulate. Mapped onto `DriverConfig.mobile_device`. |
| `use_undetected` | `bool` | `False` | Deprecated. Legacy Selenium-only undetected-chromedriver flag, kept for back-compat; it has no effect on the Playwright fetch layer (logs a deprecation warning instead of being applied). |
| `custom_user_agent` | `Optional[str]` | `None` | Optional custom User-Agent string used for headless-hardening (e.g. ZoomInfo). Mapped onto `DriverConfig.custom_user_agent`. |
| `**kwargs` |  | `{}` | Additional arguments passed to `AbstractToolkit`. |

### Method `CompanyInfoToolkit.scrape_zoominfo`

Scrape company information from ZoomInfo.

`scrape_zoominfo(company_name: str, return_json: bool = False) -> Union[CompanyInfo, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `company_name` | `str` |  | Name of the company to search for |
| `return_json` | `bool` | `False` | If True, return JSON string instead of CompanyInfo object |

Returns: `Union[CompanyInfo, str]` — CompanyInfo object or JSON string with company data

### Method `CompanyInfoToolkit.scrape_explorium`

Scrape company information from Explorium.ai.

`scrape_explorium(company_name: str, return_json: bool = False) -> Union[CompanyInfo, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `company_name` | `str` |  | Name of the company to search for |
| `return_json` | `bool` | `False` | If True, return JSON string instead of CompanyInfo object |

Returns: `Union[CompanyInfo, str]` — CompanyInfo object or JSON string with company data

### Method `CompanyInfoToolkit.scrape_leadiq`

Scrape company information from LeadIQ.

`scrape_leadiq(company_name: str, return_json: bool = False) -> Union[CompanyInfo, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `company_name` | `str` |  | Name of the company to search for |
| `return_json` | `bool` | `False` | If True, return JSON string instead of CompanyInfo object |

Returns: `Union[CompanyInfo, str]` — CompanyInfo object or JSON string with company data

### Method `CompanyInfoToolkit.scrape_rocketreach`

Scrape company information from RocketReach.

`scrape_rocketreach(company_name: str, return_json: bool = False) -> Union[CompanyInfo, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `company_name` | `str` |  | Name of the company to search for |
| `return_json` | `bool` | `False` | If True, return JSON string instead of CompanyInfo object |

Returns: `Union[CompanyInfo, str]` — CompanyInfo object or JSON string with company data

### Method `CompanyInfoToolkit.scrape_siccode`

Scrape company information from SICCode.com.

`scrape_siccode(company_name: str, return_json: bool = False) -> Union[CompanyInfo, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `company_name` | `str` |  | Name of the company to search for |
| `return_json` | `bool` | `False` | If True, return JSON string instead of CompanyInfo object |

Returns: `Union[CompanyInfo, str]` — CompanyInfo object or JSON string with company data

### Method `CompanyInfoToolkit.scrape_visualvisitor`

Scrape company information from VisualVisitor.

`scrape_visualvisitor(company_name: str, return_json: bool = False) -> Union[CompanyInfo, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `company_name` | `str` |  | Name of the company to search for |
| `return_json` | `bool` | `False` | If True, return JSON string instead of CompanyInfo object |

Returns: `Union[CompanyInfo, str]` — CompanyInfo object or JSON string with company data

### Method `CompanyInfoToolkit.scrape_all_sources`

Scrape company information from ALL available sources.

This method runs all scraping tools in parallel and returns
aggregated results from all platforms.

`scrape_all_sources(company_name: str, return_json: bool = False) -> Union[List[CompanyInfo], str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `company_name` | `str` |  | Name of the company to search for |
| `return_json` | `bool` | `False` | If True, return JSON string instead of list of CompanyInfo objects |

Returns: `Union[List[CompanyInfo], str]` — List of CompanyInfo objects or JSON string with all results

### Method `CompanyInfoToolkit.research_company`

Research a company across sources, returning the first successful profile.

Tries each source in priority order (default: leadiq, rocketreach,
explorium, siccode, visualvisitor, zoominfo — cheap HTTP-friendly
sources first, browser-heavy ZoomInfo last) by calling the matching
`scrape_<source>` method, and returns the FIRST `CompanyInfo` whose
`scrape_status == "success"`. Later sources are never called once a
success is found. If every source fails, returns a `CompanyInfo`
with `scrape_status="no_data"` and an `error_message` summarizing
each source's failure. This method never raises into the agent loop.

`research_company(company_name: str, sources: Optional[List[str]] = None, return_json: bool = False) -> Union[CompanyInfo, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `company_name` | `str` |  | Name of the company to research. |
| `sources` | `Optional[List[str]]` | `None` | Optional subset/order of source names to try (must be a subset of leadiq, rocketreach, explorium, siccode, visualvisitor, zoominfo). `None` (default) uses the full priority order; an explicit empty list (`[]`) tries no sources and returns a `no_data` result immediately. |
| `return_json` | `bool` | `False` | If True, return a JSON string instead of a `CompanyInfo` object. |

Returns: `Union[CompanyInfo, str]` — CompanyInfo object (or JSON string) for the first successful source, or a `no_data`/`error` CompanyInfo if none succeeded.

## Class `CompanyInput`

Input model for company scraping tools.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `company_name` | `str` |  | Name of the company to search for |
| `return_json` | `bool` |  | If True, return JSON string instead of CompanyInfo object |

## Attribute `DEFAULT_SOURCE_PRIORITY`

Type: `List[str]`

## Alias `DriverConfig`

Re-exported from [`parrot_tools.scraping.toolkit_models.DriverConfig`](ref:parrot_tools.scraping.toolkit_models).

## Class `GoogleSearchResult`

Result from Google site search.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Search query used |
| `site` | `str` |  | Site searched |
| `url` | `Optional[str]` |  | First result URL |
| `title` | `Optional[str]` |  | Result title |
| `snippet` | `Optional[str]` |  | Result snippet |
| `total_results` | `int` |  | Total results found |

## Class `ResearchCompanyInput`

Input model for the `research_company` aggregate tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `company_name` | `str` |  | Name of the company to research |
| `sources` | `Optional[List[str]]` |  | Optional subset/order of source names to try (defaults to the full priority order: leadiq, rocketreach, explorium, siccode, visualvisitor, zoominfo) |
| `return_json` | `bool` |  | If True, return JSON string instead of CompanyInfo object |

## Class `SourceConfig`

Internal per-source search configuration.

NOT a tool schema — used by `_search_company_url`/`_validate_search_hit`
to know how to search and validate hits for a given source. Templates and
title keywords are ported from flowtask's `CompanyScraper` parsers.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Source identifier (e.g. 'leadiq') |
| `site` | `str` |  | Site domain to search within (e.g. 'leadiq.com') |
| `search_template` | `str` |  | DDG/Google search query template with a single '{}' placeholder for the (standardized) company name, e.g. 'site:leadiq.com {}' |
| `title_keywords` | `List[str]` |  | Title keywords used to locate/validate the company-name portion of a search-result title for this source |

## Alias `driver_context`

Re-exported from [`parrot_tools.scraping.driver_context.driver_context`](ref:parrot_tools.scraping.driver_context).

## Alias `tool_schema`

Re-exported from [`parrot_tools.decorators.tool_schema`](ref:parrot_tools.decorators).
