# parrot.handlers.config_handler

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/handlers/config_handler.py)

REST API Handler for BotConfig Management.

Provides CRUD endpoints for managing agent configurations
via the AgentRegistry and BotConfigStorage (Redis).

## Alias `AgentKind`

Re-exported from [`parrot.registry.AgentKind`](API-Reference-parrot.registry).

## Alias `AgentRegistry`

Re-exported from [`parrot.registry.AgentRegistry`](API-Reference-parrot.registry).

## Alias `BotConfig`

Re-exported from [`parrot.registry.BotConfig`](API-Reference-parrot.registry).

## Class `BotConfigHandler`

REST API Handler for BotConfig CRUD operations.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `registry` | `AgentRegistry` | Get AgentRegistry from the app. |
| `storage` | `BotConfigStorage` | Get BotConfigStorage from the app. |

### Method `BotConfigHandler.get`

GET handler.

- ``/config/{agent_name}`` → single agent config
- ``/config`` → list all (optionally ``?category=X``)

`get() -> web.Response`

Returns: `web.Response`

### Method `BotConfigHandler.post`

Update an existing agent config.

Body: full BotConfig JSON.
Query: ``?persist=file`` to write YAML instead of Redis.

`post() -> web.Response`

Returns: `web.Response`

### Method `BotConfigHandler.put`

Insert a new agent config into Redis and register in runtime.

Body: full BotConfig JSON. Remote kinds (a2a / squawk) are registered with
``AgentRegistry.register_remote`` (no factory) and keep ``file_path`` ``redis``;
a failed remote registration answers 500, never a silent 201.

`put() -> web.Response`

Returns: `web.Response`

### Method `BotConfigHandler.delete`

Delete a Redis-backed agent config.

File-based configs cannot be deleted via this endpoint.

`delete() -> web.Response`

Returns: `web.Response`

### Method `BotConfigHandler.patch`

Partially update fields on an existing agent config.

Body: JSON with fields to merge (e.g. ``{"priority": 5}``). A registered remote
(a2a / squawk) entry is re-registered with ``AgentRegistry.register_remote``,
keeping its ``file_path``; a failed re-registration answers 500.

`patch() -> web.Response`

Returns: `web.Response`

## Alias `BotConfigStorage`

Re-exported from [`parrot.registry.BotConfigStorage`](API-Reference-parrot.registry).

## Alias `BotMetadata`

Re-exported from [`parrot.registry.BotMetadata`](API-Reference-parrot.registry).
