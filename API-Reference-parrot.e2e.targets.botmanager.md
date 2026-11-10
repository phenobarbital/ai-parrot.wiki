# parrot.e2e.targets.botmanager

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-server/src/parrot/e2e/targets/botmanager.py)

`botmanager` minimal target adapter (FEAT-581, M4).

Implements spec §3 "M4"'s ``parrot.e2e.targets.botmanager`` factory, per
spec §2 "Target and Authentication Design":

    botmanager minimal | New library-owned entry point follows the docker
    example; disables registry/database bots and crews explicitly. Real
    navigator-session Redis storage, ``/healthz``, protected fixture
    session probe and a selected real API route.

The launched child is a real, library-owned aiohttp entry point — the same
minimal pattern ``docker/integrations/server.py`` uses (a bare
``web.Application`` plus ``BotManager().setup(app)``), never the full
company webserver (``run.py``). :meth:`_BotManagerAdapter.prepare` never
spawns anything itself; it only returns a validated
:class:`~parrot.e2e.targets.base.LaunchSpec` invoking this module's own
:func:`run_app_entrypoint` inside the child, via the same
``sys.executable -c "..."`` bootstrap technique
:mod:`parrot.e2e.targets.mcp` already uses.

This module deliberately never imports ``parrot.manager.manager``/
``navigator_session`` at module level — only from inside
:func:`run_app_entrypoint` and the route handlers it wires up, all of which
only ever run *inside* the launched child's own process. Importing anything
under ``parrot.tools`` (which ``BotManager`` transitively pulls in, via
``parrot.bots.agent``/``AbstractTool``) calls ``uvloop.install()``, silently
replacing the *global* asyncio event loop policy out from under an
already-running loop — verified independently by TASK-3529 for the sibling
``mcp-toolkit``/``mcp-stdio`` adapters (see that module's own docstring/
``_MCPStdioAdapter.prepare`` note) and just as real a hazard here: the
E2E harness's own process (this module's ``prepare()``/``ready()`` side)
must never trigger it.

The authenticated fixture session/route payload below is the frozen,
verified contract from ``sdd/state/FEAT-581/research/session.md`` (TASK-3518,
Selected Contract §6) — not a guess:

1. Isolate ``navconfig``/``navigator_session`` config resolution by setting
   ``SITE_ROOT`` (pointed at an isolated per-run directory with an empty
   ``env/`` subdirectory) *and* ``REDIS_HOST``/``REDIS_PORT``/``SESSION_DB``
   in the child's environment *before* it starts — the three Redis
   variables alone are not sufficient in this repository, because
   ``navconfig``'s ``Kardex._mapping_`` (populated from the checked-in
   ``env/.env``) silently wins over ``os.environ`` unless ``SITE_ROOT`` is
   also isolated (session.md §2.2-§2.3).
2. ``SessionHandler(storage="redis", name="csrf_secure", use_cookies=True,
   secure=False)`` — ``use_cookies`` defaults to ``False`` and must be passed
   explicitly; ``name`` is pinned because the library default cookie name
   changed in navigator-session 1.1.0.
3. The frozen synthetic user payload: ``{"user_id": "e2e-test-user-3518",
   "email": "e2e-3518@test.local"}``, identity key value
   ``"e2e-test-user-3518"``.
4. ``BotManager.get_user_bot()`` never reads the session cookie on its own
   (its own ``get_session(request)`` call defaults to ``ignore_cookie=True``).
   The protected fixture route calls ``get_session(request,
   ignore_cookie=False)`` itself first and re-populates
   ``request[SESSION_KEY]``/``request[SESSION_ID]`` before delegating.
5. Invalid-cookie denial requires an explicit ``try/except RuntimeError``
   around that call — the library raises rather than returning ``None`` on
   a malformed cookie.
6. The minimal profile has no database configured (``enable_database_bots=
   False``); ``BotManager._fetch_user_bot_model`` (the one DB-touching leaf
   method ``get_user_bot()`` calls) is replaced, at the instance level, with
   a fixture stub returning ``None`` — the exact, disclosed scope boundary
   session.md §3.2 selected ("DB access is out of this task's Scope"), not
   a hidden monkeypatch of anything session/auth-related.

## Function `build_botmanager_adapter`

Build the `botmanager` target adapter.

`build_botmanager_adapter() -> _BotManagerAdapter`

Returns: `_BotManagerAdapter` — A fresh :class:`_BotManagerAdapter` with an empty endpoint table.

## Function `run_app_entrypoint`

Boot this run's private Redis, then serve the minimal BotManager app.

The real, synchronous child-process bootstrap invoked by
:meth:`_BotManagerAdapter.prepare`'s own :data:`_BOOTMANAGER_BOOTSTRAP`
script. Spawns the private, persistence-disabled Redis instance first
(never the operator's shared Redis), then blocks serving the app via
``web.run_app`` — the same call ``docker/integrations/server.py`` uses.
The Redis child is torn down in ``finally`` on any exit path; it is
also directly reachable by the supervisor's own ``killpg`` (this
process's own process group), since it is never given its own session.

`run_app_entrypoint() -> None`
