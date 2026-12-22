# parrot.flows.thales.nodes.summary

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/flows/thales/nodes/summary.py)

ExecSummaryNode — synthesis over all decks (FEAT-425 Module 3).

Wraps the flow plane's ``synthesize_results`` util (the same one
``SynthesisNode`` uses, ``bots/flows/flow/flow.py:1963``) — mirrors that
node's minimal ``FlowResult``-duck-type-from-deps pattern exactly.

## Alias `AgentTaskMachine`

Re-exported from [`parrot.bots.flows.core.fsm.AgentTaskMachine`](API-Reference-parrot.bots.flows.core.fsm).

## Alias `DependencyResults`

Re-exported from [`parrot.bots.flows.core.types.DependencyResults`](API-Reference-parrot.bots.flows.core.types).

## Class `ExecSummaryNode`

Fan-in over all decks -> one executive-summary string (LLM synthesis).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `node_id` | `str` |  |
| `dependencies` | `Set[str]` |  |
| `successors` | `Set[str]` |  |
| `fsm` | `Optional[AgentTaskMachine]` |  |
| `name` | `str` | Node identifier. |

### Method `ExecSummaryNode.model_post_init`

Auto-create FSM and call parent hook (initialises ``self.logger``).

`model_post_init(__context: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `Any` |  |  |

### Method `ExecSummaryNode.execute`

Run LLM synthesis over the accumulated deck/deps text.

`execute(ctx: FlowContext, deps: DependencyResults, **kwargs: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `FlowContext` |  | The current flow execution context. Must have ``ctx.synthesis_client`` set (see ``synthesize_results``). |
| `deps` | `DependencyResults` |  | Mapping of completed dependency node_id -> result string. |
| `**kwargs` | `Any` | `{}` |  |

Returns: `str` — The synthesized executive-summary string.

## Alias `FlowContext`

Re-exported from [`parrot.bots.flows.core.context.FlowContext`](API-Reference-parrot.bots.flows.core.context).

## Alias `Node`

Re-exported from [`parrot.bots.flows.core.node.Node`](API-Reference-parrot.bots.flows.core.node).

## Alias `register_thales_node`

Re-exported from [`parrot.flows.thales.nodes.registry.register_thales_node`](API-Reference-parrot.flows.thales.nodes.registry).

## Alias `synthesize_results`

Re-exported from [`parrot.bots.flows.core.storage.synthesis.synthesize_results`](API-Reference-parrot.bots.flows.core.storage.synthesis).
