# parrot.bots.factory.orchestrator

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/bots/factory/orchestrator.py)

AgentFactoryOrchestrator — the user-facing entry point of the factory.

The orchestrator runs a small LLM router to pick a specialist, gates that
choice through a pre-delegation HITL checkpoint, delegates the actual
drafting to the specialist, gates the resulting ``AgentDefinition`` through a
pre-finalize HITL checkpoint, and finally writes + registers the YAML.

The two HITL checkpoints are the cost-protection mechanism: if the user
times out or cancels at either gate, the orchestrator returns immediately
without invoking the next LLM stage.

## Class `AgentFactoryOrchestrator`

Orchestrate router → specialist → finalize with HITL gates.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `human_manager` | `HumanInteractionManager` |  |  |
| `human_channel` | `str` | `'cli'` |  |
| `human_targets` | `Optional[List[str]]` | `None` |  |
| `llm` | `Optional[str]` | `None` |  |
| `use_llm` | `str` | `'google'` |  |
| `builders` | `Optional[Mapping[BuilderType, BaseFactoryBuilder]]` | `None` |  |
| `category` | `str` | `'general'` |  |
| `timeouts` | `Optional[Mapping[HITLCheckpoint, float]]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `builders` | `Dict[BuilderType, BaseFactoryBuilder]` |  |

### Method `AgentFactoryOrchestrator.run`

Drive the full factory flow for a single user request.

`run(request: FactoryRequest) -> FactoryResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `FactoryRequest` |  |  |

Returns: `FactoryResult`

## Alias `BaseFactoryBuilder`

Re-exported from [`parrot.bots.factory.builders.BaseFactoryBuilder`](API-Reference-parrot.bots.factory.builders).

## Alias `BasicAgent`

Re-exported from [`parrot.bots.agent.BasicAgent`](API-Reference-parrot.bots.agent).

## Alias `BuilderOutput`

Re-exported from [`parrot.bots.factory.contracts.BuilderOutput`](API-Reference-parrot.bots.factory.contracts).

## Alias `BuilderType`

Re-exported from [`parrot.bots.factory.contracts.BuilderType`](API-Reference-parrot.bots.factory.contracts).

## Alias `ChoiceOption`

Re-exported from [`parrot.human.models.ChoiceOption`](API-Reference-parrot.human.models).

## Alias `CloneAgentBuilder`

Re-exported from [`parrot.bots.factory.builders.CloneAgentBuilder`](API-Reference-parrot.bots.factory.builders).

## Alias `FactoryRequest`

Re-exported from [`parrot.bots.factory.contracts.FactoryRequest`](API-Reference-parrot.bots.factory.contracts).

## Alias `FactoryResult`

Re-exported from [`parrot.bots.factory.contracts.FactoryResult`](API-Reference-parrot.bots.factory.contracts).

## Alias `FactoryStatus`

Re-exported from [`parrot.bots.factory.contracts.FactoryStatus`](API-Reference-parrot.bots.factory.contracts).

## Alias `HITLCheckpoint`

Re-exported from [`parrot.bots.factory.contracts.HITLCheckpoint`](API-Reference-parrot.bots.factory.contracts).

## Alias `HumanInteraction`

Re-exported from [`parrot.human.models.HumanInteraction`](API-Reference-parrot.human.models).

## Alias `HumanInteractionManager`

Re-exported from [`parrot.human.manager.HumanInteractionManager`](API-Reference-parrot.human.manager).

## Alias `InteractionStatus`

Re-exported from [`parrot.human.models.InteractionStatus`](API-Reference-parrot.human.models).

## Alias `InteractionType`

Re-exported from [`parrot.human.models.InteractionType`](API-Reference-parrot.human.models).

## Alias `RAGBuilderAgent`

Re-exported from [`parrot.bots.factory.builders.RAGBuilderAgent`](API-Reference-parrot.bots.factory.builders).

## Alias `RouterDecision`

Re-exported from [`parrot.bots.factory.contracts.RouterDecision`](API-Reference-parrot.bots.factory.contracts).

## Alias `TimeoutAction`

Re-exported from [`parrot.human.models.TimeoutAction`](API-Reference-parrot.human.models).

## Alias `ToolAgentBuilderAgent`

Re-exported from [`parrot.bots.factory.builders.ToolAgentBuilderAgent`](API-Reference-parrot.bots.factory.builders).

## Alias `config`

Re-exported from [`parrot.conf.config`](API-Reference-parrot.conf).

## Alias `finalize_agent_registration`

Re-exported from [`parrot.bots.factory.tools.finalize.finalize_agent_registration`](API-Reference-parrot.bots.factory.tools.finalize).
