# parrot.integrations.telegram.mcp_persistence_redis

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-integrations/src/parrot/integrations/telegram/mcp_persistence_redis.py)

Telegram /add_mcp configs in Redis (FEAT-878): ``TELEGRAM_MCP_STORE=redis`` (the default).

## Alias `RedisDocumentStore`

Re-exported from [`parrot.userstore.RedisDocumentStore`](API-Reference-parrot.userstore).

## Class `RedisTelegramMCPStore`

Same semantics as TelegramMCPPersistenceService on DocumentDB: soft delete, created_at on insert only.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `documents` | `RedisDocumentStore \| None` | `None` |  |

### Method `RedisTelegramMCPStore.save`

Upsert one active Telegram MCP configuration.

`save(user_id: str, name: str, params: TelegramMCPPublicParams, vault_credential_name: Optional[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `name` | `str` |  |  |
| `params` | `TelegramMCPPublicParams` |  |  |
| `vault_credential_name` | `Optional[str]` |  |  |

### Method `RedisTelegramMCPStore.list`

Return all valid active configurations for a Telegram user.

`list(user_id: str) -> List[UserTelegramMCPConfig]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |

Returns: `List[UserTelegramMCPConfig]`

### Method `RedisTelegramMCPStore.read_one`

Return one active configuration, or ``None`` when absent or malformed.

`read_one(user_id: str, name: str) -> Optional[UserTelegramMCPConfig]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `name` | `str` |  |  |

Returns: `Optional[UserTelegramMCPConfig]`

### Method `RedisTelegramMCPStore.remove`

Soft delete; returns ``(found, vault_credential_name)``.

`remove(user_id: str, name: str) -> tuple[bool, Optional[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `name` | `str` |  |  |

Returns: `tuple[bool, Optional[str]]`

## Alias `TELEGRAM_USER_MCP_CONFIGS`

Re-exported from [`parrot.userstore.collections.TELEGRAM_USER_MCP_CONFIGS`](API-Reference-parrot.userstore.collections).

## Alias `TelegramMCPPublicParams`

Re-exported from [`parrot.integrations.telegram.mcp_persistence.TelegramMCPPublicParams`](API-Reference-parrot.integrations.telegram.mcp_persistence).

## Alias `UserTelegramMCPConfig`

Re-exported from [`parrot.integrations.telegram.mcp_persistence.UserTelegramMCPConfig`](API-Reference-parrot.integrations.telegram.mcp_persistence).

## Attribute `logger`
