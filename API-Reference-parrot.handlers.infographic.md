# parrot.handlers.infographic

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/handlers/infographic.py)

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

Re-exported from [`parrot.handlers.agent.AgentTalk`](API-Reference-parrot.handlers.agent).

## Alias `INFOGRAPHIC_RENDER_TEMPLATE_DIRS`

Re-exported from [`parrot.conf.INFOGRAPHIC_RENDER_TEMPLATE_DIRS`](API-Reference-parrot.conf).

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

Re-exported from [`parrot.tools.infographic_toolkit.InfographicToolkit`](API-Reference-parrot.tools.infographic_toolkit).

## Alias `RenderBodyTooLargeError`

Re-exported from [`parrot.handlers.infographic_render.RenderBodyTooLargeError`](API-Reference-parrot.handlers.infographic_render).

## Alias `RenderJob`

Re-exported from [`parrot.handlers.infographic_render.RenderJob`](API-Reference-parrot.handlers.infographic_render).

## Alias `RenderJobStore`

Re-exported from [`parrot.handlers.render_jobs.RenderJobStore`](API-Reference-parrot.handlers.render_jobs).

## Alias `RenderPayloadError`

Re-exported from [`parrot.handlers.infographic_render.RenderPayloadError`](API-Reference-parrot.handlers.infographic_render).

## Alias `RenderRequest`

Re-exported from [`parrot.handlers.infographic_render.RenderRequest`](API-Reference-parrot.handlers.infographic_render).

## Alias `RenderResponse`

Re-exported from [`parrot.handlers.infographic_render.RenderResponse`](API-Reference-parrot.handlers.infographic_render).

## Alias `decode_inline_datasets`

Re-exported from [`parrot.handlers.infographic_render.decode_inline_datasets`](API-Reference-parrot.handlers.infographic_render).

## Alias `get_template`

Re-exported from [`parrot.helpers.infographics.get_template`](API-Reference-parrot.helpers.infographics).

## Alias `get_theme`

Re-exported from [`parrot.helpers.infographics.get_theme`](API-Reference-parrot.helpers.infographics).

## Alias `list_templates`

Re-exported from [`parrot.helpers.infographics.list_templates`](API-Reference-parrot.helpers.infographics).

## Alias `list_themes`

Re-exported from [`parrot.helpers.infographics.list_themes`](API-Reference-parrot.helpers.infographics).

## Alias `parse_json_render_request`

Re-exported from [`parrot.handlers.infographic_render.parse_json_render_request`](API-Reference-parrot.handlers.infographic_render).

## Alias `parse_multipart_render_request`

Re-exported from [`parrot.handlers.infographic_render.parse_multipart_render_request`](API-Reference-parrot.handlers.infographic_render).

## Alias `register_template`

Re-exported from [`parrot.helpers.infographics.register_template`](API-Reference-parrot.helpers.infographics).

## Alias `register_theme`

Re-exported from [`parrot.helpers.infographics.register_theme`](API-Reference-parrot.helpers.infographics).

## Alias `render_deterministic`

Re-exported from [`parrot.handlers.infographic_render.render_deterministic`](API-Reference-parrot.handlers.infographic_render).

## Alias `resolve_request_tenant`

Re-exported from [`parrot.handlers.scope.resolve_request_tenant`](API-Reference-parrot.handlers.scope).
