# parrot.handlers.avatar_fullmode

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/handlers/avatar_fullmode.py)

FULL Mode avatar endpoint — start/stop sessions and list avatars/voices (FEAT-248).

Provides REST endpoints for the LiveAvatar FULL mode avatar session:

    POST /api/v1/avatar/fullmode/{agent_id}/start
        Start a FULL mode avatar session.  Returns viewer credentials ONLY
        (``session_id``, ``livekit_url``, ``livekit_client_token``).  The
        ``session_token`` and any server-side secrets are NEVER returned.
        The live :class:`LiveAvatarClient` (with its keep-alive loop) is
        kept alive and stored in ``app[FULLMODE_SESSIONS_KEY]`` so the
        matching ``/stop`` can tear it down.

    POST /api/v1/avatar/fullmode/{agent_id}/stop
        Stop an active FULL mode session by ``session_id``: stops the
        LiveAvatar session, cancels the keep-alive loop, and closes the
        HTTP client.  Idempotent — unknown/expired sessions return 204.

    GET /api/v1/avatar/avatars
        List available avatars (stock + user-uploaded) from the LiveAvatar API.

    GET /api/v1/avatar/voices
        List available voices from the LiveAvatar API.

    GET /api/v1/avatar/session/{session_id}/transcript
        Retrieve the server-side transcript for a completed FULL mode session.

All FULL mode session management is separate from the LITE phase (``avatar.py``)
and uses a dedicated session store key ``FULLMODE_SESSIONS_KEY``.  The opt-in
gate uses ``is_fullmode_enabled()`` (a superset of ``is_avatar_enabled()``).

Lazy imports of the liveavatar stack happen inside the handlers so server
boot never hard-requires the optional ``ai-parrot-integrations[liveavatar]``
extra.

## Attribute `FULLMODE_SESSIONS_KEY`

## Class `FullmodeAvatarsView`

Authenticated entrypoint for GET /api/v1/avatar/avatars.

### Method `FullmodeAvatarsView.get`

`get() -> web.Response`

Returns: `web.Response`

## Class `FullmodeStartView`

Authenticated entrypoint for POST .../fullmode/{agent_id}/start.

### Method `FullmodeStartView.post`

`post() -> web.Response`

Returns: `web.Response`

## Class `FullmodeStopView`

Authenticated entrypoint for POST .../fullmode/{agent_id}/stop.

### Method `FullmodeStopView.post`

`post() -> web.Response`

Returns: `web.Response`

## Class `FullmodeTranscriptView`

Authenticated entrypoint for GET /api/v1/avatar/session/{session_id}/transcript.

### Method `FullmodeTranscriptView.get`

`get() -> web.Response`

Returns: `web.Response`

## Class `FullmodeVoicesView`

Authenticated entrypoint for GET /api/v1/avatar/voices.

### Method `FullmodeVoicesView.get`

`get() -> web.Response`

Returns: `web.Response`

## Attribute `OPENAI_COMPAT_BASE_URL_ENV`

## Alias `avatar_upstream_error_response`

Re-exported from [`parrot.handlers.avatar.avatar_upstream_error_response`](API-Reference-parrot.handlers.avatar).

## Function `close_all_fullmode_sessions`

Best-effort teardown of any lingering FULL mode sessions on shutdown.

Registered as an ``on_cleanup`` callback by the bot manager.  Iterates the
session store, stops each session, and closes its client.

`close_all_fullmode_sessions(app: web.Application) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  |  |

## Function `publish_bifurcated_output`

Publish structured output via the Redis transport for Mode B bifurcation.

Single shared implementation used by BOTH ``AgentTalk.
_maybe_publish_bifurcated_output`` (``handlers/agent.py``, the original
FEAT-249 call site) and the OpenAI-compat endpoint (``handlers/
openai_compat.py``, FEAT-247) — moved here (code-review follow-up on
FEAT-247) so the bifurcation logic lives in exactly one place instead of
being duplicated or reflected into via a private-method call on an
unrelated handler class.

Best-effort — any import or publish error is logged and swallowed so it
never breaks the caller's reply/spoken stream.

`publish_bifurcated_output(request: web.Request, logger: logging.Logger, ai_message: Any, session_id: str, turn_id: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  | The originating aiohttp request (carries ``app`` context, used to look up the FULL mode session store). |
| `logger` | `logging.Logger` |  | Logger to use for debug/warning messages. |
| `ai_message` | `Any` |  | The final ``AIMessage`` from the turn. |
| `session_id` | `str` |  | The conversation ID (Redis channel key). |
| `turn_id` | `Optional[str]` | `None` | Optional turn identifier for deduplication. |

## Function `register_fullmode_routes`

Register FULL mode avatar endpoints on the provided aiohttp router.

Follows the same defensive-import pattern used by ``register_avatar_routes``
in ``avatar.py``.  Routes are served through authenticated
:class:`BaseView` subclasses (``@is_authenticated()`` + ``@user_session()``)
to match the auth posture of the LITE avatar endpoints.

`register_fullmode_routes(router: Any) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `router` | `Any` |  | The aiohttp ``UrlDispatcher`` to register routes on. |

Returns: `bool` — ``True`` if routes were registered, ``False`` if the stack is missing.
