# parrot.bots.flows.core

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/bots/flows/core/__init__.py)

parrot.bots.flows.core — canonical public API for flow primitives.

All shared types, FSM, node hierarchy, result models, context, transitions,
and storage mixins are available from this single import path.

Usage::

    from parrot.bots.flows.core import (
        AgentLike, FlowStatus,
        AgentTaskMachine, TransitionCondition,
        Node, AgentNode, StartNode, EndNode,
        FlowResult, NodeExecutionInfo, FlowContext, FlowTransition,
        ExecutionMemory, PersistenceMixin, SynthesisMixin,
    )

## Alias `ActionCallback`

Re-exported from [`parrot.bots.flows.core.types.ActionCallback`](ref:parrot.bots.flows.core.types).

## Alias `AgentLike`

Re-exported from [`parrot.bots.flows.core.types.AgentLike`](ref:parrot.bots.flows.core.types).

## Alias `AgentNode`

Re-exported from [`parrot.bots.flows.core.node.AgentNode`](ref:parrot.bots.flows.core.node).

## Alias `AgentRef`

Re-exported from [`parrot.bots.flows.core.types.AgentRef`](ref:parrot.bots.flows.core.types).

## Alias `AgentTaskMachine`

Re-exported from [`parrot.bots.flows.core.fsm.AgentTaskMachine`](ref:parrot.bots.flows.core.fsm).

## Alias `CrewHookCallback`

Re-exported from [`parrot.bots.flows.core.types.CrewHookCallback`](ref:parrot.bots.flows.core.types).

## Alias `DependencyResults`

Re-exported from [`parrot.bots.flows.core.types.DependencyResults`](ref:parrot.bots.flows.core.types).

## Alias `EndNode`

Re-exported from [`parrot.bots.flows.core.node.EndNode`](ref:parrot.bots.flows.core.node).

## Alias `ExecutionMemory`

Re-exported from [`parrot.bots.flows.core.storage.ExecutionMemory`](ref:parrot.bots.flows.core.storage).

## Alias `FlowContext`

Re-exported from [`parrot.bots.flows.core.context.FlowContext`](ref:parrot.bots.flows.core.context).

## Alias `FlowResult`

Re-exported from [`parrot.bots.flows.core.result.FlowResult`](ref:parrot.bots.flows.core.result).

## Alias `FlowStatus`

Re-exported from [`parrot.bots.flows.core.types.FlowStatus`](ref:parrot.bots.flows.core.types).

## Alias `FlowTransition`

Re-exported from [`parrot.bots.flows.core.transition.FlowTransition`](ref:parrot.bots.flows.core.transition).

## Alias `Node`

Re-exported from [`parrot.bots.flows.core.node.Node`](ref:parrot.bots.flows.core.node).

## Alias `NodeExecutionInfo`

Re-exported from [`parrot.bots.flows.core.result.NodeExecutionInfo`](ref:parrot.bots.flows.core.result).

## Alias `NodeResult`

Re-exported from [`parrot.bots.flows.core.result.NodeResult`](ref:parrot.bots.flows.core.result).

## Alias `PersistenceMixin`

Re-exported from [`parrot.bots.flows.core.storage.PersistenceMixin`](ref:parrot.bots.flows.core.storage).

## Alias `PromptBuilder`

Re-exported from [`parrot.bots.flows.core.types.PromptBuilder`](ref:parrot.bots.flows.core.types).

## Alias `StartNode`

Re-exported from [`parrot.bots.flows.core.node.StartNode`](ref:parrot.bots.flows.core.node).

## Alias `SynthesisMixin`

Re-exported from [`parrot.bots.flows.core.storage.SynthesisMixin`](ref:parrot.bots.flows.core.storage).

## Alias `TransitionCondition`

Re-exported from [`parrot.bots.flows.core.fsm.TransitionCondition`](ref:parrot.bots.flows.core.fsm).

## Alias `VectorStoreMixin`

Re-exported from [`parrot.bots.flows.core.storage.VectorStoreMixin`](ref:parrot.bots.flows.core.storage).

## Alias `build_node_metadata`

Re-exported from [`parrot.bots.flows.core.result.build_node_metadata`](ref:parrot.bots.flows.core.result).

## Alias `determine_run_status`

Re-exported from [`parrot.bots.flows.core.result.determine_run_status`](ref:parrot.bots.flows.core.result).
