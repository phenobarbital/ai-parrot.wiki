# parrot.handlers.toolkit_persistence_redis

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/handlers/toolkit_persistence_redis.py)

Per-user toolkit overrides in Redis (FEAT-878): ``TOOLKIT_OVERRIDES_STORE=redis`` (the default).

## Alias `RedisDocumentStore`

Re-exported from [`parrot.userstore.RedisDocumentStore`](API-Reference-parrot.userstore).

## Class `RedisToolkitOverrideStore`

``ToolkitConfigService`` methods over Redis; key (user_id, agent_id, slug).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `documents` | `RedisDocumentStore \| None` | `None` |  |

### Method `RedisToolkitOverrideStore.save`

Upsert (full replace) an override.

`save(override: UserToolkitOverride) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `override` | `UserToolkitOverride` |  |  |

### Method `RedisToolkitOverrideStore.load`

Load the valid overrides of one user and agent.

`load(user_id: str, agent_id: str) -> list[UserToolkitOverride]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |

Returns: `list[UserToolkitOverride]`

### Method `RedisToolkitOverrideStore.remove`

Delete an override and report whether it existed.

`remove(user_id: str, agent_id: str, slug: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `slug` | `str` |  |  |

Returns: `bool`

### Method `RedisToolkitOverrideStore.purge_agent`

Delete every user's override for ``agent_ref`` and return them.

`purge_agent(agent_ref: str) -> list[UserToolkitOverride]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_ref` | `str` |  |  |

Returns: `list[UserToolkitOverride]`

### Method `RedisToolkitOverrideStore.revision`

Return the latest ``updated_at`` or an empty string.

`revision(user_id: str, agent_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |

Returns: `str`

## Alias `USER_TOOLKIT_CONFIGS`

Re-exported from [`parrot.userstore.collections.USER_TOOLKIT_CONFIGS`](API-Reference-parrot.userstore.collections).

## Alias `UserToolkitOverride`

Re-exported from [`parrot.handlers.toolkit_persistence.UserToolkitOverride`](API-Reference-parrot.handlers.toolkit_persistence).

## Attribute `logger`
