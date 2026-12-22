# parrot.outputs.a2ui.recipes

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/outputs/a2ui/recipes/__init__.py)

``parrot.outputs.a2ui.recipes`` — recipe models + param resolution (FEAT-324, Module 1).

Recipes are pure data: an :class:`InfographicRecipe` binds datasets to a
registered transform chain and a catalog-component layout (spec G1). This
subpackage MUST NEVER import ``parrot.tools.dataset_manager``, ``parrot.bots``,
or ``parrot.clients`` (spec G8 one-way import rule) — the runner that performs
dataset I/O lives in ``parrot.tools.infographic_recipes`` instead.

## Alias `AbstractRecipeStore`

Re-exported from [`parrot.outputs.a2ui.recipes.store.AbstractRecipeStore`](API-Reference-parrot.outputs.a2ui.recipes.store).

## Alias `DATE_RESOLVERS`

Re-exported from [`parrot.outputs.a2ui.recipes.params.DATE_RESOLVERS`](API-Reference-parrot.outputs.a2ui.recipes.params).

## Alias `DBRecipeStore`

Re-exported from [`parrot.outputs.a2ui.recipes.store.DBRecipeStore`](API-Reference-parrot.outputs.a2ui.recipes.store).

## Alias `DataSourceSpec`

Re-exported from [`parrot.outputs.a2ui.recipes.models.DataSourceSpec`](API-Reference-parrot.outputs.a2ui.recipes.models).

## Alias `FileRecipeStore`

Re-exported from [`parrot.outputs.a2ui.recipes.store.FileRecipeStore`](API-Reference-parrot.outputs.a2ui.recipes.store).

## Alias `InfographicRecipe`

Re-exported from [`parrot.outputs.a2ui.recipes.models.InfographicRecipe`](API-Reference-parrot.outputs.a2ui.recipes.models).

## Alias `LayoutSpec`

Re-exported from [`parrot.outputs.a2ui.recipes.models.LayoutSpec`](API-Reference-parrot.outputs.a2ui.recipes.models).

## Alias `MigrationReport`

Re-exported from [`parrot.outputs.a2ui.recipes.migrate.MigrationReport`](API-Reference-parrot.outputs.a2ui.recipes.migrate).

## Alias `NarrativeSpec`

Re-exported from [`parrot.outputs.a2ui.recipes.models.NarrativeSpec`](API-Reference-parrot.outputs.a2ui.recipes.models).

## Alias `RecipeNotFoundError`

Re-exported from [`parrot.outputs.a2ui.recipes.store.RecipeNotFoundError`](API-Reference-parrot.outputs.a2ui.recipes.store).

## Alias `RecipeParam`

Re-exported from [`parrot.outputs.a2ui.recipes.models.RecipeParam`](API-Reference-parrot.outputs.a2ui.recipes.models).

## Alias `RecipeRunError`

Re-exported from [`parrot.outputs.a2ui.recipes.models.RecipeRunError`](API-Reference-parrot.outputs.a2ui.recipes.models).

## Alias `RecipeSchemaVersionError`

Re-exported from [`parrot.outputs.a2ui.recipes.store.RecipeSchemaVersionError`](API-Reference-parrot.outputs.a2ui.recipes.store).

## Alias `RegisteredTransformer`

Re-exported from [`parrot.outputs.a2ui.recipes.transformers.RegisteredTransformer`](API-Reference-parrot.outputs.a2ui.recipes.transformers).

## Alias `RenderSpec`

Re-exported from [`parrot.outputs.a2ui.recipes.models.RenderSpec`](API-Reference-parrot.outputs.a2ui.recipes.models).

## Alias `SUPPORTED_SCHEMA_VERSION`

Re-exported from [`parrot.outputs.a2ui.recipes.store.SUPPORTED_SCHEMA_VERSION`](API-Reference-parrot.outputs.a2ui.recipes.store).

## Alias `ScheduleSpec`

Re-exported from [`parrot.outputs.a2ui.recipes.models.ScheduleSpec`](API-Reference-parrot.outputs.a2ui.recipes.models).

## Alias `TransformStep`

Re-exported from [`parrot.outputs.a2ui.recipes.models.TransformStep`](API-Reference-parrot.outputs.a2ui.recipes.models).

## Alias `TransformerManifest`

Re-exported from [`parrot.outputs.a2ui.recipes.models.TransformerManifest`](API-Reference-parrot.outputs.a2ui.recipes.models).

## Alias `TransformerRegistry`

Re-exported from [`parrot.outputs.a2ui.recipes.transformers.TransformerRegistry`](API-Reference-parrot.outputs.a2ui.recipes.transformers).

## Alias `infographic_transformer`

Re-exported from [`parrot.outputs.a2ui.recipes.transformers.infographic_transformer`](API-Reference-parrot.outputs.a2ui.recipes.transformers).

## Alias `migrate_layout`

Re-exported from [`parrot.outputs.a2ui.recipes.migrate.migrate_layout`](API-Reference-parrot.outputs.a2ui.recipes.migrate).

## Alias `migrate_store`

Re-exported from [`parrot.outputs.a2ui.recipes.migrate.migrate_store`](API-Reference-parrot.outputs.a2ui.recipes.migrate).

## Alias `resolve_date`

Re-exported from [`parrot.outputs.a2ui.recipes.params.resolve_date`](API-Reference-parrot.outputs.a2ui.recipes.params).

## Alias `resolve_params`

Re-exported from [`parrot.outputs.a2ui.recipes.params.resolve_params`](API-Reference-parrot.outputs.a2ui.recipes.params).

## Alias `substitute`

Re-exported from [`parrot.outputs.a2ui.recipes.params.substitute`](API-Reference-parrot.outputs.a2ui.recipes.params).

## Alias `transformer_registry`

Re-exported from [`parrot.outputs.a2ui.recipes.transformers.transformer_registry`](API-Reference-parrot.outputs.a2ui.recipes.transformers).

## Alias `validate_inputs`

Re-exported from [`parrot.outputs.a2ui.recipes.transformers.validate_inputs`](API-Reference-parrot.outputs.a2ui.recipes.transformers).
