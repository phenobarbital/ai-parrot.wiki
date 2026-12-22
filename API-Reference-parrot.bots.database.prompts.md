# parrot.bots.database.prompts

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/bots/database/prompts.py)

Database agent prompt layers and builder factory.

Replaces the legacy string.Template constants with composable PromptLayer
instances that integrate with the PromptBuilder machinery used by PandasAgent.

Module 2 of FEAT-164 (database-agent-homologation).

## Attribute `DATABASE_CONTEXT_LAYER`

## Attribute `DATABASE_INSTRUCTIONS_LAYER`

## Attribute `DATABASE_SAFETY_LAYER`

## Alias `LayerPriority`

Re-exported from [`parrot.bots.prompts.layers.LayerPriority`](API-Reference-parrot.bots.prompts.layers).

## Alias `PromptBuilder`

Re-exported from [`parrot.bots.prompts.builder.PromptBuilder`](API-Reference-parrot.bots.prompts.builder).

## Alias `PromptLayer`

Re-exported from [`parrot.bots.prompts.layers.PromptLayer`](API-Reference-parrot.bots.prompts.layers).

## Alias `RenderPhase`

Re-exported from [`parrot.bots.prompts.layers.RenderPhase`](API-Reference-parrot.bots.prompts.layers).

## Attribute `SCHEMA_GROUNDING_LAYER`

## Attribute `SCHEMA_TOOL_USAGE_LAYER`

## Alias `SQL_DIALECT_LAYER`

Re-exported from [`parrot.bots.prompts.domain_layers.SQL_DIALECT_LAYER`](API-Reference-parrot.bots.prompts.domain_layers).

## Alias `STRICT_GROUNDING_LAYER`

Re-exported from [`parrot.bots.prompts.domain_layers.STRICT_GROUNDING_LAYER`](API-Reference-parrot.bots.prompts.domain_layers).
