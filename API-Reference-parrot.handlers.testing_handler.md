# parrot.handlers.testing_handler

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-server/src/parrot/handlers/testing_handler.py)

REST API Handler for Agent Configuration Testing.

Provides session-based agent testing via PUT/POST/DELETE.

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Class `BotConfigTestHandler`

Handler for testing agent configurations via ephemeral sessions.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `manager` | `'BotManager'` | Get BotManager from the app. |

### Method `BotConfigTestHandler.put`

Create a test agent and store it in the user session.

Returns 201 with the agent name on success.

`put() -> web.Response`

Returns: `web.Response`

### Method `BotConfigTestHandler.post`

Send a query to the test agent stored in the session.

Body: ``{"query": "your question here"}``

`post() -> web.Response`

Returns: `web.Response`

### Method `BotConfigTestHandler.delete`

Stop the test session and remove the temporary agent.

`delete() -> web.Response`

Returns: `web.Response`

## Alias `BotManager`

Re-exported from [`parrot.manager.BotManager`](API-Reference-parrot.manager).

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Attribute `SESSION_PREFIX`

## Alias `with_request_caller`

Re-exported from [`parrot.handlers.caller_context.with_request_caller`](API-Reference-parrot.handlers.caller_context).
