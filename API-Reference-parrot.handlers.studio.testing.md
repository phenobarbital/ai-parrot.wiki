# parrot.handlers.studio.testing

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/handlers/studio/testing/__init__.py)

Studio testing surface — test/ask, deterministic tool execute, tool
assignment (FEAT-467 TASK-2517).

Implements spec §3 Module 9:

    POST   /api/v1/astudio/agents/{name}/test/ask   — query a session-scoped
                                                        test instance (BYOK-aware)
    DELETE /api/v1/astudio/agents/{name}/test        — end the test session
    POST   /api/v1/astudio/tools/{slug}/execute      — deterministic tool call
    POST   /api/v1/astudio/agents/{name}/tools       — assign tools/toolkits
                                                        to the LIVE agent instance

Session-scoped test instances follow the proven ``BotConfigTestHandler``
pattern (``handlers/testing_handler.py``): ``manager.get_bot(name, new=True,
session_id=...)`` creates an isolated, expiring bot instance whose name is
stashed in the caller's session and reused across calls.

Package layout (oversize-module split, owner decision D1): the three views
live here with their verbs; request models, helpers, the shared mixin and the
ask / legacy / database-mode bodies are in ``_models.py`` / ``_helpers.py`` /
``_mixin.py`` / ``_ask.py`` / ``_legacy.py`` / ``_db.py``.

## Alias `LLMFactory`

Re-exported from [`parrot.clients.factory.LLMFactory`](API-Reference-parrot.clients.factory).

## Alias `SESSION_PREFIX`

Re-exported from [`parrot.handlers.studio.testing._models.SESSION_PREFIX`](API-Reference-parrot.handlers.studio.testing._models).

## Class `StudioTestingHandler`

``/api/v1/astudio/agents/{name}/test/ask`` and ``.../test``.

POST queries the session-scoped test instance (creating it on first
call); DELETE tears the session instance down.

### Method `StudioTestingHandler.post`

Query the test instance: Studio rows through ``manager.studio.use()`` (database mode), else legacy.

`post()`

### Method `StudioTestingHandler.delete`

End the test session: a Studio session entry is evicted from the runtime cache, else legacy.

`delete()`

## Class `StudioToolAssignHandler`

``POST /api/v1/astudio/agents/{name}/tools`` — assign tools/toolkits.

Mutates the LIVE agent instance's ``tool_manager`` (shared-instance
semantics — resolved in TASK-2517 scope). YAML persistence of toolkit
config is TASK-2518's concern; this endpoint always reports
``persisted: false``.

### Method `StudioToolAssignHandler.post`

`post()`

## Class `StudioToolExecuteHandler`

``POST /api/v1/astudio/tools/{slug}/execute`` — deterministic tool call.

### Method `StudioToolExecuteHandler.post`

`post()`

## Alias `TestAskRequest`

Re-exported from [`parrot.handlers.studio.testing._models.TestAskRequest`](API-Reference-parrot.handlers.studio.testing._models).

## Alias `ToolAssignRequest`

Re-exported from [`parrot.handlers.studio.testing._models.ToolAssignRequest`](API-Reference-parrot.handlers.studio.testing._models).

## Alias `ToolExecuteRequest`

Re-exported from [`parrot.handlers.studio.testing._models.ToolExecuteRequest`](API-Reference-parrot.handlers.studio.testing._models).

## Alias `ToolkitAssignEntry`

Re-exported from [`parrot.handlers.studio.testing._models.ToolkitAssignEntry`](API-Reference-parrot.handlers.studio.testing._models).

## Alias `resolve_class`

Re-exported from [`parrot.tools.discovery.resolve_class`](API-Reference-parrot.tools.discovery).

## Alias `resolve_user_api_key`

Re-exported from [`parrot.handlers.studio.byok.resolve_user_api_key`](API-Reference-parrot.handlers.studio.byok).
