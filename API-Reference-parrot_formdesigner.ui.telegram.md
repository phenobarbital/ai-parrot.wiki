# parrot_formdesigner.ui.telegram

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/parrot-formdesigner/src/parrot_formdesigner/ui/telegram.py)

Telegram WebApp handlers for parrot-formdesigner.

Serves forms as Telegram WebApps with the JS SDK embedded, and provides
a REST fallback endpoint for payloads exceeding the 4 KB sendData() limit.

## Alias `FormRegistry`

Re-exported from [`parrot_formdesigner.services.registry.FormRegistry`](API-Reference-parrot_formdesigner.services.registry).

## Alias `FormValidator`

Re-exported from [`parrot_formdesigner.services.validators.FormValidator`](API-Reference-parrot_formdesigner.services.validators).

## Alias `HTML5Renderer`

Re-exported from [`parrot_formdesigner.renderers.html5.HTML5Renderer`](API-Reference-parrot_formdesigner.renderers.html5).

## Class `TelegramWebAppHandler`

Serves forms as Telegram WebApps and handles REST fallback submissions.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry` | `FormRegistry` |  | FormRegistry for looking up forms by ID. |
| `renderer` | `HTML5Renderer \| None` | `None` | Optional HTML5Renderer. Created if not provided. |
| `validator` | `FormValidator \| None` | `None` | Optional FormValidator. Created if not provided. |

### Method `TelegramWebAppHandler.serve_webapp`

GET /{tenant}/forms/{form_uid}/telegram — Serve the form as a Telegram WebApp.

`serve_webapp(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  | Incoming HTTP request. |

Returns: `web.Response` — HTML response with the Telegram WebApp page, or 404.

### Method `TelegramWebAppHandler.rest_fallback`

POST /api/v1/{tenant}/forms/{form_uid}/telegram-submit — REST fallback.

Validates a form submission for payloads too large for sendData().

`rest_fallback(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  | Incoming HTTP request with JSON body. |

Returns: `web.Response` — JSON response with is_valid and errors.

## Alias `declared_tenant`

Re-exported from [`parrot_formdesigner.core.tenant.declared_tenant`](API-Reference-parrot_formdesigner.core.tenant).

## Attribute `logger`
