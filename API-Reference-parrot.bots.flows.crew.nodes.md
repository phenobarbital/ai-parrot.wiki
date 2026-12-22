# parrot.bots.flows.crew.nodes

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/flows/crew/nodes.py)

Crew-specific node type for AgentCrew orchestration.

Defines ``CrewAgentNode``, extracted from ``parrot.bots.orchestration.crew``
(formerly ``_CrewAgentNode``), with the public name and updated imports for
its new location under ``parrot.bots.flows.crew``.

The node subclasses ``AgentNode`` from ``flows.core.node`` and overrides
``_build_prompt`` to apply crew-specific formatting that combines the
initial task with results from upstream dependency agents.

## Class `CrewAgentNode`

Crew-specific node wrapping an agent with dependency metadata.

Inherits ``execute()`` (with pre/post hooks) from the core ``AgentNode``.
Overrides ``_build_prompt()`` for crew-specific prompt formatting:
the initial task plus results from upstream dependency agents are
combined into a single natural-language prompt string.

## Alias `DependencyResults`

Re-exported from [`parrot.bots.flows.core.types.DependencyResults`](API-Reference-parrot.bots.flows.core.types).

## Alias `FlowContext`

Re-exported from [`parrot.bots.flows.core.context.FlowContext`](API-Reference-parrot.bots.flows.core.context).
