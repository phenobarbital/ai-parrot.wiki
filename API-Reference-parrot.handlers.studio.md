# parrot.handlers.studio

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/handlers/studio/__init__.py)

Agent Studio — ``/api/v1/astudio/*`` route registration (FEAT-467).

``setup_studio_routes(app)`` is called once from ``BotManager.setup()``
(pattern: ``setup_credentials_routes``, credentials.py:506) and registers
every Studio view under the ``/api/v1/astudio/`` prefix.

Route prefix is deliberately ``/api/v1/astudio/`` — NOT ``/api/v1/studio/``
— because another installed service already occupies "studio"-style
routes on this deployment (spec §2, resolved in brainstorm). Internal
code naming (this package, ``AgentStudio*`` classes) is unaffected.

Each functional area (agents, drafts, files, testing, toolkits,
skills_catalog, byok, catalog, meta_agent) is added by its own follow-up
task (TASK-2512 through TASK-2521). TASK-2511 scaffolded the package and
this registration function; TASK-2512 is the first to add concrete
routes (agent lifecycle).

## Alias `STUDIO_CATALOG_DECORATOR`

Re-exported from [`parrot.handlers.studio.hooks.STUDIO_CATALOG_DECORATOR`](API-Reference-parrot.handlers.studio.hooks).

## Attribute `STUDIO_PREFIX`

## Alias `STUDIO_TOOLKIT_PARAM_HOOK`

Re-exported from [`parrot.handlers.studio.hooks.STUDIO_TOOLKIT_PARAM_HOOK`](API-Reference-parrot.handlers.studio.hooks).

## Alias `STUDIO_TOOL_CALL_GUARDRAILS`

Re-exported from [`parrot.handlers.studio.hooks.STUDIO_TOOL_CALL_GUARDRAILS`](API-Reference-parrot.handlers.studio.hooks).

## Attribute `ViewWrapper`

## Function `install_startup_hook_once`

Append ``hook`` to ``app.<signal>`` at most once per app.

`install_startup_hook_once(app: web.Application, hook: Any, *, signal: str = 'on_startup') -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | The aiohttp application. |
| `hook` | `Any` |  | The signal callback. |
| `signal` | `str` | `'on_startup'` | ``on_startup`` / ``on_shutdown`` / ``on_cleanup``. |

Returns: `bool` — ``True`` when the hook was appended, ``False`` when already installed.

## Function `setup_studio_routes`

Register all Studio routes under ``prefix`` (default :data:`STUDIO_PREFIX`).

Handler modules are imported lazily so a not-yet-implemented area never
breaks app startup. Uses plain ``app.router.add_view()`` (never
``AbstractModel.configure()``: its catch-all ``{id:.*}`` creates
route-ordering traps).

Calling twice with the same prefix is a logged no-op. Startup hooks are
installed once per app regardless of the number of prefixes.

`setup_studio_routes(app: web.Application, *, prefix: str | None = None, view_wrapper: ViewWrapper | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | The aiohttp Application. |
| `prefix` | `str \| None` | `None` | Mount prefix, may contain ``{tenant}``; ``None`` ⇒ default. |
| `view_wrapper` | `ViewWrapper \| None` | `None` | Called once per distinct view class; its result is registered for every route of that class, ``None`` skips them. |
