# parrot.handlers.studio.storage.secrets_copy

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-server/src/parrot/handlers/studio/storage/secrets_copy.py)

One-shot DocumentDB → Postgres copy of Studio secrets (spec §2.10). Ciphertexts copied verbatim.

``STUDIO_PG_DSN=<dsn> python -m parrot.handlers.studio.storage.secrets_copy [--dry-run] [--overwrite] [--byok] [--vault]
[--overrides]`` (no collection flag = all three). The DSN comes from the environment, never argv (argv shows up in
process listings). The default is INSERT-ONLY (``ON CONFLICT DO NOTHING``): rows already in Postgres are never touched, so
a re-run after cutover cannot clobber newer user edits. ``--overwrite`` updates an existing row only when the source
``updated_at`` is strictly newer. Every BYOK key and vault credential is opened (read-only) with the keyring, in a dry-run
as in a real run, so both report the same ``failed`` count. The report holds counts only; no value or DSN is ever logged.

## Attribute `BYOK_COLLECTION`

## Attribute `DSN_ENV`

## Alias `OVERRIDES_COLLECTION`

Re-exported from [`parrot.handlers.toolkit_persistence.COLLECTION`](API-Reference-parrot.handlers.toolkit_persistence).

## Alias `UserToolkitOverride`

Re-exported from [`parrot.handlers.toolkit_persistence.UserToolkitOverride`](API-Reference-parrot.handlers.toolkit_persistence).

## Alias `VAULT_CRED_COLLECTION`

Re-exported from [`parrot.security.vault_utils.VAULT_CRED_COLLECTION`](API-Reference-parrot.security.vault_utils).

## Function `copy_secrets`

Copy the selected DocumentDB collections into Postgres; returns per-collection counts, ``skipped``, ``failed``.

Insert-only unless ``overwrite`` (then an existing row is updated only by a strictly newer source ``updated_at``);
``skipped`` counts documents left untouched for that reason. ``dry_run`` writes nothing but opens every key and
credential, so it reports the ``failed`` count a real run would. ``source`` is an async context manager yielding an
object with ``read(collection, query)`` (default: ``DocumentDb()``).

`copy_secrets(pool: Any, *, byok: bool, vault: bool, overrides: bool, dry_run: bool, overwrite: bool = False, source: Any = None) -> dict[str, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pool` | `Any` |  |  |
| `byok` | `bool` |  |  |
| `vault` | `bool` |  |  |
| `overrides` | `bool` |  |  |
| `dry_run` | `bool` |  |  |
| `overwrite` | `bool` | `False` |  |
| `source` | `Any` | `None` |  |

Returns: `dict[str, int]`

## Alias `credential_context`

Re-exported from [`parrot.security.credentials_utils.credential_context`](API-Reference-parrot.security.credentials_utils).

## Alias `decrypt_credential`

Re-exported from [`parrot.security.credentials_utils.decrypt_credential`](API-Reference-parrot.security.credentials_utils).

## Alias `get_vault_keyring`

Re-exported from [`parrot.security.vault_utils.get_vault_keyring`](API-Reference-parrot.security.vault_utils).

## Alias `llm_key_context`

Re-exported from [`parrot.security.credentials_utils.llm_key_context`](API-Reference-parrot.security.credentials_utils).

## Attribute `logger`

## Function `main`

CLI entry point; exit 1 when any document failed, 2 on a usage error (``--dsn`` given or no DSN in env).

`main(argv: list[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `list[str] \| None` | `None` |  |

Returns: `int`
