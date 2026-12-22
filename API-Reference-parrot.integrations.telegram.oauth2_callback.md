# parrot.integrations.telegram.oauth2_callback

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-integrations/src/parrot/integrations/telegram/oauth2_callback.py)

OAuth2 callback endpoint for Telegram WebApp authentication.

Handles the OAuth2 provider redirect after user authentication.
Captures the authorization code and state, then returns an HTML page
that passes the data back to Telegram via WebApp.sendData().

## Alias `BROWSER_LOGIN_APP_KEY`

Re-exported from [`parrot.integrations.telegram.browser_login.BROWSER_LOGIN_APP_KEY`](API-Reference-parrot.integrations.telegram.browser_login).

## Alias `BrowserVerificationError`

Re-exported from [`parrot.integrations.telegram.browser_login.BrowserVerificationError`](API-Reference-parrot.integrations.telegram.browser_login).

## Alias `BrowserVerifierUnavailableError`

Re-exported from [`parrot.integrations.telegram.browser_login.BrowserVerifierUnavailableError`](API-Reference-parrot.integrations.telegram.browser_login).

## Alias `TELEGRAM_WRAPPERS_APP_KEY`

Re-exported from [`parrot.integrations.telegram.browser_login.TELEGRAM_WRAPPERS_APP_KEY`](API-Reference-parrot.integrations.telegram.browser_login).

## Alias `is_browser_state`

Re-exported from [`parrot.integrations.telegram.browser_login.is_browser_state`](API-Reference-parrot.integrations.telegram.browser_login).

## Attribute `logger`

## Function `oauth2_callback_handler`

Handle OAuth2 provider redirect with authorization code.

Extracts ``code`` and ``state`` from query parameters and returns
an HTML page that passes them back to Telegram via WebApp.sendData().
Browser-namespace states complete server-side; all other states retain the legacy page.

`oauth2_callback_handler(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  | The aiohttp request from the OAuth2 provider redirect. |

Returns: `web.Response` — HTML response with Telegram WebApp integration script.

## Alias `render_browser_confirmation`

Re-exported from [`parrot.integrations.telegram.browser_login.render_browser_confirmation`](API-Reference-parrot.integrations.telegram.browser_login).

## Alias `render_browser_error`

Re-exported from [`parrot.integrations.telegram.browser_login.render_browser_error`](API-Reference-parrot.integrations.telegram.browser_login).

## Function `setup_oauth2_routes`

Register OAuth2 callback route on the aiohttp application.

`setup_oauth2_routes(app: web.Application, path: str = '/oauth2/callback') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | The aiohttp application instance. |
| `path` | `str` | `'/oauth2/callback'` | URL path for the callback endpoint. |
