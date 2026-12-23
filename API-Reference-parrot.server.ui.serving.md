# parrot.server.ui.serving

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/server/ui/serving.py)

Embedded web UI serving.

Mounts the compiled single-page application (Svelte 5 + Vite) when the
``dist/`` build output is present in the installed package: end-user pages
(``/login``, ``/agents``, ``/agents/<name>/chat``, ``/account``) at the site root and the
administration pages under ``/admin``, with hashed assets at
``/ui/assets/``. Gracefully degrades (registers nothing, logs a single
warning) when the UI was not built — e.g. an install-from-git without
running the Node build pipeline.

Library-owned: :func:`setup_admin_ui` is called from
``BotManager.setup()`` (see ``parrot.manager.manager``), following the
same ``setup_*_routes(app)`` pattern as
``parrot.handlers.credentials.setup_credentials_routes``.

## Attribute `ASSETS_PREFIX`

## Attribute `AUTH_SDK_ASSET_PATH`

## Attribute `AUTH_SDK_CONFIG_PATH`

## Alias `AdminCatalogHandler`

Re-exported from [`parrot.server.ui.catalog.AdminCatalogHandler`](API-Reference-parrot.server.ui.catalog).

## Alias `AdminStatusHandler`

Re-exported from [`parrot.server.ui.status.AdminStatusHandler`](API-Reference-parrot.server.ui.status).

## Attribute `DEFAULT_PREFIX`

## Attribute `SPA_SECTIONS`

Type: `tuple[str, ...]`

## Attribute `logger`

## Function `setup_admin_ui`

Mount the embedded web UI if the compiled ``dist/`` is present.

`setup_admin_ui(app: web.Application, *, prefix: str = DEFAULT_PREFIX, mount_root: bool | None = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | The aiohttp :class:`web.Application` to mount routes on. |
| `prefix` | `str` | `DEFAULT_PREFIX` | URL prefix the administration pages are served under. Defaults to ``/admin``. |
| `mount_root` | `bool \| None` | `None` | Also serve the SPA at ``/`` (redirected client-side to the agent list or login). ``None`` (default) reads the ``PARROT_UI_AT_ROOT`` setting (default ``true``). When ``GET /`` is already registered on ``app`` (navigator's default home page), it is served by a middleware scoped to exactly ``/`` instead. |

Returns: `bool` — ``True`` when the SPA routes were registered, ``False`` when ``dist/`` is absent (a single WARNING is logged; the SPA mount is skipped but the JSON API below is registered either way — it is UI-agnostic).

## Function `setup_agenttalk_sdk`

Register the exact public SDK asset if packaged; report whether mounted.

`setup_agenttalk_sdk(app: web.Application) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  |  |

Returns: `bool`

## Function `setup_auth_sdk`

Register exact GET/HEAD SDK and public-config routes if packaged; no catch-all.

Independent of ``ENABLE_UI_ADMIN`` and of ``index.html``: only the fixed
bundle file must exist in :func:`_dist_dir`. The two exact paths are
registered for auth enforcement exclusion on startup, and no wildcard or
directory-level exclusion is added.

`setup_auth_sdk(app: web.Application) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | The aiohttp :class:`web.Application` to mount routes on. |

Returns: `bool` — ``True`` when the routes were registered, ``False`` when the bundle is not packaged (nothing is registered).
