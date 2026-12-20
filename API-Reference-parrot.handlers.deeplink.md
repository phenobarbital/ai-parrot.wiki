# parrot.handlers.deeplink

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-server/src/parrot/handlers/deeplink.py)

A2UI deep-link web resume route (FEAT-273 Module 8, web channel; FEAT-469
TASK-2574 routes the resume through ``A2UIRuntime.dispatch``).

Receives a deep-link click, consumes the single-use token via
:class:`~parrot.outputs.a2ui.deeplink.DeepLinkService`, dispatches the already-
validated v1.0 ``action`` envelope through :class:`~parrot.outputs.a2ui.runtime.dispatch.A2UIRuntime`
(``transport="deeplink"``) so surface state persists exactly as the HTTP/A2A
paths do, and injects the action as a **structured user message** into the
original session through the AgentTalk POST flow (unchanged — the ``dispatch``
call and the invoker call are complementary, not alternatives: ``dispatch``
supplies surface-state persistence, the invoker supplies the conversational
turn).

The route is thin: token → ``consume()`` → dispatch → structured message →
resume invoker. Expired or replayed tokens map to a friendly "session
expired" response (no payload echo, no stack trace). Registration is via
:func:`setup_deeplink_routes` (call it wherever the app registers
``AgentTalk``; the web resume path is ``/api/v1/a2ui/resume/web``).

## Alias `A2UIRuntime`

Re-exported from [`parrot.outputs.a2ui.runtime.dispatch.A2UIRuntime`](API-Reference-parrot.outputs.a2ui.runtime.dispatch).

## Alias `DeepLinkExpiredError`

Re-exported from [`parrot.outputs.a2ui.deeplink.DeepLinkExpiredError`](API-Reference-parrot.outputs.a2ui.deeplink).

## Class `DeepLinkResumeHandler`

Web resume handler for A2UI deep links.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `DeepLinkService` |  | Consumes the single-use token. |
| `invoker` | `ResumeInvoker` |  | Injects the structured turn into the session (AgentTalk POST flow). |
| `runtime_factory` | `RuntimeFactory \| None` | `None` | Optional async factory building an :class:`~parrot.outputs.a2ui.runtime.dispatch.A2UIRuntime` for ``(agent_id, user_id)`` (FEAT-469 TASK-2574). When given, ``handle()`` dispatches the resumed ``action`` envelope through it (``transport="deeplink"``) BEFORE injecting the turn, so surface state persists exactly as the HTTP/A2A paths do. ``None`` (the default) skips this step — the resume still works, it just does not persist ``sendDataModel`` state. |

### Method `DeepLinkResumeHandler.handle`

Consume ``token``, dispatch, and inject the action; return (body, http_status).

Returns a friendly body + 410 on expired/replayed tokens.

`handle(token: str) -> tuple[dict[str, Any], int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  |  |

Returns: `tuple[dict[str, Any], int]`

### Method `DeepLinkResumeHandler.render_landing`

Return the confirm-before-consume landing HTML (does NOT touch state).

`render_landing(token: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  |  |

Returns: `str`

### Method `DeepLinkResumeHandler.landing`

GET entry point: render the confirm page WITHOUT consuming the token.

Link prescanners GET this safely — the single-use token is only consumed by the
POST from the user clicking the button.

`landing(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

### Method `DeepLinkResumeHandler.resume`

POST entry point: consume the token and inject the action.

`resume(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Alias `DeepLinkService`

Re-exported from [`parrot.outputs.a2ui.deeplink.DeepLinkService`](API-Reference-parrot.outputs.a2ui.deeplink).

## Attribute `ResumeInvoker`

## Alias `ResumePayload`

Re-exported from [`parrot.outputs.a2ui.deeplink.ResumePayload`](API-Reference-parrot.outputs.a2ui.deeplink).

## Attribute `RuntimeFactory`

## Function `build_structured_message`

Serialize a resumed action into a structured user-message query string.

The message is tagged so downstream can recognize it as an A2UI action resume
rather than free-form user text. Uses the same ``"a2ui_action"`` tag (and
v1.0 ``action`` envelope shape, FEAT-470 G6) as the Adaptive Cards native-input
submit path (``parrot.integrations.msteams.wrapper``, TASK-2545) so both ends
of the pipe agree on one wire contract.

`build_structured_message(payload: ResumePayload) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `ResumePayload` |  |  |

Returns: `str`

## Attribute `logger`

## Function `setup_deeplink_routes`

Register the web resume routes on ``app`` and return the handler.

Registers ``GET`` (confirm landing, no consume) and ``POST`` (consume + inject) at the
same path. Call this alongside the ``AgentTalk`` registration; ``invoker`` should wrap
the AgentTalk POST flow (``agent_name``/``query``/``session_id``/``user_id``).

Guards against double registration (spec §7: "cualquier despliegue que ya
expusiera la ruta por otro medio podría duplicarla") — ``aiohttp`` raises
on a duplicate route, which would crash app startup for such a
deployment. If ``path`` is already registered, logs a warning and returns
``None`` instead of raising.

`setup_deeplink_routes(app: web.Application, service: DeepLinkService, invoker: ResumeInvoker, *, path: str = '/api/v1/a2ui/resume/web', runtime_factory: RuntimeFactory | None = None) -> DeepLinkResumeHandler | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | The aiohttp application. |
| `service` | `DeepLinkService` |  | Consumes the single-use token. |
| `invoker` | `ResumeInvoker` |  | Injects the structured turn into the session. |
| `path` | `str` | `'/api/v1/a2ui/resume/web'` | The web resume path. |
| `runtime_factory` | `RuntimeFactory \| None` | `None` | Optional async ``(agent_id, user_id) -> A2UIRuntime`` factory (FEAT-469 TASK-2574) — see :class:`DeepLinkResumeHandler`. |

Returns: `DeepLinkResumeHandler | None` — The registered handler, or ``None`` if ``path`` was already mounted.
