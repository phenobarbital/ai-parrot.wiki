# parrot.bots.flows

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/bots/flows/__init__.py)

parrot.bots.flows — shared orchestration primitives for AgentCrew & AgentsFlow.

All public symbols are re-exported from sub-packages:

- ``core``: shared types, FSM, nodes, result models, context, storage
- ``crew``: ``AgentCrew``, ``CrewAgentNode``
- ``agents``: orchestrator agents
- ``tools``: ``ResultRetrievalTool``
- ``flow``: ``AgentsFlow``, flow definition models, decision nodes

Usage::

    from parrot.bots.flows import (
        AgentLike, FlowStatus,
        Node, AgentNode, FlowResult, FlowContext, FlowTransition,
        AgentCrew, CrewAgentNode,
        OrchestratorAgent,
        ResultRetrievalTool,
        AgentsFlow,
        FlowDefinition, NodeDefinition, EdgeDefinition,
        DecisionFlowNode, BinaryDecision,
    )

Demoted (submodule-only — not exported at root):
- ``CELPredicateEvaluator``  → ``parrot.bots.flows.flow.cel_evaluator``
- ``ACTION_REGISTRY``, action classes → ``parrot.bots.flows.flow.actions``
- ``FlowLoader`` → ``parrot.bots.flows.flow.loader``
- ``from_svelteflow``, ``to_svelteflow`` → ``parrot.bots.flows.flow.svelteflow``

Every export resolves lazily on first access (PEP 562): importing a submodule such as
``parrot.bots.flows.core.gates`` runs this package first, and eager re-exports loaded the crew, agents and
flow stacks (and the navconfig bootstrap) into import-light consumers such as the ``parrot sdd`` helpers
(issue:f82571ff889e).

## Alias `A2AOrchestratorAgent`

Re-exported from [`parrot.bots.flows.agents.A2AOrchestratorAgent`](API-Reference-parrot.bots.flows.agents).

## Alias `ActionCallback`

Re-exported from [`parrot.bots.flows.core.ActionCallback`](API-Reference-parrot.bots.flows.core).

## Alias `AgentCrew`

Re-exported from [`parrot.bots.flows.crew.AgentCrew`](API-Reference-parrot.bots.flows.crew).

## Alias `AgentLike`

Re-exported from [`parrot.bots.flows.core.AgentLike`](API-Reference-parrot.bots.flows.core).

## Alias `AgentNode`

Re-exported from [`parrot.bots.flows.core.AgentNode`](API-Reference-parrot.bots.flows.core).

## Alias `AgentRef`

Re-exported from [`parrot.bots.flows.core.AgentRef`](API-Reference-parrot.bots.flows.core).

## Alias `AgentTaskMachine`

Re-exported from [`parrot.bots.flows.core.AgentTaskMachine`](API-Reference-parrot.bots.flows.core).

## Alias `AgentsFlow`

Re-exported from [`parrot.bots.flows.flow.AgentsFlow`](API-Reference-parrot.bots.flows.flow).

## Alias `ApprovalDecision`

Re-exported from [`parrot.bots.flows.flow.ApprovalDecision`](API-Reference-parrot.bots.flows.flow).

## Alias `BinaryDecision`

Re-exported from [`parrot.bots.flows.flow.BinaryDecision`](API-Reference-parrot.bots.flows.flow).

## Alias `CompletionEvent`

Re-exported from [`parrot.bots.flows.flow.CompletionEvent`](API-Reference-parrot.bots.flows.flow).

## Alias `CrewAgentNode`

Re-exported from [`parrot.bots.flows.crew.CrewAgentNode`](API-Reference-parrot.bots.flows.crew).

## Alias `CrewHookCallback`

Re-exported from [`parrot.bots.flows.core.CrewHookCallback`](API-Reference-parrot.bots.flows.core).

## Alias `DecisionFlowNode`

Re-exported from [`parrot.bots.flows.flow.DecisionFlowNode`](API-Reference-parrot.bots.flows.flow).

## Alias `DependencyResults`

Re-exported from [`parrot.bots.flows.core.DependencyResults`](API-Reference-parrot.bots.flows.core).

## Alias `EDGE_CONDITIONS`

Re-exported from [`parrot.bots.flows.flow.EDGE_CONDITIONS`](API-Reference-parrot.bots.flows.flow).

## Alias `EdgeDefinition`

