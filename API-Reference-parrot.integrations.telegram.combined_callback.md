# parrot.integrations.telegram.combined_callback

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-integrations/src/parrot/integrations/telegram/combined_callback.py)

Combined BasicAuth + secondary OAuth callback for the Telegram WebApp.

After the login page completes BasicAuth and redirects the user to a
secondary OAuth provider (Jira in the current feature scope), the provider
redirects the browser back here. This endpoint returns HTML that packages
the ``code`` / ``state`` into a ``WebApp.sendData`` payload keyed under the
provider name (``jira`` by default) so ``TelegramAgentWrapper.
handle_web_app_data`` can detect the combined flow.

The BasicAuth result itself is carried across the Jira redirect via the
``extra_state`` parameter of ``JiraOAuthManager.create_authorization_url``
(stored alongside the CSRF nonce in Redis). This handler does NOT look up
or consume the nonce; it simply forwards ``code`` + ``state`` to the
wrapper, which has the Redis client and will resolve it there.

## Attribute `COMBINED_CALLBACK_PATH`

## Function `combined_auth_callback_handler`

Handle the combined BasicAuth + secondary OAuth redirect.

`combined_auth_callback_handler(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response` — HTML response. Success path returns 200 with a page that calls ``Telegram.WebApp.sendData`` and closes the WebApp. Missing parameters return 400; provider-reported errors return 200 with an error page (so the WebApp closes cleanly).

## Attribute `logger`

## Function `setup_combined_auth_routes`

Register the combined callback route and exclude it from auth.

`setup_combined_auth_routes(app: web.Application, path: str = COMBINED_CALLBACK_PATH) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | The aiohttp application instance. |
| `path` | `str` | `COMBINED_CALLBACK_PATH` | URL path for the combined callback endpoint. |
