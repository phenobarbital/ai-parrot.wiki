# parrot.server.migrations.providers

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/server/migrations/providers.py)

Fixed navigator ownership for optional server sets.

## Alias `MigrationSet`

Re-exported from [`parrot.migrations.models.MigrationSet`](API-Reference-parrot.migrations.models).

## Function `crew_definitions_set`

Own navigator.crew_definitions only.

`crew_definitions_set() -> MigrationSet`

Returns: `MigrationSet`

## Function `data_catalog_set`

Own navigator.data_catalog only.

`data_catalog_set() -> MigrationSet`

Returns: `MigrationSet`

## Function `metric_definitions_set`

Own navigator.metric_definitions only.

`metric_definitions_set() -> MigrationSet`

Returns: `MigrationSet`

## Function `recipes_set`

Own navigator.infographic_recipes only.

`recipes_set() -> MigrationSet`

Returns: `MigrationSet`

## Function `scheduler_set`

Own navigator.service_scheduler only.

`scheduler_set() -> MigrationSet`

Returns: `MigrationSet`

## Function `ui_surfaces_set`

Own navigator.ui_surfaces and navigator.ui_surface_shares only.

`ui_surfaces_set() -> MigrationSet`

Returns: `MigrationSet`
