# parrot.knowledge.ontology.peer_tools

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/ontology/peer_tools.py)

The "Roost" toolkit factory: governed peer consultation for OntologyAgent (FEAT-1009).

## Attribute `PEER_SCOPE_KEY`

## Alias `PeerToolkit`

Re-exported from [`parrot.roost.peers.PeerToolkit`](API-Reference-parrot.roost.peers).

## Alias `RoostEndpoint`

Re-exported from [`parrot.roost.endpoint.RoostEndpoint`](API-Reference-parrot.roost.endpoint).

## Alias `SourceUnavailable`

Re-exported from [`parrot.knowledge.ontology.guarded_tools.SourceUnavailable`](API-Reference-parrot.knowledge.ontology.guarded_tools).

## Alias `ToolBuildRequest`

Re-exported from [`parrot.knowledge.ontology.guarded_tools.ToolBuildRequest`](API-Reference-parrot.knowledge.ontology.guarded_tools).

## Alias `ToolkitFactory`

Re-exported from [`parrot.knowledge.ontology.guarded_tools.ToolkitFactory`](API-Reference-parrot.knowledge.ontology.guarded_tools).

## Function `peer_toolkit_factory`

ToolkitFactory for the toolkit name "Roost": a per-turn PeerToolkit over the shared endpoint.

`peer_toolkit_factory(endpoint: Callable[[], Optional[RoostEndpoint]], *, timeout: float = 60.0) -> ToolkitFactory`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `endpoint` | `Callable[[], Optional[RoostEndpoint]]` |  | Returns the agent's Roost endpoint (or None); called on every turn. |
| `timeout` | `float` | `60.0` | Seconds ask_peer waits for an answer. |

Returns: `ToolkitFactory` — An async factory; it raises SourceUnavailable when there is no endpoint or no registry.
