# parrot.auth.broker.byok_redis

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/auth/broker/byok_redis.py)

BYOK LLM keys in Redis (FEAT-878). Same AAD as DocumentDB/Postgres.

## Alias `RedisDocumentStore`

Re-exported from [`parrot.userstore.RedisDocumentStore`](API-Reference-parrot.userstore).

## Class `RedisUserLLMKeyStore`

Store sealed per-user LLM keys as Redis documents.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `documents` | `RedisDocumentStore \| None` | `None` |  |

### Method `RedisUserLLMKeyStore.get`

Return the decrypted key, or ``None`` when the key is absent.

`get(user_id: Any, provider: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `Any` |  |  |
| `provider` | `str` |  |  |

Returns: `str | None`

### Method `RedisUserLLMKeyStore.put`

Seal and upsert a key, retaining ``created_at`` on rotation.

`put(user_id: Any, provider: str, api_key: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `Any` |  |  |
| `provider` | `str` |  |  |
| `api_key` | `str` |  |  |

### Method `RedisUserLLMKeyStore.delete`

Remove a key and report whether it existed.

`delete(user_id: Any, provider: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `Any` |  |  |
| `provider` | `str` |  |  |

Returns: `bool`

### Method `RedisUserLLMKeyStore.list_masked`

Return provider previews sorted by provider without exposing key material.

`list_masked(user_id: Any) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `Any` |  |  |

Returns: `list[dict[str, Any]]`

## Alias `USER_LLM_KEYS`

Re-exported from [`parrot.userstore.collections.USER_LLM_KEYS`](API-Reference-parrot.userstore.collections).

## Alias `decrypt_credential`

Re-exported from [`parrot.security.credentials_utils.decrypt_credential`](API-Reference-parrot.security.credentials_utils).

## Alias `encrypt_credential`

Re-exported from [`parrot.security.credentials_utils.encrypt_credential`](API-Reference-parrot.security.credentials_utils).

## Alias `get_vault_keyring`

Re-exported from [`parrot.security.vault_utils.get_vault_keyring`](API-Reference-parrot.security.vault_utils).

## Alias `llm_key_context`

Re-exported from [`parrot.security.credentials_utils.llm_key_context`](API-Reference-parrot.security.credentials_utils).

## Function `mask_api_key`

Return a safe preview containing at most three leading and four trailing characters.

`mask_api_key(api_key: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `api_key` | `str` |  |  |

Returns: `str`
