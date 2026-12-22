# parrot.handlers.agents.users

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/handlers/agents/users.py)

HTTP handler for user-defined bots — ``/api/v1/user_agents``.

``mcp_config`` and ``tools_config`` may carry credentials. They are stored as
AES-GCM encrypted blobs (transparent to the handler via ``UserBotModel``
accessors) and credential-shaped keys are redacted on GET responses.

## Class `UserAgentHandler`

CRUD handler for per-user bots.

### Method `UserAgentHandler.post_init`

`post_init(*args, **kwargs)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

### Method `UserAgentHandler.put`

Create a new user bot.

`put()`

### Method `UserAgentHandler.patch`

`patch()`

### Method `UserAgentHandler.get`

`get()`

### Method `UserAgentHandler.delete`

`delete()`

## Alias `UserBotModel`

Re-exported from [`parrot.handlers.models.UserBotModel`](API-Reference-parrot.handlers.models).
