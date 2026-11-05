# parrot.handlers.infographic

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-server/src/parrot/handlers/infographic.py)

HTTP handler for get_infographic() generation, plus template and theme
discovery/registration endpoints.

Routes (registered by BotManager in TASK-651):
    POST /api/v1/agents/infographic/{agent_id}          — generate infographic
    GET  /api/v1/agents/infographic/templates           — list templates
    GET  /api/v1/agents/infographic/templates/{name}    — get template
    POST /api/v1/agents/infographic/templates           — register template
    GET  /api/v1/agents/infographic/themes              — list themes
    GET  /api/v1/agents/infographic/themes/{name}       — get theme
    POST /api/v1/agents/infographic/themes              — register theme

## Alias `AgentTalk`

Re-exported from [`parrot.handlers.agent.AgentTalk`](ref:parrot.handlers.agent).

## Alias `INFOGRAPHIC_RENDER_TEMPLATE_DIRS`

Re-exported from [`parrot.conf.INFOGRAPHIC_RENDER_TEMPLATE_DIRS`](ref:parrot.conf).

## Class `InfographicTalk`

Dedicated HTTP handler for bot.get_infographic() plus template/theme
discovery and registration endpoints.

Inherits from AgentTalk to reuse authentication decorators, PBAC guards
(``_check_pbac_agent_access``), agent lookup (``_get_agent``), and session
management (``_get_user_session``).

### Method `InfographicTalk.post_init`

Initialise logger for this handler.

Logger level is intentionally left to the deployment-wide logging
configuration — we do NOT force DEBUG here.

`post_init(*args, **kwargs) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

### Method `InfographicTalk.post`

Dispatch POST requests.

`post() -> web.Response`

Returns: `web.Response` — aiohttp web.Response with appropriate content type.

### Method `InfographicTalk.get`

Dispatch GET requests.

`get() -> web.Response`

Returns: `web.Response` — aiohttp web.Response with JSON body.

## Alias `InfographicToolkit`

Re-exported from [`parrot.tools.infographic_toolkit.InfographicToolkit`](ref:parrot.tools.infographic_toolkit).

## Alias `RenderBodyTooLargeError`

Re-exported from [`parrot.handlers.infographic_render.RenderBodyTooLargeError`](ref:parrot.handlers.infographic_render).

## Alias `RenderJob`

Re-exported from [`parrot.handlers.infographic_render.RenderJob`](ref:parrot.handlers.infographic_render).

## Alias `RenderJobStore`

Re-exported from [`parrot.handlers.render_jobs.RenderJobStore`](ref:parrot.handlers.render_jobs).

## Alias `RenderPayloadError`

Re-exported from [`parrot.handlers.infographic_render.RenderPayloadError`](ref:parrot.handlers.infographic_render).

## Alias `RenderRequest`

Re-exported from [`parrot.handlers.infographic_render.RenderRequest`](ref:parrot.handlers.infographic_render).

## Alias `RenderResponse`

Re-exported from [`parrot.handlers.infographic_render.RenderResponse`](ref:parrot.handlers.infographic_render).

## Alias `decode_inline_datasets`

Re-exported from [`parrot.handlers.infographic_render.decode_inline_datasets`](ref:parrot.handlers.infographic_render).

## Alias `get_template`

Re-exported from [`parrot.helpers.infographics.get_template`](ref:parrot.helpers.infographics).

## Alias `get_theme`

Re-exported from [`parrot.helpers.infographics.get_theme`](ref:parrot.helpers.infographics).

## Alias `list_templates`

Re-exported from [`parrot.helpers.infographics.list_templates`](ref:parrot.helpers.infographics).

## Alias `list_themes`

Re-exported from [`parrot.helpers.infographics.list_themes`](ref:parrot.helpers.infographics).

## Alias `parse_json_render_request`

Re-exported from [`parrot.handlers.infographic_render.parse_json_render_request`](ref:parrot.handlers.infographic_render).

## Alias `parse_multipart_render_request`

Re-exported from [`parrot.handlers.infographic_render.parse_multipart_render_request`](ref:parrot.handlers.infographic_render).

## Alias `register_template`

Re-exported from [`parrot.helpers.infographics.register_template`](ref:parrot.helpers.infographics).

## Alias `register_theme`

Re-exported from [`parrot.helpers.infographics.register_theme`](ref:parrot.helpers.infographics).

## Alias `render_deterministic`

Re-exported from [`parrot.handlers.infographic_render.render_deterministic`](ref:parrot.handlers.infographic_render).
