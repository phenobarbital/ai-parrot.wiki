# parrot.handlers.agents.ephemeral

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-server/src/parrot/handlers/agents/ephemeral.py)

HTTP handler for ephemeral user agent lifecycle (FEAT-149 TASK-1040).

Exposes four routes for the ephemeral agent workflow:

    POST   /api/v1/agents/user/                   — create (fire-and-forget warm-up)
    GET    /api/v1/agents/user/{chatbot_id}/status — warm-up polling
    PUT    /api/v1/agents/user/{chatbot_id}        — promote to persistent
    DELETE /api/v1/agents/user/{chatbot_id}        — discard / delete

All routes enforce per-user ownership via session-based ``user_id``.
Routes are wired in TASK-1041 (route registration).

## Class `EphemeralUserAgentHandler`

Handler for the ephemeral user agent lifecycle.

Delegates all state mutations to ``BotManager``, which is accessed via
``self.request.app['bot_manager']``.

### Method `EphemeralUserAgentHandler.post_init`

Initialise the instance logger.

`post_init(*args, **kwargs) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

### Method `EphemeralUserAgentHandler.post`

Create an ephemeral user agent (fire-and-forget warm-up).

Accepts ``application/json`` or ``multipart/form-data`` (config JSON
part + optional ``files[]`` parts).

`post() -> web.Response`

Returns: `web.Response` — HTTP 201 with ``{chatbot_id, status: "creating"}`` on success. HTTP 401 if unauthenticated. HTTP 500 on unexpected error.

### Method `EphemeralUserAgentHandler.get`

Return the warm-up status for an ephemeral agent.

URL param: ``{chatbot_id}``

`get() -> web.Response`

Returns: `web.Response` — HTTP 200 with ``{chatbot_id, phase, progress, error}``. HTTP 401 if unauthenticated. HTTP 404 if not found or not owned by the requesting user.

### Method `EphemeralUserAgentHandler.put`

Promote an ephemeral agent to a persistent DB row.

The agent must be in ``phase == "ready"`` before promotion is allowed.

URL param: ``{chatbot_id}``

`put() -> web.Response`

Returns: `web.Response` — HTTP 200 with the persisted ``UserBotModel`` payload. HTTP 401 if unauthenticated. HTTP 404 if not found. HTTP 409 if the agent is not in ``"ready"`` phase. HTTP 500 on unexpected error.

### Method `EphemeralUserAgentHandler.delete`

Discard an ephemeral agent or delete a persisted one.

Ephemeral: removed from in-memory registry and ``BotManager._bots``.
Persistent: currently returns 404 (persistent delete remains with
``UserAgentHandler``).

URL param: ``{chatbot_id}``

`delete() -> web.Response`

Returns: `web.Response` — HTTP 204 on success. HTTP 401 if unauthenticated. HTTP 404 if not found.