Re-exported from [`parrot.bots.flows.flow.definition.EdgeDefinition`](API-Reference-parrot.bots.flows.flow.definition).

## Alias `EndNode`

Re-exported from [`parrot.bots.flows.core.EndNode`](API-Reference-parrot.bots.flows.core).

## Alias `ExecutionMemory`

Re-exported from [`parrot.bots.flows.core.ExecutionMemory`](API-Reference-parrot.bots.flows.core).

## Alias `FlowContext`

Re-exported from [`parrot.bots.flows.core.FlowContext`](API-Reference-parrot.bots.flows.core).

## Alias `FlowDefinition`

Re-exported from [`parrot.bots.flows.flow.definition.FlowDefinition`](API-Reference-parrot.bots.flows.flow.definition).

## Alias `FlowEdge`

Re-exported from [`parrot.bots.flows.flow.FlowEdge`](API-Reference-parrot.bots.flows.flow).

## Alias `FlowLifecycleAdapter`

Re-exported from [`parrot.bots.flows.flow.FlowLifecycleAdapter`](API-Reference-parrot.bots.flows.flow).

## Alias `FlowResult`

Re-exported from [`parrot.bots.flows.core.FlowResult`](API-Reference-parrot.bots.flows.core).

## Alias `FlowStatus`

Re-exported from [`parrot.bots.flows.core.FlowStatus`](API-Reference-parrot.bots.flows.core).

## Alias `FlowTransition`

Re-exported from [`parrot.bots.flows.core.FlowTransition`](API-Reference-parrot.bots.flows.core).

## Alias `InteractiveDecisionFlowNode`

Re-exported from [`parrot.bots.flows.flow.InteractiveDecisionFlowNode`](API-Reference-parrot.bots.flows.flow).

## Alias `InteractiveDecisionNode`

Re-exported from [`parrot.bots.flows.flow.InteractiveDecisionNode`](API-Reference-parrot.bots.flows.flow).

## Alias `MultiChoiceDecision`

Re-exported from [`parrot.bots.flows.flow.MultiChoiceDecision`](API-Reference-parrot.bots.flows.flow).

## Alias `NODE_REGISTRY`

Re-exported from [`parrot.bots.flows.flow.NODE_REGISTRY`](API-Reference-parrot.bots.flows.flow).

## Alias `Node`

Re-exported from [`parrot.bots.flows.core.Node`](API-Reference-parrot.bots.flows.core).

## Alias `NodeDefinition`

Re-exported from [`parrot.bots.flows.flow.definition.NodeDefinition`](API-Reference-parrot.bots.flows.flow.definition).

## Alias `NodeExecutionInfo`

Re-exported from [`parrot.bots.flows.core.NodeExecutionInfo`](API-Reference-parrot.bots.flows.core).

## Alias `NodeResult`

Re-exported from [`parrot.bots.flows.core.NodeResult`](API-Reference-parrot.bots.flows.core).

## Alias `OrchestratorAgent`

Re-exported from [`parrot.bots.flows.agents.OrchestratorAgent`](API-Reference-parrot.bots.flows.agents).

## Alias `PersistenceMixin`

Re-exported from [`parrot.bots.flows.core.PersistenceMixin`](API-Reference-parrot.bots.flows.core).

## Alias `PromptBuilder`

Re-exported from [`parrot.bots.flows.core.PromptBuilder`](API-Reference-parrot.bots.flows.core).

## Alias `ResultRetrievalTool`

Re-exported from [`parrot.bots.flows.tools.ResultRetrievalTool`](API-Reference-parrot.bots.flows.tools).

## Alias `StartNode`

Re-exported from [`parrot.bots.flows.core.StartNode`](API-Reference-parrot.bots.flows.core).

## Alias `SynthesisMixin`

Re-exported from [`parrot.bots.flows.core.SynthesisMixin`](API-Reference-parrot.bots.flows.core).

## Alias `TransitionCondition`

Re-exported from [`parrot.bots.flows.core.TransitionCondition`](API-Reference-parrot.bots.flows.core).

## Alias `VectorStoreMixin`

Re-exported from [`parrot.bots.flows.core.VectorStoreMixin`](API-Reference-parrot.bots.flows.core).

## Alias `register_node`

Re-exported from [`parrot.bots.flows.flow.register_node`](API-Reference-parrot.bots.flows.flow).
