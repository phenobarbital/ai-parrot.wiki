# parrot.tools.infographic_recipes

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/tools/infographic_recipes/__init__.py)

``parrot.tools.infographic_recipes`` — RecipeRunner (FEAT-324, Module 5).

Lives OUTSIDE ``parrot.outputs.a2ui`` so it may import ``DatasetManager``
(spec G8 one-way import rule — the a2ui core package itself never imports
DatasetManager/agents/LLM clients; this package is where dataset I/O happens).

``load_transformer_module`` (FEAT-528) belongs here for the same one-way-
import reason: it is the host-side contract for registering a recipe's
transformers without importing the agent that ships them.

## Alias `FreezeProvenanceError`

Re-exported from [`parrot.tools.infographic_recipes.freeze.FreezeProvenanceError`](API-Reference-parrot.tools.infographic_recipes.freeze).

## Alias `FreezeValidationError`

Re-exported from [`parrot.tools.infographic_recipes.freeze.FreezeValidationError`](API-Reference-parrot.tools.infographic_recipes.freeze).

## Alias `RecipeRunException`

Re-exported from [`parrot.tools.infographic_recipes.runner.RecipeRunException`](API-Reference-parrot.tools.infographic_recipes.runner).

## Alias `RecipeRunner`

Re-exported from [`parrot.tools.infographic_recipes.runner.RecipeRunner`](API-Reference-parrot.tools.infographic_recipes.runner).

## Alias `freeze_session_envelope`

Re-exported from [`parrot.tools.infographic_recipes.freeze.freeze_session_envelope`](API-Reference-parrot.tools.infographic_recipes.freeze).

## Alias `load_transformer_module`

Re-exported from [`parrot.tools.infographic_recipes.loader.load_transformer_module`](API-Reference-parrot.tools.infographic_recipes.loader).
