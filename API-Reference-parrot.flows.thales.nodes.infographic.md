# parrot.flows.thales.nodes.infographic

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/flows/thales/nodes/infographic.py)

InfographicNode — executive summary + decks -> infographic (FEAT-425 Module 3).

Calls ``InfographicToolkit.render_template`` (FEAT-308 pattern — works for
ANY agent, no pandas REPL required). Failures degrade gracefully: logged
and the node returns ``None`` rather than raising, since ``infographic`` is
``Optional`` on ``ThalesResult`` (spec G7) and must never abort the run.

## Alias `AgentTaskMachine`

Re-exported from [`parrot.bots.flows.core.fsm.AgentTaskMachine`](API-Reference-parrot.bots.flows.core.fsm).

## Alias `DependencyResults`

Re-exported from [`parrot.bots.flows.core.types.DependencyResults`](API-Reference-parrot.bots.flows.core.types).

## Alias `FlowContext`

Re-exported from [`parrot.bots.flows.core.context.FlowContext`](API-Reference-parrot.bots.flows.core.context).

## Class `InfographicNode`

Fan-in: executive summary + decks -> ``InfographicRenderResult`` (or ``None``).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `node_id` | `str` |  |
| `toolkit` | `Any` |  |
| `template_name` | `str` |  |
| `title` | `Optional[str]` |  |
| `exec_summary_node_id` | `str` |  |
| `dependencies` | `Set[str]` |  |
| `successors` | `Set[str]` |  |
| `fsm` | `Optional[AgentTaskMachine]` |  |
| `name` | `str` | Node identifier. |

### Method `InfographicNode.model_post_init`

Auto-create FSM and call parent hook (initialises ``self.logger``).

`model_post_init(__context: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `Any` |  |  |

### Method `InfographicNode.execute`

Render the summary infographic, degrading to ``None`` on failure.

`execute(ctx: FlowContext, deps: DependencyResults, **kwargs: Any) -> Optional[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `FlowContext` |  | The current flow execution context (unused directly). |
| `deps` | `DependencyResults` |  | Mapping with the exec-summary string (keyed by ``exec_summary_node_id``) plus every deck's JSON output. |
| `**kwargs` | `Any` | `{}` |  |

Returns: `Optional[Any]` — The toolkit's ``InfographicRenderResult``, or ``None`` when rendering failed (logged, never raised).

## Alias `Node`

Re-exported from [`parrot.bots.flows.core.node.Node`](API-Reference-parrot.bots.flows.core.node).

## Alias `register_thales_node`

Re-exported from [`parrot.flows.thales.nodes.registry.register_thales_node`](API-Reference-parrot.flows.thales.nodes.registry).
