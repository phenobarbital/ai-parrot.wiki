# parrot.migrations.catalog

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/migrations/catalog.py)

Deterministic migration discovery, loading, rendering and local authoring.

Migration SQL may use only ``{schema}`` and ``{bots_table}`` replacement
tokens.  Both are identifier contexts: callers replace them with PostgreSQL
quoted identifiers, while JSON braces and all other SQL text remain literal.

## Alias `MigrationConfigurationError`

Re-exported from [`parrot.migrations.models.MigrationConfigurationError`](API-Reference-parrot.migrations.models).

## Alias `MigrationFile`

Re-exported from [`parrot.migrations.models.MigrationFile`](API-Reference-parrot.migrations.models).

## Alias `MigrationSet`

Re-exported from [`parrot.migrations.models.MigrationSet`](API-Reference-parrot.migrations.models).

## Function `discover_sets`

Load sorted parrot.migrations entry points; reject ambiguous providers.

`discover_sets() -> tuple[MigrationSet, ...]`

Returns: `tuple[MigrationSet, ...]`

## Function `load_migrations`

Validate contiguous body/check pairs and checksum their exact UTF-8 bytes.

`load_migrations(migration_set: MigrationSet) -> tuple[MigrationFile, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `migration_set` | `MigrationSet` |  |  |

Returns: `tuple[MigrationFile, ...]`

## Function `render_sql`

Replace exact configured identifier tokens while preserving JSON braces.

`render_sql(sql: str, *, schema: str, bots_table: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sql` | `str` |  |  |
| `schema` | `str` |  |  |
| `bots_table` | `str` |  |  |

Returns: `str`

## Function `scaffold`

Exclusively create the next body/check pair in an explicit source directory.

`scaffold(set_name: str, name: str, *, directory: Path) -> tuple[Path, Path]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `set_name` | `str` |  |  |
| `name` | `str` |  |  |
| `directory` | `Path` |  |  |

Returns: `tuple[Path, Path]`
