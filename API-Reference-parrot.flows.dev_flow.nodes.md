# parrot.flows.dev_flow.nodes

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/flows/dev_flow/nodes/__init__.py)

Dev-flow node types (FEAT-412).

Only the **intake half** of the dev-flow is new; everything from ``planner``
onward is consumed from ``dev_loop`` by node-type name (spec §2 Overview):

* :class:`DevIntakeNode` (``dev_flow.dev_intake``) — validates the
  user-selected ``DevFlowBrief`` and routes by ``kind``.
* :class:`IdeationNode` (``dev_flow.ideation``) — natural language → a
  committed SDD document, with bounded HITL Open-Questions rounds.

Both subclass ``DevLoopNode`` and register through
``register_dev_loop_node`` (idempotent, safe across the lazy-import
re-import cycle).

## Alias `DevIntakeNode`

Re-exported from [`parrot.flows.dev_flow.nodes.dev_intake.DevIntakeNode`](API-Reference-parrot.flows.dev_flow.nodes.dev_intake).

## Alias `IdeationNode`

Re-exported from [`parrot.flows.dev_flow.nodes.ideation.IdeationNode`](API-Reference-parrot.flows.dev_flow.nodes.ideation).
