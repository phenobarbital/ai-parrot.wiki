# parrot.bots.flows.core

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/bots/flows/core/__init__.py)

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

Every export resolves lazily on first access (PEP 562): importing a submodule such as
``parrot.bots.flows.core.gates`` runs this package first, and the eager FSM/storage imports loaded the
navconfig bootstrap into import-light consumers such as the ``parrot sdd`` helpers (issue:f82571ff889e).

## Alias `ActionCallback`

Re-exported from [`parrot.bots.flows.core.types.ActionCallback`](API-Reference-parrot.bots.flows.core.types).

## Alias `AgentLike`

Re-exported from [`parrot.bots.flows.core.types.AgentLike`](API-Reference-parrot.bots.flows.core.types).

## Alias `AgentNode`

Re-exported from [`parrot.bots.flows.core.node.AgentNode`](API-Reference-parrot.bots.flows.core.node).

## Alias `AgentRef`

Re-exported from [`parrot.bots.flows.core.types.AgentRef`](API-Reference-parrot.bots.flows.core.types).

## Alias `AgentTaskMachine`

Re-exported from [`parrot.bots.flows.core.fsm.AgentTaskMachine`](API-Reference-parrot.bots.flows.core.fsm).

## Alias `CrewHookCallback`

Re-exported from [`parrot.bots.flows.core.types.CrewHookCallback`](API-Reference-parrot.bots.flows.core.types).

## Alias `DependencyResults`

Re-exported from [`parrot.bots.flows.core.types.DependencyResults`](API-Reference-parrot.bots.flows.core.types).

## Alias `EndNode`

Re-exported from [`parrot.bots.flows.core.node.EndNode`](API-Reference-parrot.bots.flows.core.node).

## Alias `ExecutionMemory`

Re-exported from [`parrot.bots.flows.core.storage.ExecutionMemory`](API-Reference-parrot.bots.flows.core.storage).

## Alias `FlowContext`

Re-exported from [`parrot.bots.flows.core.context.FlowContext`](API-Reference-parrot.bots.flows.core.context).

## Alias `FlowResult`

Re-exported from [`parrot.bots.flows.core.result.FlowResult`](API-Reference-parrot.bots.flows.core.result).

## Alias `FlowStatus`

Re-exported from [`parrot.bots.flows.core.types.FlowStatus`](API-Reference-parrot.bots.flows.core.types).

## Alias `FlowTransition`

Re-exported from [`parrot.bots.flows.core.transition.FlowTransition`](API-Reference-parrot.bots.flows.core.transition).

## Alias `Node`

Re-exported from [`parrot.bots.flows.core.node.Node`](API-Reference-parrot.bots.flows.core.node).

## Alias `NodeExecutionInfo`

Re-exported from [`parrot.bots.flows.core.result.NodeExecutionInfo`](API-Reference-parrot.bots.flows.core.result).

## Alias `NodeResult`

Re-exported from [`parrot.bots.flows.core.result.NodeResult`](API-Reference-parrot.bots.flows.core.result).

## Alias `PersistenceMixin`

Re-exported from [`parrot.bots.flows.core.storage.PersistenceMixin`](API-Reference-parrot.bots.flows.core.storage).

## Alias `PromptBuilder`

Re-exported from [`parrot.bots.flows.core.types.PromptBuilder`](API-Reference-parrot.bots.flows.core.types).

## Alias `StartNode`

Re-exported from [`parrot.bots.flows.core.node.StartNode`](API-Reference-parrot.bots.flows.core.node).

## Alias `SynthesisMixin`

Re-exported from [`parrot.bots.flows.core.storage.SynthesisMixin`](API-Reference-parrot.bots.flows.core.storage).

## Alias `TransitionCondition`

Re-exported from [`parrot.bots.flows.core.fsm.TransitionCondition`](API-Reference-parrot.bots.flows.core.fsm).

## Alias `VectorStoreMixin`

Re-exported from [`parrot.bots.flows.core.storage.VectorStoreMixin`](API-Reference-parrot.bots.flows.core.storage).

## Alias `build_node_metadata`

Re-exported from [`parrot.bots.flows.core.result.build_node_metadata`](API-Reference-parrot.bots.flows.core.result).

## Alias `determine_run_status`

Re-exported from [`parrot.bots.flows.core.result.determine_run_status`](API-Reference-parrot.bots.flows.core.result).
