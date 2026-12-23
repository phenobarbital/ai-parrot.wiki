# parrot.migrations.cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/migrations/cli.py)

Migration commands in the active Python environment.

## Alias `MigrationConfigurationError`

Re-exported from [`parrot.migrations.models.MigrationConfigurationError`](API-Reference-parrot.migrations.models).

## Alias `MigrationReport`

Re-exported from [`parrot.migrations.models.MigrationReport`](API-Reference-parrot.migrations.models).

## Alias `MigrationSet`

Re-exported from [`parrot.migrations.models.MigrationSet`](API-Reference-parrot.migrations.models).

## Alias `PARROT_ADMIN_DSN`

Re-exported from [`parrot.conf.PARROT_ADMIN_DSN`](API-Reference-parrot.conf).

## Alias `PARROT_SCHEMA`

Re-exported from [`parrot.conf.PARROT_SCHEMA`](API-Reference-parrot.conf).

## Function `baseline_command`

Verify and record one explicit prefix without executing bodies.

`baseline_command(set_name: str, through: int, dsn: str | None, connect_timeout: float, lock_timeout: float, statement_timeout: float) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `set_name` | `str` |  |  |
| `through` | `int` |  |  |
| `dsn` | `str \| None` |  |  |
| `connect_timeout` | `float` |  |  |
| `lock_timeout` | `float` |  |  |
| `statement_timeout` | `float` |  |  |

## Alias `default_dsn`

Re-exported from [`parrot.conf.default_dsn`](API-Reference-parrot.conf).

## Attribute `logger`

## Function `migration_group`

Manage database schemas; self update updates software instead.

`migration_group() -> None`

## Function `new_command`

Create a source body/check pair locally; dsn is accepted but unused.

`new_command(set_name: str, name: str, directory: Path, dsn: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `set_name` | `str` |  |  |
| `name` | `str` |  |  |
| `directory` | `Path` |  |  |
| `dsn` | `str \| None` |  |  |

## Function `resolve_dsn`

Resolve mode-specific precedence; configuration failures map to exit 3.

`resolve_dsn(explicit: str | None, *, mutating: bool) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `explicit` | `str \| None` |  |  |
| `mutating` | `bool` |  |  |

Returns: `str`

## Function `status_command`

Report selected catalog and schema state without writes.

`status_command(set_names: tuple[str, ...], all_sets: bool, dsn: str | None, connect_timeout: float, statement_timeout: float) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `set_names` | `tuple[str, ...]` |  |  |
| `all_sets` | `bool` |  |  |
| `dsn` | `str \| None` |  |  |
| `connect_timeout` | `float` |  |  |
| `statement_timeout` | `float` |  |  |

## Function `upgrade_command`

Apply pending files; changed files require explicit repair.

`upgrade_command(set_names: tuple[str, ...], all_sets: bool, dsn: str | None, fail_fast: bool, reapply_changed: bool, connect_timeout: float, lock_timeout: float, statement_timeout: float) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `set_names` | `tuple[str, ...]` |  |  |
| `all_sets` | `bool` |  |  |
| `dsn` | `str \| None` |  |  |
| `fail_fast` | `bool` |  |  |
| `reapply_changed` | `bool` |  |  |
| `connect_timeout` | `float` |  |  |
| `lock_timeout` | `float` |  |  |
| `statement_timeout` | `float` |  |  |
