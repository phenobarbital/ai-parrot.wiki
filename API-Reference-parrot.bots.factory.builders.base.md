# parrot.bots.factory.builders.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/bots/factory/builders/base.py)

Shared base class for specialist builders.

A builder is a thin wrapper over a ``BasicAgent`` with:

- a specialist system prompt embedding the YAML schema and conventions
- a curated toolset (introspection + builder-specific deterministic tools)
- a single ``build`` entry point that emits a ``BuilderOutput`` via the
  LLM's structured-output channel

The orchestrator never speaks to ``BasicAgent`` directly — it only calls
``builder.build(request, decision)`` and consumes the typed result.

## Alias `AgentDefinition`

Re-exported from [`parrot.bots.factory.contracts.AgentDefinition`](API-Reference-parrot.bots.factory.contracts).

## Class `BaseFactoryBuilder`

Common machinery for the three specialists.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `llm` | `Optional[str]` | `None` |  |
| `use_llm` | `str` | `'google'` |  |
| `agent_kwargs` | `Optional[Dict[str, Any]]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `builder_type` | `BuilderType` |  |
| `system_prompt` | `str` |  |

### Method `BaseFactoryBuilder.build`

`build(request: FactoryRequest, decision: RouterDecision) -> BuilderOutput`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `FactoryRequest` |  |  |
| `decision` | `RouterDecision` |  |  |

Returns: `BuilderOutput`

## Alias `BasicAgent`

Re-exported from [`parrot.bots.agent.BasicAgent`](API-Reference-parrot.bots.agent).

## Alias `BuilderOutput`

Re-exported from [`parrot.bots.factory.contracts.BuilderOutput`](API-Reference-parrot.bots.factory.contracts).

## Alias `BuilderType`

Re-exported from [`parrot.bots.factory.contracts.BuilderType`](API-Reference-parrot.bots.factory.contracts).

## Attribute `COMMON_SCHEMA_NOTES`

## Alias `FactoryRequest`

Re-exported from [`parrot.bots.factory.contracts.FactoryRequest`](API-Reference-parrot.bots.factory.contracts).

## Alias `RouterDecision`

Re-exported from [`parrot.bots.factory.contracts.RouterDecision`](API-Reference-parrot.bots.factory.contracts).
