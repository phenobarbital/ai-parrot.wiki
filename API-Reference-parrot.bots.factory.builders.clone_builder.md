# parrot.bots.factory.builders.clone_builder

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/bots/factory/builders/clone_builder.py)

Specialist that clones an existing agent definition with mutations.

## Alias `BaseFactoryBuilder`

Re-exported from [`parrot.bots.factory.builders.base.BaseFactoryBuilder`](API-Reference-parrot.bots.factory.builders.base).

## Alias `BuilderOutput`

Re-exported from [`parrot.bots.factory.contracts.BuilderOutput`](API-Reference-parrot.bots.factory.contracts).

## Alias `BuilderType`

Re-exported from [`parrot.bots.factory.contracts.BuilderType`](API-Reference-parrot.bots.factory.contracts).

## Alias `COMMON_SCHEMA_NOTES`

Re-exported from [`parrot.bots.factory.builders.base.COMMON_SCHEMA_NOTES`](API-Reference-parrot.bots.factory.builders.base).

## Class `CloneAgentBuilder`

Specialist that produces cloned agent definitions.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `builder_type` | `BuilderType` |  |
| `system_prompt` | `str` |  |

### Method `CloneAgentBuilder.build`

`build(request: FactoryRequest, decision: RouterDecision) -> BuilderOutput`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `FactoryRequest` |  |  |
| `decision` | `RouterDecision` |  |  |

Returns: `BuilderOutput`

## Alias `FactoryRequest`

Re-exported from [`parrot.bots.factory.contracts.FactoryRequest`](API-Reference-parrot.bots.factory.contracts).

## Alias `RouterDecision`

Re-exported from [`parrot.bots.factory.contracts.RouterDecision`](API-Reference-parrot.bots.factory.contracts).
