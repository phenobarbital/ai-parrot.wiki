# parrot.handlers.models._encrypted_field

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-server/src/parrot/handlers/models/_encrypted_field.py)

Transparent authenticated encryption for postgres TEXT columns.

Used by :class:`UserBotModel` to seal/unseal ``mcp_config`` and ``tools_config``
blobs which may contain credentials. Reuses the vault key ring of
:mod:`parrot.security.credentials_utils`, so existing master keys cover this
table without further configuration.

Plaintext shape is JSON-serialisable (typically a list of dicts).

Each blob is sealed with envelope v2 and bound — through AEAD associated data —
to its ``(user_id, chatbot_id, field)`` tuple, so ciphertext substitution
between rows or columns fails authentication. Before FEAT-099 the binding was
an in-plaintext ``{"_v": 1, "_ctx": {...}, "v": ...}`` envelope (AAD was not
exposed then); those legacy blobs are converted by the offline migrator
(``navigator-vault migrate``), which verifies the old envelope before re-sealing.

## Attribute `LEGACY_ENVELOPE_VERSION`

## Attribute `USER_BOT_FIELDS`

## Attribute `USER_BOT_PURPOSE`

## Alias `decrypt_credential`

Re-exported from [`parrot.security.credentials_utils.decrypt_credential`](API-Reference-parrot.security.credentials_utils).

## Alias `encrypt_credential`

Re-exported from [`parrot.security.credentials_utils.encrypt_credential`](API-Reference-parrot.security.credentials_utils).

## Alias `get_vault_keyring`

Re-exported from [`parrot.security.vault_utils.get_vault_keyring`](API-Reference-parrot.security.vault_utils).

## Alias `normalize_user_id`

Re-exported from [`parrot.security.credentials_utils.normalize_user_id`](API-Reference-parrot.security.credentials_utils).

## Function `seal`

Encrypt a JSON-serialisable value bound to ``(user_id, chatbot_id, field)``.

The binding is the AEAD associated data, so a ciphertext moved to another
user, bot or column fails to open.

`seal(value: Any, *, user_id: int, chatbot_id: Any, field: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` |  | Anything JSON-serialisable. ``None`` / empty containers collapse to ``NULL`` to keep the column NULLable. |
| `user_id` | `int` |  | Owning user id; bound into the ciphertext. |
| `chatbot_id` | `Any` |  | Owning bot id (UUID, str, etc.); bound as ``str(chatbot_id)``. |
| `field` | `str` |  | Logical column name (``mcp_config`` / ``tools_config``). |

Returns: `Optional[str]` — Base64 ciphertext string, or ``None`` for empty values.

Raises:

- `RuntimeError` — If the vault keys are not configured.
- `ValueError` — If ``field`` or ``chatbot_id`` is invalid.

## Function `unseal`

Decrypt a base64 ciphertext string bound to the expected context.

`unseal(blob: Optional[str], *, user_id: int, chatbot_id: Any, field: str) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `blob` | `Optional[str]` |  | Base64 ciphertext string from the database, or ``None``. |
| `user_id` | `int` |  | Expected owning user id. |
| `chatbot_id` | `Any` |  | Expected owning bot id. |
| `field` | `str` |  | Expected logical column name. |

Returns: `Any` — Original plaintext value, or ``None`` if ``blob`` is empty / NULL.

Raises:

- `ValueError` — If the ciphertext does not belong to this
``(user_id, chatbot_id, field)`` tuple, or is a legacy blob that
has not been migrated yet.
- `RuntimeError` — If the vault keys are not configured.

## Function `unwrap_legacy_envelope`

Verify a legacy ``_ctx`` envelope and return the inner value's bytes.

Used by the migration target: a legacy blob that was already substituted
between rows/columns must not be legitimised as a v2 ciphertext.

`unwrap_legacy_envelope(plaintext: bytes, *, user_id: Any, chatbot_id: Any, field: str) -> bytes`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plaintext` | `bytes` |  | Decrypted v1 plaintext (orjson-encoded envelope). |
| `user_id` | `Any` |  | Row's user id. |
| `chatbot_id` | `Any` |  | Row's bot id. |
| `field` | `str` |  | Column being migrated. |

Returns: `bytes` — orjson bytes of ``{"v": <original value>}`` ready to be re-sealed.

Raises:

- `ValueError` — If the envelope is missing, unsupported, or its context
does not match the row.

## Function `user_bot_context`

Context binding one sealed column of one user bot.

`user_bot_context(user_id: Any, chatbot_id: Any, field: str) -> VaultContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `Any` |  | Owning user id. |
| `chatbot_id` | `Any` |  | Owning bot id (UUID or str; encoded as ``str``). |
| `field` | `str` |  | ``mcp_config`` or ``tools_config``. |

Returns: `VaultContext`

Raises:

- `ValueError` — On an unknown field or a missing bot id.
