# parrot.migrations.checks

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/migrations/checks.py)

SELECT-only migration inspection, shared by status, doctor and startup.

## Alias `MigrationFile`

Re-exported from [`parrot.migrations.models.MigrationFile`](API-Reference-parrot.migrations.models).

## Alias `MigrationItem`

Re-exported from [`parrot.migrations.models.MigrationItem`](API-Reference-parrot.migrations.models).

## Alias `MigrationReport`

Re-exported from [`parrot.migrations.models.MigrationReport`](API-Reference-parrot.migrations.models).

## Alias `MigrationSet`

Re-exported from [`parrot.migrations.models.MigrationSet`](API-Reference-parrot.migrations.models).

## Alias `load_migrations`

Re-exported from [`parrot.migrations.catalog.load_migrations`](API-Reference-parrot.migrations.catalog).

## Alias `render_sql`

Re-exported from [`parrot.migrations.catalog.render_sql`](API-Reference-parrot.migrations.catalog).

## Function `status`

Read selected ledger/check state without creating objects or taking a write lock.

`status(dsn: str, *, sets: tuple[MigrationSet, ...], connect_timeout: float = 5.0, statement_timeout: float = 60.0) -> MigrationReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `str` |  |  |
| `sets` | `tuple[MigrationSet, ...]` |  |  |
| `connect_timeout` | `float` | `5.0` |  |
| `statement_timeout` | `float` | `60.0` |  |

Returns: `MigrationReport`

## Function `verify_postconditions`

Return failed identities; every check must yield exactly one boolean column and row.

Callers must probe their owned target relations before calling this shared
executor.  It intentionally executes each packaged check as one complete
query and never attempts to infer relation names from SQL text.

`verify_postconditions(conn: 'asyncpg.Connection', migrations: tuple[MigrationFile, ...], *, schema: str, bots_table: str) -> tuple[str, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `'asyncpg.Connection'` |  |  |
| `migrations` | `tuple[MigrationFile, ...]` |  |  |
| `schema` | `str` |  |  |
| `bots_table` | `str` |  |  |

Returns: `tuple[str, ...]`
