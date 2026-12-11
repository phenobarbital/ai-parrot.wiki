# parrot.flows.thales.nodes.deck_builder

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/flows/thales/nodes/deck_builder.py)

DeckBuilderNode — per-angle OR-join fan-in -> ResearchDeck (FEAT-425 Module 3).

Deterministic aggregation (no LLM): combines one angle's research-node
outputs (TASK-2227 normalizers, JSON-encoded ``list[Finding]``) into one
``ResearchDeck``. Tolerates ANY subset of sources failing — a source is
recorded in ``failed_sources`` rather than aborting the angle; the deck is
dropped (via a sentinel the runner recognizes) only when ALL sources fail.

## Alias `AgentTaskMachine`

Re-exported from [`parrot.bots.flows.core.fsm.AgentTaskMachine`](API-Reference-parrot.bots.flows.core.fsm).

## Attribute `DROPPED_DECK_SENTINEL`

## Class `DeckBuilderNode`

OR-join fan-in: one angle's research node outputs -> ``ResearchDeck``.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `node_id` | `str` |  |
| `angle` | `ResearchAngle` |  |
| `sources` | `list[str]` |  |
| `dependencies` | `Set[str]` |  |
| `successors` | `Set[str]` |  |
| `fsm` | `Optional[AgentTaskMachine]` |  |
| `name` | `str` | Node identifier. |

### Method `DeckBuilderNode.model_post_init`

Auto-create FSM and call parent hook.

`model_post_init(__context: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `Any` |  |  |

### Method `DeckBuilderNode.execute`

Build a ``ResearchDeck`` from the surviving sources (OR-join).

`execute(ctx: FlowContext, deps: DependencyResults, **kwargs: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `FlowContext` |  | The current flow execution context (unused — this node is pure aggregation, no LLM call). |
| `deps` | `DependencyResults` |  | Mapping of source label -> that research node's raw ``execute()`` output: a JSON-encoded ``list[Finding]`` on success, or any non-parseable string (e.g. an upstream exception marker) on failure — both degrade the same way. |
| `**kwargs` | `Any` | `{}` |  |

Returns: `str` — The ``ResearchDeck`` as JSON, or the drop-sentinel JSON when every source failed.

## Alias `DependencyResults`

Re-exported from [`parrot.bots.flows.core.types.DependencyResults`](API-Reference-parrot.bots.flows.core.types).

## Alias `Finding`

Re-exported from [`parrot.flows.thales.models.Finding`](API-Reference-parrot.flows.thales.models).

## Alias `FlowContext`

Re-exported from [`parrot.bots.flows.core.context.FlowContext`](API-Reference-parrot.bots.flows.core.context).

## Alias `Node`

Re-exported from [`parrot.bots.flows.core.node.Node`](API-Reference-parrot.bots.flows.core.node).

## Alias `ResearchAngle`

Re-exported from [`parrot.flows.thales.models.ResearchAngle`](API-Reference-parrot.flows.thales.models).

## Alias `ResearchDeck`

Re-exported from [`parrot.flows.thales.models.ResearchDeck`](API-Reference-parrot.flows.thales.models).

## Alias `register_thales_node`

Re-exported from [`parrot.flows.thales.nodes.registry.register_thales_node`](API-Reference-parrot.flows.thales.nodes.registry).
