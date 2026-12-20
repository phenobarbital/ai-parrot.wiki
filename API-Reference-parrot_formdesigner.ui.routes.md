# parrot_formdesigner.ui.routes

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/parrot-formdesigner/src/parrot_formdesigner/ui/routes.py)

Route registration for the HTML / Telegram UI surface of parrot-formdesigner.

Hard-imports navigator-auth (matching the api package). HTML page routes
honour the ``protect_pages`` flag via the ``_page_wrap`` helper; Telegram
WebApp routes are registered WITHOUT auth (public by design — Telegram
clients must be able to hit them).

Public API:

    setup_form_ui(app, registry, *, base_path="", protect_pages=True) -> None

## Alias `FormPageHandler`

Re-exported from [`parrot_formdesigner.ui.handlers.FormPageHandler`](API-Reference-parrot_formdesigner.ui.handlers).

## Alias `FormRegistry`

Re-exported from [`parrot_formdesigner.services.registry.FormRegistry`](API-Reference-parrot_formdesigner.services.registry).

## Alias `TelegramWebAppHandler`

Re-exported from [`parrot_formdesigner.ui.telegram.TelegramWebAppHandler`](API-Reference-parrot_formdesigner.ui.telegram).

## Attribute `logger`

## Alias `requires_tenant`

Re-exported from [`parrot_formdesigner.core.tenant.requires_tenant`](API-Reference-parrot_formdesigner.core.tenant).

## Function `setup_form_ui`

Mount the HTML page + Telegram WebApp surface on ``app``.

Telegram routes are public (no auth). HTML page routes honour
``protect_pages``.

`setup_form_ui(app: web.Application, registry: FormRegistry, *, base_path: str = '', protect_pages: bool = True) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | aiohttp application to register routes on. |
| `registry` | `FormRegistry` |  | Pre-built ``FormRegistry`` shared across requests. |
| `base_path` | `str` | `''` | URL prefix for all routes (default ``""`` — root mount). |
| `protect_pages` | `bool` | `True` | When ``True`` (default), HTML page routes go through navigator-auth. When ``False``, they run without auth (useful when authentication is handled client-side). |
