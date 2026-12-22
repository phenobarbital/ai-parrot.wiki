# parrot.flows.thales.nodes

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/flows/thales/nodes/__init__.py)

Flow node classes for the "Thales" research flow (FEAT-425 Module 3).

Plain ``parrot.bots.flows.core.node.Node`` subclasses wired into an
``AgentsFlow`` programmatically (``add_node``/``add_edge`` — TASK-2231's
``definition.py``, not ``from_definition``). Each node type IS registered
in the global ``NODE_REGISTRY``, idempotently, via ``registry.
register_thales_node`` — verified during TASK-2231: ``AgentsFlow``'s
``checkpoint=True`` (FEAT-399) requires it regardless of assembly mode
(the same reason ``parrot.flows.dev_loop`` registers its own node types).
TASK-2229 (LLM nodes: planner, deck builder, slide spec) and TASK-2230
(fan-in nodes: bibliography, exec summary, final document, infographic)
share this package.

## Alias `BibliographyNode`

Re-exported from [`parrot.flows.thales.nodes.bibliography.BibliographyNode`](API-Reference-parrot.flows.thales.nodes.bibliography).

## Alias `DeckBuilderNode`

Re-exported from [`parrot.flows.thales.nodes.deck_builder.DeckBuilderNode`](API-Reference-parrot.flows.thales.nodes.deck_builder).

## Alias `ExecSummaryNode`

Re-exported from [`parrot.flows.thales.nodes.summary.ExecSummaryNode`](API-Reference-parrot.flows.thales.nodes.summary).

## Alias `FinalDocumentNode`

Re-exported from [`parrot.flows.thales.nodes.document.FinalDocumentNode`](API-Reference-parrot.flows.thales.nodes.document).

## Alias `InfographicNode`

Re-exported from [`parrot.flows.thales.nodes.infographic.InfographicNode`](API-Reference-parrot.flows.thales.nodes.infographic).

## Alias `PlannerNode`

Re-exported from [`parrot.flows.thales.nodes.planner.PlannerNode`](API-Reference-parrot.flows.thales.nodes.planner).

## Alias `SlideSpecNode`

Re-exported from [`parrot.flows.thales.nodes.slide_spec.SlideSpecNode`](API-Reference-parrot.flows.thales.nodes.slide_spec).

## Alias `format_apa`

Re-exported from [`parrot.flows.thales.nodes.bibliography.format_apa`](API-Reference-parrot.flows.thales.nodes.bibliography).

## Alias `register_thales_node`

Re-exported from [`parrot.flows.thales.nodes.registry.register_thales_node`](API-Reference-parrot.flows.thales.nodes.registry).
