# parrot.handlers.studio.byok

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/handlers/studio/byok.py)

BYOK — per-user LLM API keys (FEAT-467 TASK-2516).

Keys are persisted encrypted per-user via the existing navigator-session
AES-GCM vault (NOT Fernet — Fernet does not exist in this codebase),
following the ``CredentialsHandler`` storage discipline (``handlers/
credentials.py``): a session-vault hot copy plus a fire-and-forget
DocumentDB durable copy (collection ``"user_llm_keys"``). Keys are NEVER
returned in plaintext — GET only ever returns a masked preview.

## Alias `ByokKeyRequest`

Re-exported from [`parrot.handlers.studio.models.ByokKeyRequest`](API-Reference-parrot.handlers.studio.models).

## Attribute `COLLECTION`

## Alias `DocumentDb`

Re-exported from [`parrot.interfaces.documentdb.DocumentDb`](API-Reference-parrot.interfaces.documentdb).

## Attribute `SESSION_PREFIX`

## Alias `SUPPORTED_CLIENTS`

Re-exported from [`parrot.clients.factory.SUPPORTED_CLIENTS`](API-Reference-parrot.clients.factory).

## Alias `StudioBaseView`

Re-exported from [`parrot.handlers.studio._base.StudioBaseView`](API-Reference-parrot.handlers.studio._base).

## Alias `StudioError`

Re-exported from [`parrot.handlers.studio.models.StudioError`](API-Reference-parrot.handlers.studio.models).

## Class `StudioKeysHandler`

``/api/v1/astudio/keys`` and ``/api/v1/astudio/keys/{provider}``.

GET (masked list), POST (store — encrypted, session vault + DocumentDB
dual-write), DELETE (remove both copies).

### Method `StudioKeysHandler.get`

`get()`

### Method `StudioKeysHandler.post`

`post()`

### Method `StudioKeysHandler.delete`

`delete()`

## Function `active_byok_store`

The store BYOK_STORE selects: Postgres (registered at startup), core Redis store, or None for documentdb.

`active_byok_store(app: Any) -> Any | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  |  |

Returns: `Any | None`

## Alias `byok_store_setting`

Re-exported from [`parrot.auth.broker.byok_store_setting`](API-Reference-parrot.auth.broker).

## Alias `decrypt_credential`

Re-exported from [`parrot.security.credentials_utils.decrypt_credential`](API-Reference-parrot.security.credentials_utils).

## Alias `encrypt_credential`

Re-exported from [`parrot.security.credentials_utils.encrypt_credential`](API-Reference-parrot.security.credentials_utils).

## Alias `get_user_llm_key_store`

Re-exported from [`parrot.auth.broker.get_user_llm_key_store`](API-Reference-parrot.auth.broker).

## Alias `get_vault_keyring`

Re-exported from [`parrot.security.vault_utils.get_vault_keyring`](API-Reference-parrot.security.vault_utils).

## Alias `llm_key_context`

Re-exported from [`parrot.security.credentials_utils.llm_key_context`](API-Reference-parrot.security.credentials_utils).

## Alias `mask_api_key`

Re-exported from [`parrot.auth.broker.byok_redis.mask_api_key`](API-Reference-parrot.auth.broker.byok_redis).

## Function `resolve_user_api_key`

Resolve a user's stored BYOK API key for ``provider``.

Used by the Studio testing surface (FEAT-467 TASK-2517) to pass
``api_key=`` into ``LLMFactory.create(...)`` for test/ask runs.
Delegates to :class:`parrot.auth.broker._UserLLMKeyResolver` (the
SAME decrypt path this module's own GET uses) — this function takes
only ``app`` (no per-request session), so it reads the durable store
``BYOK_STORE`` selects (DocumentDB, or the Postgres store registered at
startup by ``ensure_studio_storage``); the session-vault hot copy is a per-request
fast path only reachable from inside a live Studio handler request
(see :class:`StudioKeysHandler`).

`resolve_user_api_key(app: Any, user_id: str, provider: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  | The aiohttp Application (unused directly today — accepted for signature stability / future app-scoped caching). |
| `user_id` | `str` |  | Session user id, as stored by :class:`StudioKeysHandler`. |
| `provider` | `str` |  | LLM provider id (normalized lowercase before lookup). |

Returns: `str | None` — The plaintext API key, or ``None`` if none is stored or the vault/DB is unavailable — callers pass this straight through to ``LLMFactory.create(..., api_key=api_key)``, whose own ``api_key =None`` default already falls back to the server's configured key.
