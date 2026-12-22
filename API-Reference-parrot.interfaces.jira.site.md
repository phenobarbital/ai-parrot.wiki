# parrot.interfaces.jira.site

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/interfaces/jira/site.py)

Human-facing Jira site URL resolution.

API calls may go through the Atlassian gateway
(``https://api.atlassian.com/ex/jira/<cloud_id>``): service-account scoped
tokens and OAuth 2.0 (3LO) only authenticate there. Browser links must
still point at the site (``https://<tenant>.atlassian.net/browse/KEY``),
because ``/browse/`` on the gateway does not open in a browser.

## Class `SiteUrlResolver`

Resolve and cache the browser-facing site URL for a Jira client.

Resolution order:

1. an explicit site URL (constructor argument / ``JIRA_SITE_URL``);
2. the API base itself when it is not a gateway URL;
3. ``serverInfo.baseUrl`` read through the client, cached per API base;
4. the API base as a last resort (a gateway link beats no link).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `explicit` | `str \| None` | `None` |  |

### Method `SiteUrlResolver.resolve`

Return the site URL for ``api_base`` (``""`` when unknown).

`resolve(client: Any, api_base: str | None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `Any` |  |  |
| `api_base` | `str \| None` |  |  |

Returns: `str`

### Method `SiteUrlResolver.browse_url`

``<site>/browse/<key>``, or ``""`` when either part is missing.

`browse_url(site_url: str, key: str | None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `site_url` | `str` |  |  |
| `key` | `str \| None` |  |  |

Returns: `str`

## Function `fetch_site_url`

Read the site base URL from Jira's ``serverInfo`` (blocking call).

`fetch_site_url(client: Any) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `Any` |  | A ``jira.JIRA`` client, typically pointed at the gateway. |

Returns: `str | None` — The site URL without a trailing slash (e.g. ``https://acme.atlassian.net``), or ``None`` when it cannot be read.

## Function `is_gateway_url`

Return True when ``url`` is an Atlassian API gateway base URL.

`is_gateway_url(url: str | None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str \| None` |  |  |

Returns: `bool`

## Attribute `logger`
