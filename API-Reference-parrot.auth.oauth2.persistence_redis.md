# parrot.auth.oauth2.persistence_redis

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/auth/oauth2/persistence_redis.py)

OAuth2 ``users_integrations`` persistence in Redis (FEAT-878).

## Alias `RedisDocumentStore`

Re-exported from [`parrot.userstore.RedisDocumentStore`](API-Reference-parrot.userstore).

## Class `RedisUsersIntegrationStore`

Redis twin of the four ``parrot.auth.oauth2.persistence`` functions.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `documents` | `RedisDocumentStore \| None` | `None` |  |

### Method `RedisUsersIntegrationStore.upsert`

Upsert an integration using its user and provider composite key.

`upsert(row: UsersIntegrationRow) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `row` | `UsersIntegrationRow` |  |  |

### Method `RedisUsersIntegrationStore.get`

Return one integration, or ``None`` when it is absent.

`get(user_id: str, provider: str) -> UsersIntegrationRow | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `provider` | `str` |  |  |

Returns: `UsersIntegrationRow | None`

### Method `RedisUsersIntegrationStore.delete`

Delete one integration, treating an absent record as a no-op.

`delete(user_id: str, provider: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `provider` | `str` |  |  |

### Method `RedisUsersIntegrationStore.list`

Return valid integrations for a user, logging and skipping invalid documents.

`list(user_id: str) -> list[UsersIntegrationRow]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |

Returns: `list[UsersIntegrationRow]`

## Alias `USERS_INTEGRATIONS`

Re-exported from [`parrot.userstore.collections.USERS_INTEGRATIONS`](API-Reference-parrot.userstore.collections).

## Alias `UsersIntegrationRow`

Re-exported from [`parrot.auth.oauth2.models.UsersIntegrationRow`](API-Reference-parrot.auth.oauth2.models).

## Attribute `logger`
