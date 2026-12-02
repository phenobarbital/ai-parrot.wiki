# parrot_tools.scraping.executor

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-tools/src/parrot_tools/scraping/executor.py)

Step Executor — standalone scraping plan execution.

Extracts the step-execution pipeline from ``WebScrapingTool._execute`` into a
reusable async function. Both ``WebScrapingToolkit.scrape()`` and ``CrawlEngine``
can share this execution logic without duplication.

All driver interactions use the ``AbstractDriver`` interface exclusively;
no Selenium-specific imports live in this module.

## Alias `AbstractDriver`

Re-exported from [`parrot_tools.scraping.drivers.abstract.AbstractDriver`](API-Reference-parrot_tools.scraping.drivers.abstract).

## Alias `CredentialResolverFn`

Re-exported from [`parrot_tools.scraping.session_actions.CredentialResolverFn`](API-Reference-parrot_tools.scraping.session_actions).

## Alias `DriverConfig`

Re-exported from [`parrot_tools.scraping.toolkit_models.DriverConfig`](API-Reference-parrot_tools.scraping.toolkit_models).

## Attribute `MAX_SCREENSHOT_BASE64_BYTES`

Maximum raw PNG bytes included as base64 in extracted data.

Type: `int`

## Alias `ScrapingPlan`

Re-exported from [`parrot_tools.scraping.plan.ScrapingPlan`](API-Reference-parrot_tools.scraping.plan).

## Alias `ScrapingResult`

Re-exported from [`parrot_tools.scraping.models.ScrapingResult`](API-Reference-parrot_tools.scraping.models).

## Alias `ScrapingSelector`

Re-exported from [`parrot_tools.scraping.models.ScrapingSelector`](API-Reference-parrot_tools.scraping.models).

## Alias `ScrapingStep`

Re-exported from [`parrot_tools.scraping.models.ScrapingStep`](API-Reference-parrot_tools.scraping.models).

## Alias `check_navigation`

Re-exported from [`parrot_tools.scraping.confine.check_navigation`](API-Reference-parrot_tools.scraping.confine).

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

## Function `execute_plan_steps`

Execute a scraping plan's steps against a browser driver.

Accepts either a full ``ScrapingPlan`` or a raw ``steps`` list for ad-hoc
usage.  Steps are executed sequentially; selectors are applied after all
steps complete.

`execute_plan_steps(driver: AbstractDriver, plan: Optional[ScrapingPlan] = None, steps: Optional[List[Dict[str, Any]]] = None, selectors: Optional[List[Dict[str, Any]]] = None, config: Optional[DriverConfig] = None, base_url: Optional[str] = None, credential_resolver: Optional[CredentialResolverFn] = None, channel: Optional['HumanChannel'] = None) -> ScrapingResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `driver` | `AbstractDriver` |  | Browser driver instance implementing ``AbstractDriver``. |
| `plan` | `Optional[ScrapingPlan]` | `None` | Full ``ScrapingPlan`` (takes priority if provided). |
| `steps` | `Optional[List[Dict[str, Any]]]` | `None` | Raw steps list for ad-hoc usage (used when *plan* is ``None``). |
| `selectors` | `Optional[List[Dict[str, Any]]]` | `None` | Content extraction selectors (used when *plan* is ``None``). |
| `config` | `Optional[DriverConfig]` | `None` | Driver configuration for delay/timeout settings. |
| `base_url` | `Optional[str]` | `None` | Fallback base URL for relative link resolution. |
| `credential_resolver` | `Optional[CredentialResolverFn]` | `None` | Optional resolver forwarded to every ``authenticate`` step's :func:`~.session_actions.exec_authenticate` (Decision D2/G3 — broker-backed credentials, never literal fields, when ``Authenticate.credential_provider`` is set). |
| `channel` | `Optional['HumanChannel']` | `None` | Optional :class:`HumanChannel` forwarded to every ``await_human`` step's :func:`~.session_actions.exec_await_human`, so a mid-plan pause actually reaches a person instead of silently defaulting to ``channel=None`` (fail-closed on ``condition_type="manual"``). |

Returns: `ScrapingResult` — ``ScrapingResult`` with extracted data and metadata.

## Attribute `logger`
