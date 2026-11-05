# parrot.human

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/human/__init__.py)

Human-in-the-Loop (HITL) Architecture for AI-Parrot.

Provides agent-level (HumanTool) and flow-level (HumanDecisionNode)
human interaction capabilities with pluggable communication channels.

## Alias `BusinessHours`

Re-exported from [`parrot.human.models.BusinessHours`](API-Reference-parrot.human.models).

## Alias `CLIDaemonHumanChannel`

Re-exported from [`parrot.human.channels.cli.CLIDaemonHumanChannel`](API-Reference-parrot.human.channels.cli).

## Alias `CLIHumanChannel`

Re-exported from [`parrot.human.channels.cli.CLIHumanChannel`](API-Reference-parrot.human.channels.cli).

## Alias `ChoiceOption`

Re-exported from [`parrot.human.models.ChoiceOption`](API-Reference-parrot.human.models).

## Alias `ConsensusMode`

Re-exported from [`parrot.human.models.ConsensusMode`](API-Reference-parrot.human.models).

## Alias `HumanChannel`

Re-exported from [`parrot.human.channels.base.HumanChannel`](API-Reference-parrot.human.channels.base).

## Alias `HumanDecisionNode`

Re-exported from [`parrot.human.node.HumanDecisionNode`](API-Reference-parrot.human.node).

## Alias `HumanInteraction`

Re-exported from [`parrot.human.models.HumanInteraction`](API-Reference-parrot.human.models).

## Alias `HumanInteractionManager`

Re-exported from [`parrot.human.manager.HumanInteractionManager`](API-Reference-parrot.human.manager).

## Alias `HumanResponse`

Re-exported from [`parrot.human.models.HumanResponse`](API-Reference-parrot.human.models).

## Alias `HumanTool`

Re-exported from [`parrot.human.tool.HumanTool`](API-Reference-parrot.human.tool).

## Alias `InteractionResult`

Re-exported from [`parrot.human.models.InteractionResult`](API-Reference-parrot.human.models).

## Alias `InteractionStatus`

Re-exported from [`parrot.human.models.InteractionStatus`](API-Reference-parrot.human.models).

## Alias `InteractionType`

Re-exported from [`parrot.human.models.InteractionType`](API-Reference-parrot.human.models).

## Alias `Severity`

Re-exported from [`parrot.human.models.Severity`](API-Reference-parrot.human.models).

## Alias `TeamsHumanChannel`

Re-exported from [`parrot.human.channels.teams.TeamsHumanChannel`](API-Reference-parrot.human.channels.teams).

## Alias `TelegramHumanChannel`

Re-exported from [`parrot.human.channels.telegram.TelegramHumanChannel`](API-Reference-parrot.human.channels.telegram).

## Alias `TimeoutAction`

Re-exported from [`parrot.human.models.TimeoutAction`](API-Reference-parrot.human.models).

## Alias `WaitStrategy`

Re-exported from [`parrot.human.models.WaitStrategy`](API-Reference-parrot.human.models).

## Function `get_default_human_manager`

Return the process-wide default HumanInteractionManager, if any.

`get_default_human_manager() -> Optional[HumanInteractionManager]`

Returns: `Optional[HumanInteractionManager]`

## Function `set_default_human_manager`

Register the process-wide default HumanInteractionManager.

`set_default_human_manager(manager: Optional[HumanInteractionManager]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager` | `Optional[HumanInteractionManager]` |  |  |
