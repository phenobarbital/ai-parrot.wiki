# parrot.handlers.models.vault_target

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-server/src/parrot/handlers/models/vault_target.py)

Vault protected target for ``users_bots`` sealed columns (FEAT-099).

Lives under ``parrot.handlers.models`` (next to the model it protects) because
the ``parrot`` namespace is shared: ``parrot.vault_targets`` already belongs to
the ai-parrot package (DocumentDB collections).

``UserBotModel`` seals ``mcp_config`` and ``tools_config`` with envelope v2
bound to ``(user_id, chatbot_id, field)``. This target lets
``navigator-vault`` rotate those columns and migrate the legacy in-plaintext
``_ctx`` envelopes: :meth:`UsersBotsTarget.legacy_unwrap` verifies the old
context before the value is re-sealed, so a blob that was already substituted
between rows or columns fails instead of being legitimised.

Quarantine disables the bot (``enabled = false``) and leaves its sealed
columns untouched, so a restore can bring them back.

## Alias `PARROT_SCHEMA`

Re-exported from [`parrot.conf.PARROT_SCHEMA`](API-Reference-parrot.conf).

## Alias `USER_BOT_FIELDS`

Re-exported from [`parrot.handlers.models._encrypted_field.USER_BOT_FIELDS`](API-Reference-parrot.handlers.models._encrypted_field).

## Alias `USER_BOT_PURPOSE`

Re-exported from [`parrot.handlers.models._encrypted_field.USER_BOT_PURPOSE`](API-Reference-parrot.handlers.models._encrypted_field).

## Class `UsersBotsTarget`

Sealed columns of ``<PARROT_SCHEMA>.users_bots``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `db_pool` | `Any` |  |  |
| `schema` | `str` | `PARROT_SCHEMA` |  |

### Method `UsersBotsTarget.context_for`

Same context the model seals with (``user_bot_context``).

`context_for(row: Any, field: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `row` | `Any` |  |  |
| `field` | `str` |  |  |

### Method `UsersBotsTarget.context_value`

`context_value(column: str, value: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `column` | `str` |  |  |
| `value` | `Any` |  |  |

Returns: `Any`

### Method `UsersBotsTarget.pk_from_json`

``chatbot_id`` is a UUID.

`pk_from_json(value: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` |  |  |

Returns: `Any`

### Method `UsersBotsTarget.state_from_json`

``enabled`` is a boolean.

`state_from_json(column: str, value: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `column` | `str` |  |  |
| `value` | `Any` |  |  |

Returns: `Any`

### Method `UsersBotsTarget.legacy_unwrap`

Verify the legacy ``_ctx`` envelope of a v1 blob before re-sealing.

`legacy_unwrap(field: str, plaintext: bytes, row: Any) -> bytes`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `field` | `str` |  |  |
| `plaintext` | `bytes` |  |  |
| `row` | `Any` |  |  |

Returns: `bytes`

Raises:

- `ValueError` — If the envelope is missing/unsupported or its context
does not match the row being migrated.

## Function `factory`

Entry-point factory: uses ``parrot_db_pool`` when present, else ``db_pool``.

`factory(resources: Mapping[str, Any]) -> Optional[UsersBotsTarget]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `resources` | `Mapping[str, Any]` |  |  |

Returns: `Optional[UsersBotsTarget]` — Target, or ``None`` when no PostgreSQL pool is configured.

## Alias `normalize_user_id`

Re-exported from [`parrot.security.credentials_utils.normalize_user_id`](API-Reference-parrot.security.credentials_utils).

## Alias `unwrap_legacy_envelope`

Re-exported from [`parrot.handlers.models._encrypted_field.unwrap_legacy_envelope`](API-Reference-parrot.handlers.models._encrypted_field).

## Alias `user_bot_context`

Re-exported from [`parrot.handlers.models._encrypted_field.user_bot_context`](API-Reference-parrot.handlers.models._encrypted_field).
