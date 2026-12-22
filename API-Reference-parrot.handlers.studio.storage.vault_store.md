# parrot.handlers.studio.storage.vault_store

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/handlers/studio/storage/vault_store.py)

Vault credentials in Postgres (spec §2.10, M12). Same AAD as DocumentDB, so ciphertexts copy verbatim.

## Class `PgVaultCredentialStore`

``store`` / ``retrieve`` / ``delete`` with the signatures of ``vault_utils`` over the host pool.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pool` | `Any` |  |  |

### Method `PgVaultCredentialStore.store`

Seal and upsert; ``created_at`` survives a rewrite of the same ``(user_id, name)``.

`store(user_id: Any, vault_name: str, secret_params: dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `Any` |  |  |
| `vault_name` | `str` |  |  |
| `secret_params` | `dict[str, Any]` |  |  |

### Method `PgVaultCredentialStore.retrieve`

Open the credential. Raises ``KeyError`` when absent, like the DocumentDB path.

`retrieve(user_id: Any, vault_name: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `Any` |  |  |
| `vault_name` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `PgVaultCredentialStore.delete`

Hard-delete; absent is not an error.

`delete(user_id: Any, vault_name: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `Any` |  |  |
| `vault_name` | `str` |  |  |

### Method `PgVaultCredentialStore.list_credentials`

Return decryptable credentials for one user, skipping invalid rows.

`list_credentials(user_id: Any) -> dict[str, dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `Any` |  |  |

Returns: `dict[str, dict[str, Any]]`

### Method `PgVaultCredentialStore.exists`

Return whether a credential exists without decrypting it.

`exists(user_id: Any, vault_name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `Any` |  |  |
| `vault_name` | `str` |  |  |

Returns: `bool`

## Alias `credential_context`

Re-exported from [`parrot.security.credentials_utils.credential_context`](API-Reference-parrot.security.credentials_utils).

## Alias `decrypt_credential`

Re-exported from [`parrot.security.credentials_utils.decrypt_credential`](API-Reference-parrot.security.credentials_utils).

## Alias `encrypt_credential`

Re-exported from [`parrot.security.credentials_utils.encrypt_credential`](API-Reference-parrot.security.credentials_utils).

## Alias `get_vault_keyring`

Re-exported from [`parrot.security.vault_utils.get_vault_keyring`](API-Reference-parrot.security.vault_utils).

## Function `get_vault_store`

A new store over ``pool``, registered with core (one per app, so an app's cleanup only drops its own).

`get_vault_store(pool: Any) -> PgVaultCredentialStore`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pool` | `Any` |  |  |

Returns: `PgVaultCredentialStore`

## Attribute `logger`

## Function `register_vault_store`

Called by the server at startup when VAULT_STORE=postgres; read by core ``vault_utils``.

`register_vault_store(store: 'PgVaultCredentialStore | None') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `'PgVaultCredentialStore \| None'` |  |  |

## Function `release_vault_store`

Unregister ``store`` from core, but only while it is still the registered one.

`release_vault_store(store: 'PgVaultCredentialStore | None') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `'PgVaultCredentialStore \| None'` |  |  |

## Alias `set_vault_credential_store`

Re-exported from [`parrot.security.vault_utils.set_vault_credential_store`](API-Reference-parrot.security.vault_utils).
