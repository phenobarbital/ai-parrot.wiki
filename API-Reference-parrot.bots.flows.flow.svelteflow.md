# parrot.bots.flows.flow.svelteflow

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/bots/flows/flow/svelteflow.py)

SvelteFlow Adapter — bidirectional conversion for visual flow builders.

Converts between ``FlowDefinition`` Pydantic models and the node/edge
format used by SvelteFlow / ReactFlow, enabling browser-based visual
editing of agent workflows.

Field mapping
-------------
=================  ==========================
FlowDefinition     SvelteFlow
=================  ==========================
node.id            node.id
node.label         node.data.label
node.type          node.type
node.position.x/y  node.position.x/y
node.agent_ref     node.data.agent_ref
node.config        node.data.config
edge.from_         edge.source
edge.to            edge.target
edge.condition     edge.data.condition
edge.predicate     edge.data.predicate
=================  ==========================

## Alias `ActionDefinition`

Re-exported from [`parrot.bots.flows.flow.definition.ActionDefinition`](API-Reference-parrot.bots.flows.flow.definition).

## Alias `EdgeDefinition`

Re-exported from [`parrot.bots.flows.flow.definition.EdgeDefinition`](API-Reference-parrot.bots.flows.flow.definition).

## Alias `FlowDefinition`

Re-exported from [`parrot.bots.flows.flow.definition.FlowDefinition`](API-Reference-parrot.bots.flows.flow.definition).

## Alias `NodeDefinition`

Re-exported from [`parrot.bots.flows.flow.definition.NodeDefinition`](API-Reference-parrot.bots.flows.flow.definition).

## Alias `NodePosition`

Re-exported from [`parrot.bots.flows.flow.definition.NodePosition`](API-Reference-parrot.bots.flows.flow.definition).

## Function `from_svelteflow`

Convert SvelteFlow node/edge data into a ``FlowDefinition``.

`from_svelteflow(sf_data: Dict[str, Any], flow_name: str) -> FlowDefinition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sf_data` | `Dict[str, Any]` |  | Dict with ``nodes`` and ``edges`` from SvelteFlow. |
| `flow_name` | `str` |  | Name for the resulting flow. |

Returns: `FlowDefinition` — ``FlowDefinition`` ready for persistence or materialisation.

## Function `to_svelteflow`

Convert a ``FlowDefinition`` to SvelteFlow node/edge format.

Returns a dict with ``nodes`` and ``edges`` arrays suitable for
direct consumption by SvelteFlow's ``<SvelteFlow>`` component.

Fan-out edges (one source → multiple targets) are expanded into
individual SvelteFlow edges.

`to_svelteflow(definition: FlowDefinition) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definition` | `FlowDefinition` |  |  |

Returns: `Dict[str, Any]`
