# parrot.flows.thales.nodes.bibliography

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/flows/thales/nodes/bibliography.py)

BibliographyNode + `format_apa` — deterministic APA-ish formatting (FEAT-425 Module 3).

``format_apa`` is a pure function (no LLM, no node machinery) so it is
exhaustively table-driven-testable in isolation. ``BibliographyNode`` wraps
it as a fan-in over all of a run's ``ResearchDeck``s.

## Alias `AgentTaskMachine`

Re-exported from [`parrot.bots.flows.core.fsm.AgentTaskMachine`](API-Reference-parrot.bots.flows.core.fsm).

## Alias `Bibliography`

Re-exported from [`parrot.flows.thales.models.Bibliography`](API-Reference-parrot.flows.thales.models).

## Class `BibliographyNode`

Fan-in over all decks -> one deterministic ``Bibliography``.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `node_id` | `str` |  |
| `dependencies` | `Set[str]` |  |
| `successors` | `Set[str]` |  |
| `fsm` | `Optional[AgentTaskMachine]` |  |
| `name` | `str` | Node identifier. |

### Method `BibliographyNode.model_post_init`

Auto-create FSM and call parent hook (initialises ``self.logger``).

`model_post_init(__context: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `Any` |  |  |

### Method `BibliographyNode.execute`

Collect every deck's claims and format them into one ``Bibliography``.

`execute(ctx: FlowContext, deps: DependencyResults, **kwargs: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `FlowContext` |  | The current flow execution context (unused — pure aggregation). |
| `deps` | `DependencyResults` |  | Mapping of angle DeckBuilderNode node_id -> JSON-encoded ``ResearchDeck`` (or a dropped-deck sentinel, skipped). |
| `**kwargs` | `Any` | `{}` |  |

Returns: `str` — The ``Bibliography`` as JSON.

## Alias `DependencyResults`

Re-exported from [`parrot.bots.flows.core.types.DependencyResults`](API-Reference-parrot.bots.flows.core.types).

## Alias `FlowContext`

Re-exported from [`parrot.bots.flows.core.context.FlowContext`](API-Reference-parrot.bots.flows.core.context).

## Alias `Node`

Re-exported from [`parrot.bots.flows.core.node.Node`](API-Reference-parrot.bots.flows.core.node).

## Alias `ResearchDeck`

Re-exported from [`parrot.flows.thales.models.ResearchDeck`](API-Reference-parrot.flows.thales.models).

## Alias `SourceClaim`

Re-exported from [`parrot.flows.thales.models.SourceClaim`](API-Reference-parrot.flows.thales.models).

## Function `format_apa`

Deterministically format a claim list into an APA-ish ``Bibliography``.

`format_apa(claims: list[SourceClaim]) -> Bibliography`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `claims` | `list[SourceClaim]` |  | Source claims to format, in any order, possibly containing duplicate URLs. |

Returns: `Bibliography` — A ``Bibliography`` with deduplicated, deterministically-ordered ``entries`` (alphabetical by first author/publisher/title) and the corresponding deduplicated ``claims`` in the same order.

## Alias `register_thales_node`

Re-exported from [`parrot.flows.thales.nodes.registry.register_thales_node`](API-Reference-parrot.flows.thales.nodes.registry).
