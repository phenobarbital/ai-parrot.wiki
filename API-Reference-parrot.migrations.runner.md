# parrot.migrations.runner

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/migrations/runner.py)

Explicit deployment-time upgrades and verified adoption.

## Alias `MigrationFile`

Re-exported from [`parrot.migrations.models.MigrationFile`](API-Reference-parrot.migrations.models).

## Alias `MigrationItem`

Re-exported from [`parrot.migrations.models.MigrationItem`](API-Reference-parrot.migrations.models).

## Alias `MigrationReport`

Re-exported from [`parrot.migrations.models.MigrationReport`](API-Reference-parrot.migrations.models).

## Alias `MigrationSet`

Re-exported from [`parrot.migrations.models.MigrationSet`](API-Reference-parrot.migrations.models).

## Function `baseline`

Verify and stamp an explicit prefix without executing any body SQL.

`baseline(dsn: str, *, migration_set: MigrationSet, through: int, connect_timeout: float = 5.0, lock_timeout: float = 30.0, statement_timeout: float = 60.0) -> MigrationReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `str` |  |  |
| `migration_set` | `MigrationSet` |  |  |
| `through` | `int` |  |  |
| `connect_timeout` | `float` | `5.0` |  |
| `lock_timeout` | `float` | `30.0` |  |
| `statement_timeout` | `float` | `60.0` |  |

Returns: `MigrationReport`

## Alias `load_migrations`

Re-exported from [`parrot.migrations.catalog.load_migrations`](API-Reference-parrot.migrations.catalog).

## Alias `render_sql`

Re-exported from [`parrot.migrations.catalog.render_sql`](API-Reference-parrot.migrations.catalog).

## Function `upgrade`

Apply ordered bodies and ledger records atomically under a bounded session lock.

`upgrade(dsn: str, *, sets: tuple[MigrationSet, ...], fail_fast: bool = False, reapply_changed: bool = False, connect_timeout: float = 5.0, lock_timeout: float = 30.0, statement_timeout: float = 60.0) -> MigrationReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `str` |  |  |
| `sets` | `tuple[MigrationSet, ...]` |  |  |
| `fail_fast` | `bool` | `False` |  |
| `reapply_changed` | `bool` | `False` |  |
| `connect_timeout` | `float` | `5.0` |  |
| `lock_timeout` | `float` | `30.0` |  |
| `statement_timeout` | `float` | `60.0` |  |

Returns: `MigrationReport`

## Alias `verify_postconditions`

Re-exported from [`parrot.migrations.checks.verify_postconditions`](API-Reference-parrot.migrations.checks).
