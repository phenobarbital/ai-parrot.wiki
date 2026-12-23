# parrot.userstore.checks

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/userstore/checks.py)

FEAT-878 startup checks for user-store configuration and Redis durability.

## Alias `SWITCHES`

Re-exported from [`parrot.userstore.settings.SWITCHES`](API-Reference-parrot.userstore.settings).

## Alias `UserStoreMisconfigured`

Re-exported from [`parrot.userstore.settings.UserStoreMisconfigured`](API-Reference-parrot.userstore.settings).

## Alias `close_user_store_redis`

Re-exported from [`parrot.userstore.settings.close_user_store_redis`](API-Reference-parrot.userstore.settings).

## Alias `get_user_store_redis`

Re-exported from [`parrot.userstore.settings.get_user_store_redis`](API-Reference-parrot.userstore.settings).

## Function `install_user_store_hooks`

Validate user-store settings and install diagnostics and cleanup hooks once.

`install_user_store_hooks(app: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  | Mutable aiohttp-compatible application. |

## Alias `redis_url`

Re-exported from [`parrot.userstore.settings.redis_url`](API-Reference-parrot.userstore.settings).

## Alias `resolve_store_backend`

Re-exported from [`parrot.userstore.settings.resolve_store_backend`](API-Reference-parrot.userstore.settings).

## Function `run_user_store_diagnostics`

Log Redis availability and durability warnings without raising.

`run_user_store_diagnostics(logger: logging.Logger | None = None) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `logger` | `logging.Logger \| None` | `None` | Optional logger to receive diagnostic messages. |

Returns: `list[str]` — Warning messages emitted by the diagnostic.

## Alias `validate_user_store_settings`

Re-exported from [`parrot.userstore.settings.validate_user_store_settings`](API-Reference-parrot.userstore.settings).
