# parrot.handlers.mcp_persistence_redis

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/handlers/mcp_persistence_redis.py)

Per-user MCP server configs in Redis (FEAT-878): ``MCP_CONFIGS_STORE=redis`` (the default).

## Alias `RedisDocumentStore`

Re-exported from [`parrot.userstore.RedisDocumentStore`](API-Reference-parrot.userstore).

## Class `RedisMCPConfigStore`

Same semantics as MCPPersistenceService on DocumentDB: soft delete, created_at on insert only.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `documents` | `RedisDocumentStore \| None` | `None` |  |

### Method `RedisMCPConfigStore.save`

Upsert a configuration while preserving its original creation time.

`save(config: UserMCPServerConfig) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `UserMCPServerConfig` |  |  |

### Method `RedisMCPConfigStore.load`

Load active configs only, skipping malformed documents with a warning.

`load(user_id: str, agent_id: str) -> list[UserMCPServerConfig]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |

Returns: `list[UserMCPServerConfig]`

### Method `RedisMCPConfigStore.remove`

Soft delete a configuration, returning ``False`` when it is absent.

`remove(user_id: str, agent_id: str, server_name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `server_name` | `str` |  |  |

Returns: `bool`

## Alias `USER_MCP_CONFIGS`

Re-exported from [`parrot.userstore.collections.USER_MCP_CONFIGS`](API-Reference-parrot.userstore.collections).

## Alias `UserMCPServerConfig`

Re-exported from [`parrot.mcp.registry.UserMCPServerConfig`](API-Reference-parrot.mcp.registry).

## Attribute `logger`
