# parrot_formdesigner.api.render

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/parrot-formdesigner/src/parrot_formdesigner/api/render.py)

Render dispatcher for parrot-formdesigner.

Provides a name-keyed registry of renderers (``dict[str, AbstractFormRenderer]``)
and the ``handle_render`` aiohttp handler that delegates
``GET /api/v1/forms/{form_uid}/render/{format}`` to the renderer registered
under ``{format}``.

V1 seeds two renderers:

- ``"html"`` → :class:`HTML5Renderer`
- ``"adaptive"`` → :class:`AdaptiveCardRenderer`

Wave 2 plugs in additional renderers (``"xml"``, ``"pdf"``, ``"audio"``,
``"a2ui"``) by calling :func:`register_renderer` at module-import time.
``"a2ui"`` (FEAT-544) is the one OPTIONAL seed — it requires the
``ai-parrot`` extra and is simply absent (one INFO log) when that extra is
not installed. ``GET /api/v1/forms/{id}/render/{unknown}`` returns
``415 Unsupported Media Type`` with ``{"supported": [...]}``.

## Alias `AbstractFormRenderer`

Re-exported from [`parrot_formdesigner.renderers.base.AbstractFormRenderer`](API-Reference-parrot_formdesigner.renderers.base).

## Attribute `TEAMS_FORMAT_KEY`

Type: `str`

## Alias `declared_tenant`

Re-exported from [`parrot_formdesigner.api.tenant.declared_tenant`](API-Reference-parrot_formdesigner.api.tenant).

## Alias `enforce_membership_unless_public`

Re-exported from [`parrot_formdesigner.api.tenant.enforce_membership_unless_public`](API-Reference-parrot_formdesigner.api.tenant).

## Alias `extract_form_uid`

Re-exported from [`parrot_formdesigner.api.handlers.extract_form_uid`](API-Reference-parrot_formdesigner.api.handlers).

## Function `get_renderer`

Return the renderer registered under ``format_key`` or ``None``.

`get_renderer(format_key: str) -> AbstractFormRenderer | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `format_key` | `str` |  |  |

Returns: `AbstractFormRenderer | None`

## Function `handle_render`

GET /api/v1/forms/{form_uid}/render/{format} — render dispatcher.

Looks up the renderer by ``format`` path-param. On miss returns 415 with
``{"supported": [...]}``. On hit, loads the form from
``request.app["form_registry"]`` and delegates to ``renderer.render(form)``.

`handle_render(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  | Incoming aiohttp request. |

Returns: `web.Response` — The rendered output with ``Content-Type`` set from the renderer.

## Attribute `logger`

## Function `register_renderer`

Register (or overwrite) a renderer under ``format_key``.

`register_renderer(format_key: str, renderer: AbstractFormRenderer) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `format_key` | `str` |  | The path-param value used in ``GET /api/v1/forms/{form_uid}/render/{format}``. |
| `renderer` | `AbstractFormRenderer` |  | An ``AbstractFormRenderer`` instance. |

## Function `register_teams_renderer`

Register the MS Teams renderer under ``"teams"`` when a public base URL is resolvable (FEAT-551 M3).

`register_teams_renderer(*, public_base_url: str | None = None, api_base_path: str = '/api/v1', ui_base_path: str = '', signing_secret: str | None = None, renderer: AbstractFormRenderer | None = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `public_base_url` | `str \| None` | `None` |  |
| `api_base_path` | `str` | `'/api/v1'` |  |
| `ui_base_path` | `str` | `''` |  |
| `signing_secret` | `str \| None` | `None` |  |
| `renderer` | `AbstractFormRenderer \| None` | `None` |  |

Returns: `bool` — ``True`` when registered; ``False`` (logged at INFO) when neither ``renderer`` nor a public base URL (argument or env ``FORMDESIGNER_PUBLIC_URL``) is available — nothing is registered.

## Function `supported_formats`

Return the sorted list of currently registered format keys.

`supported_formats() -> list[str]`

Returns: `list[str]`
