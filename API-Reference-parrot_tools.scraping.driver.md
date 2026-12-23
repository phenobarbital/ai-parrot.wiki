# parrot_tools.scraping.driver

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-tools/src/parrot_tools/scraping/driver.py)

Enhanced Selenium Setup for WebScrapingTool
Extracted and adapted from SeleniumService class

## Alias `CHROME_OPTIONS`

Re-exported from [`parrot_tools.scraping.options.CHROME_OPTIONS`](API-Reference-parrot_tools.scraping.options).

## Alias `FIREFOX_OPTIONS`

Re-exported from [`parrot_tools.scraping.options.FIREFOX_OPTIONS`](API-Reference-parrot_tools.scraping.options).

## Alias `MOBILE_DEVICES`

Re-exported from [`parrot_tools.scraping.options.MOBILE_DEVICES`](API-Reference-parrot_tools.scraping.options).

## Alias `MOBILE_USER_AGENTS`

Re-exported from [`parrot_tools.scraping.options.MOBILE_USER_AGENTS`](API-Reference-parrot_tools.scraping.options).

## Class `SeleniumSetup`

Selenium Setup Configuration.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `browser` | `Literal['chrome', 'firefox', 'edge', 'safari', 'undetected']` | `'chrome'` | Browser type to use |
| `headless` | `bool` | `True` | Run in headless mode |
| `mobile` | `bool` | `False` | Enable mobile emulation (Chrome only) |
| `mobile_device` | `Optional[str]` | `None` | Specific mobile device to emulate |
| `browser_binary` | `Optional[str]` | `None` | Path to browser executable |
| `driver_binary` | `Optional[str]` | `None` | Path to driver executable |
| `auto_install` | `bool` | `True` | Auto-install driver if not found |
| `cache_valid_range` | `int` | `7` | Driver cache validity in days |
| `user_data_dir` | `Optional[str]` | `None` | Custom user data directory |
| `profile_directory` | `Optional[str]` | `None` | Profile folder inside user_data_dir (Chrome: "Default", "Profile 1", ...) |
| `enable_logging` | `bool` | `True` | Enable detailed logging |
| `timeout` | `int` | `10` |  |
| `detach` | `bool` | `False` |  |
| `debugger_address` | `Optional[str]` | `None` |  |
| `**kwargs` |  | `{}` |  |

### Method `SeleniumSetup.get_driver`

Get configured WebDriver instance.

`get_driver()`

## Attribute `UNDETECTED_CHROME_AVAILABLE`

## Alias `UNDETECTED_OPTIONS`

Re-exported from [`parrot_tools.scraping.options.UNDETECTED_OPTIONS`](API-Reference-parrot_tools.scraping.options).

## Alias `USER_AGENTS`

Re-exported from [`parrot_tools.scraping.options.USER_AGENTS`](API-Reference-parrot_tools.scraping.options).
