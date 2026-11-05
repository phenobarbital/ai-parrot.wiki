# parrot.human

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/human/__init__.py)

Human-in-the-Loop (HITL) Architecture for AI-Parrot.

Provides agent-level (HumanTool) and flow-level (HumanDecisionNode)
human interaction capabilities with pluggable communication channels.

## Alias `BusinessHours`

Re-exported from [`parrot.human.models.BusinessHours`](ref:parrot.human.models).

## Alias `CLIDaemonHumanChannel`

Re-exported from [`parrot.human.channels.cli.CLIDaemonHumanChannel`](ref:parrot.human.channels.cli).

## Alias `CLIHumanChannel`

Re-exported from [`parrot.human.channels.cli.CLIHumanChannel`](ref:parrot.human.channels.cli).

## Alias `ChoiceOption`

Re-exported from [`parrot.human.models.ChoiceOption`](ref:parrot.human.models).

## Alias `ConsensusMode`

Re-exported from [`parrot.human.models.ConsensusMode`](ref:parrot.human.models).

## Alias `HumanChannel`

Re-exported from [`parrot.human.channels.base.HumanChannel`](ref:parrot.human.channels.base).

## Alias `HumanDecisionNode`

Re-exported from [`parrot.human.node.HumanDecisionNode`](ref:parrot.human.node).

## Alias `HumanInteraction`

Re-exported from [`parrot.human.models.HumanInteraction`](ref:parrot.human.models).

## Alias `HumanInteractionManager`

Re-exported from [`parrot.human.manager.HumanInteractionManager`](ref:parrot.human.manager).

## Alias `HumanResponse`

Re-exported from [`parrot.human.models.HumanResponse`](ref:parrot.human.models).

## Alias `HumanTool`

Re-exported from [`parrot.human.tool.HumanTool`](ref:parrot.human.tool).

## Alias `InteractionResult`

Re-exported from [`parrot.human.models.InteractionResult`](ref:parrot.human.models).

## Alias `InteractionStatus`

Re-exported from [`parrot.human.models.InteractionStatus`](ref:parrot.human.models).

## Alias `InteractionType`

Re-exported from [`parrot.human.models.InteractionType`](ref:parrot.human.models).

## Alias `Severity`

Re-exported from [`parrot.human.models.Severity`](ref:parrot.human.models).

## Alias `TeamsHumanChannel`

Re-exported from [`parrot.human.channels.teams.TeamsHumanChannel`](ref:parrot.human.channels.teams).

## Alias `TelegramHumanChannel`

Re-exported from [`parrot.human.channels.telegram.TelegramHumanChannel`](ref:parrot.human.channels.telegram).

## Alias `TimeoutAction`

Re-exported from [`parrot.human.models.TimeoutAction`](ref:parrot.human.models).

## Alias `WaitStrategy`

Re-exported from [`parrot.human.models.WaitStrategy`](ref:parrot.human.models).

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
