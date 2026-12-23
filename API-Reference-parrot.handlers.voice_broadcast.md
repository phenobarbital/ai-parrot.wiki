# parrot.handlers.voice_broadcast

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/handlers/voice_broadcast.py)

HTTP API for moderated voice broadcasts (FEAT-537 — Module 5).

Mounts spec §2's "New Public Interfaces" table under
``/api/v1/agents/{agent_id}/voice-broadcasts``.  Plain ``async def`` aiohttp
handlers closing over a :class:`BroadcastService`, rather than navigator
``BaseView`` classes, so the runnable example (TASK-2963) can mount the exact
same endpoints with a demo principal resolver instead of a second, divergent
implementation.

Authority model, restated because every handler depends on it:

* Being authenticated is necessary and **never sufficient**.  Tenant/agent
  scope, lease ownership and the moderator/speaker role are checked per
  operation, through the same service the WebSocket route uses.
* Creating a broadcast confers nothing.  The moderator is the first
  participant admitted, decided atomically inside the registry.
* A share link carries the broadcast id and nothing else — no role claim, no
  credential.  ``client_token`` appears in exactly one response body
  (``GET …/connection``) and is subscribe-only.

Hardening applied to every state-changing request: an 8 KiB JSON body cap, an
``Origin`` allow-list (``PARROT_BROADCAST_ALLOWED_ORIGINS``, same-origin by
default), and a per-principal token bucket (30 requests / 10 s) returning 429.

## Attribute `ALLOWED_ORIGINS_ENV`

Type: `str`

## Attribute `DEFAULT_PREFIX`

Type: `str`

## Attribute `MAX_BODY_BYTES`

Type: `int`

## Attribute `RATE_LIMIT_REQUESTS`

Type: `int`

## Attribute `RATE_LIMIT_WINDOW_S`

Type: `float`

## Function `navigator_principal_resolver`

Build a scoped principal from the navigator session.

``request["user_id"]`` is never set by navigator-auth, so the session is the
only trustworthy source.  The tenant likewise comes from the session, never
from a request field a client could choose.

`navigator_principal_resolver(request: web.Request, agent_id: str) -> ParticipantPrincipal`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  | The incoming request. |
| `agent_id` | `str` |  | Agent from the route. |

Returns: `ParticipantPrincipal` — The scoped principal.

Raises:

- `web.HTTPUnauthorized` — When there is no authenticated session.

## Function `register_voice_broadcast_routes`

Mount the broadcast HTTP API on an aiohttp application.

`register_voice_broadcast_routes(app: web.Application, service: Any, *, prefix: str = DEFAULT_PREFIX, principal_resolver: Optional[PrincipalResolver] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | The application to mount on. |
| `service` | `Any` |  | A :class:`BroadcastService`. |
| `prefix` | `str` | `DEFAULT_PREFIX` | Route prefix; must contain ``{agent_id}``. |
| `principal_resolver` | `Optional[PrincipalResolver]` | `None` | Override for :func:`navigator_principal_resolver` (the example passes a demo resolver bound to server-configured tokens). |
