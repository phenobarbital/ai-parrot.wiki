# parrot.bots.scraper.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/bots/scraper/models.py)

## Class `BrowserConfigSchema`

Schema for browser configuration

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `browser` | `Literal['chrome', 'firefox', 'edge', 'safari', 'undetected']` | `'chrome'` | Browser to use |
| `headless` | `bool` | `True` | Run in headless mode |
| `mobile` | `bool` | `False` | Emulate mobile device |
| `mobile_device` | `Optional[str]` |  | Specific mobile device to emulate |

## Class `ScrapingPlanSchema`

Complete scraping plan with steps, selectors, and config

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `analysis` | `str` |  | Brief analysis of the scraping challenge and approach |
| `browser_config` | `BrowserConfigSchema` |  | Recommended browser configuration |
| `steps` | `List[ScrapingStepSchema]` |  | Ordered list of navigation/interaction steps |
| `selectors` | `List[ScrapingSelectorSchema]` |  | Content extraction selectors |
| `risks` | `List[str]` |  | Potential challenges and risks |
| `fallback_strategy` | `Optional[str]` |  | What to do if the plan fails |

## Class `ScrapingSelectorSchema`

Schema for content extraction selector

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Identifier for this selector |
| `selector` | `str` |  | CSS selector (e.g., '.product-title', '#price') |
| `selector_type` | `Literal['css', 'xpath']` | `'css'` | Type of selector |
| `extract_type` | `Literal['text', 'html', 'attribute']` | `'text'` | What to extract |
| `attribute` | `Optional[str]` |  | Attribute name if extract_type is 'attribute' |
| `multiple` | `bool` | `False` | Whether to extract multiple elements |

## Class `ScrapingStepSchema`

Schema for a single scraping step

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `action` | `Literal['navigate', 'click', 'fill', 'wait', 'scroll', 'authenticate', 'await_human', 'await_keypress', 'await_browser_event']` |  |  |
| `target` | `Optional[str]` |  | For navigate: full URL (e.g., 'https://example.com'). For click/fill/wait: CSS selector (e.g., '#search-box', '.button'). Must be a concrete selector or URL, not a description. When action is a await, target can be None. |
| `value` | `Optional[str]` |  | Value to fill (for 'fill' action only) |
| `wait_condition` | `Optional[str]` |  | Wait condition like 'visibility_of_element' or 'element_to_be_clickable' |
| `timeout` | `int` | `10` | Timeout in seconds |
| `description` | `str` |  | Human-readable description of what this step does |

### Method `ScrapingStepSchema.validate_target`

`validate_target(v: str, info) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` | `str` |  |  |
| `info` |  |  |  |

Returns: `str`
