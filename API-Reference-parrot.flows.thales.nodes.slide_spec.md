# parrot.flows.thales.nodes.slide_spec

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/flows/thales/nodes/slide_spec.py)

SlideSpecNode — ResearchDeck -> SlideSpec (FEAT-425 Module 3).

LLM structured output only — never HTML (spec G4; deterministic rendering
is Module 4). Chart payloads are filtered post-hoc so they only ever
reference ``Finding.numeric_series`` actually present in the deck; no
invented numbers survive even if the LLM hallucinates a chart.

## Alias `AgentTaskMachine`

Re-exported from [`parrot.bots.flows.core.fsm.AgentTaskMachine`](API-Reference-parrot.bots.flows.core.fsm).

## Alias `DependencyResults`

Re-exported from [`parrot.bots.flows.core.types.DependencyResults`](API-Reference-parrot.bots.flows.core.types).

## Alias `FlowContext`

Re-exported from [`parrot.bots.flows.core.context.FlowContext`](API-Reference-parrot.bots.flows.core.context).

## Alias `Node`

Re-exported from [`parrot.bots.flows.core.node.Node`](API-Reference-parrot.bots.flows.core.node).

## Alias `ResearchDeck`

Re-exported from [`parrot.flows.thales.models.ResearchDeck`](API-Reference-parrot.flows.thales.models).

## Alias `SlideSpec`

Re-exported from [`parrot.flows.thales.models.SlideSpec`](API-Reference-parrot.flows.thales.models).

## Class `SlideSpecNode`

``ResearchDeck`` -> ``SlideSpec`` (LLM structured output).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `node_id` | `str` |  |
| `client` | `Any` |  |
| `dependencies` | `Set[str]` |  |
| `successors` | `Set[str]` |  |
| `fsm` | `Optional[AgentTaskMachine]` |  |
| `name` | `str` | Node identifier. |

### Method `SlideSpecNode.model_post_init`

Auto-create FSM and call parent hook.

`model_post_init(__context: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `Any` |  |  |

### Method `SlideSpecNode.execute`

Fill a ``SlideSpec`` for the deck found in ``deps``.

`execute(ctx: FlowContext, deps: DependencyResults, **kwargs: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `FlowContext` |  | The current flow execution context. |
| `deps` | `DependencyResults` |  | Mapping with exactly one entry: the upstream ``DeckBuilderNode``'s JSON-encoded ``ResearchDeck``. |
| `**kwargs` | `Any` | `{}` |  |

Returns: `str` — The ``SlideSpec`` as JSON, with ``charts`` filtered to only those the deck's findings can actually back.

## Alias `register_thales_node`

Re-exported from [`parrot.flows.thales.nodes.registry.register_thales_node`](API-Reference-parrot.flows.thales.nodes.registry).
