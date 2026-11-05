# parrot.bots.flows.flow

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/bots/flows/flow/__init__.py)

parrot.bots.flows.flow -- AgentsFlow sub-package.

Exports the AgentsFlow executor and its registry utilities.
Mirrors the layout of parrot.bots.flows.crew.

Node types from flow.py (@register_node decorated):
  DecisionNode, InteractiveDecisionNode, SynthesisNode
  -- these are the DAG-executor node wrappers (use NODE_REGISTRY keys).

Decision primitive types from nodes.py (canonical decision logic):
  DecisionFlowNode, InteractiveDecisionNode (canonical), plus config/result types.

Note: InteractiveDecisionNode exported here is from flow.py
(the @register_node('interactive_decision') wrapper). The canonical
InteractiveDecisionNode from nodes.py is available as:
  from parrot.bots.flows.flow.nodes import InteractiveDecisionNode

## Alias `AgentsFlow`

Re-exported from [`parrot.bots.flows.flow.flow.AgentsFlow`](ref:parrot.bots.flows.flow.flow).

## Alias `ApprovalDecision`

Re-exported from [`parrot.bots.flows.flow.nodes.ApprovalDecision`](ref:parrot.bots.flows.flow.nodes).

## Alias `BinaryDecision`

Re-exported from [`parrot.bots.flows.flow.nodes.BinaryDecision`](ref:parrot.bots.flows.flow.nodes).

## Alias `CompletionEvent`

Re-exported from [`parrot.bots.flows.flow.flow.CompletionEvent`](ref:parrot.bots.flows.flow.flow).

## Alias `DecisionFlowNode`

Re-exported from [`parrot.bots.flows.flow.nodes.DecisionFlowNode`](ref:parrot.bots.flows.flow.nodes).

## Alias `DecisionMode`

Re-exported from [`parrot.bots.flows.flow.nodes.DecisionMode`](ref:parrot.bots.flows.flow.nodes).

## Alias `DecisionNode`

Re-exported from [`parrot.bots.flows.flow.flow.DecisionNode`](ref:parrot.bots.flows.flow.flow).

## Alias `DecisionNodeConfig`

Re-exported from [`parrot.bots.flows.flow.nodes.DecisionNodeConfig`](ref:parrot.bots.flows.flow.nodes).

## Alias `DecisionResult`

Re-exported from [`parrot.bots.flows.flow.nodes.DecisionResult`](ref:parrot.bots.flows.flow.nodes).

## Alias `DecisionType`

Re-exported from [`parrot.bots.flows.flow.nodes.DecisionType`](ref:parrot.bots.flows.flow.nodes).

## Alias `EDGE_CONDITIONS`

Re-exported from [`parrot.bots.flows.flow.flow.EDGE_CONDITIONS`](ref:parrot.bots.flows.flow.flow).

## Alias `EscalationPolicy`

Re-exported from [`parrot.bots.flows.flow.nodes.EscalationPolicy`](ref:parrot.bots.flows.flow.nodes).

## Alias `FlowEdge`

Re-exported from [`parrot.bots.flows.flow.flow.FlowEdge`](ref:parrot.bots.flows.flow.flow).

## Alias `FlowLifecycleAdapter`

Re-exported from [`parrot.bots.flows.flow.telemetry.FlowLifecycleAdapter`](ref:parrot.bots.flows.flow.telemetry).

## Alias `InteractiveDecisionFlowNode`

Re-exported from [`parrot.bots.flows.flow.flow.InteractiveDecisionFlowNode`](ref:parrot.bots.flows.flow.flow).

## Alias `InteractiveDecisionNode`

Re-exported from [`parrot.bots.flows.flow.flow.InteractiveDecisionNode`](ref:parrot.bots.flows.flow.flow).

## Alias `MultiChoiceDecision`

Re-exported from [`parrot.bots.flows.flow.nodes.MultiChoiceDecision`](ref:parrot.bots.flows.flow.nodes).

## Alias `NODE_REGISTRY`

Re-exported from [`parrot.bots.flows.flow.flow.NODE_REGISTRY`](ref:parrot.bots.flows.flow.flow).

## Alias `SynthesisNode`

Re-exported from [`parrot.bots.flows.flow.flow.SynthesisNode`](ref:parrot.bots.flows.flow.flow).

## Alias `VoteWeight`

Re-exported from [`parrot.bots.flows.flow.nodes.VoteWeight`](ref:parrot.bots.flows.flow.nodes).

## Alias `register_node`

Re-exported from [`parrot.bots.flows.flow.flow.register_node`](ref:parrot.bots.flows.flow.flow).
