# parrot.flows.thales.nodes.document

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/flows/thales/nodes/document.py)

FinalDocumentNode — slides + bibliography -> persisted final document (FEAT-425 Module 3).

Calls TASK-2228's deterministic renderer (``render_document`` /
``rasterize_pdf``) and persists BOTH the HTML and (when weasyprint is
available) the PDF via an injected ``ArtifactStore``. The store, and every
run-scoped identifier this node needs, are injected via the node factory
closure (TASK-2231) — this node never constructs its own store.

## Alias `AgentTaskMachine`

Re-exported from [`parrot.bots.flows.core.fsm.AgentTaskMachine`](API-Reference-parrot.bots.flows.core.fsm).

## Alias `Artifact`

Re-exported from [`parrot.storage.models.Artifact`](API-Reference-parrot.storage.models).

## Alias `ArtifactRef`

Re-exported from [`parrot.flows.thales.models.ArtifactRef`](API-Reference-parrot.flows.thales.models).

## Alias `ArtifactType`

Re-exported from [`parrot.storage.models.ArtifactType`](API-Reference-parrot.storage.models).

## Alias `Bibliography`

Re-exported from [`parrot.flows.thales.models.Bibliography`](API-Reference-parrot.flows.thales.models).

## Alias `DependencyResults`

Re-exported from [`parrot.bots.flows.core.types.DependencyResults`](API-Reference-parrot.bots.flows.core.types).

## Class `FinalDocumentNode`

Fan-in: rendered slide HTML + bibliography -> persisted final document.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `node_id` | `str` |  |
| `store` | `Any` |  |
| `user_id` | `str` |  |
| `agent_id` | `str` |  |
| `session_id` | `str` |  |
| `slide_node_ids` | `list[str]` |  |
| `bibliography_node_id` | `str` |  |
| `title` | `str` |  |
| `output_dir` | `Optional[Path]` |  |
| `dependencies` | `Set[str]` |  |
| `successors` | `Set[str]` |  |
| `fsm` | `Optional[AgentTaskMachine]` |  |
| `name` | `str` | Node identifier. |

### Method `FinalDocumentNode.model_post_init`

Auto-create FSM and call parent hook (initialises ``self.logger``).

`model_post_init(__context: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `Any` |  |  |

### Method `FinalDocumentNode.execute`

Compose, then persist, the final document (+ optional PDF).

`execute(ctx: FlowContext, deps: DependencyResults, **kwargs: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `FlowContext` |  | The current flow execution context (unused directly). |
| `deps` | `DependencyResults` |  | Mapping keyed by ``slide_node_ids`` (slide HTML) and ``bibliography_node_id`` (JSON ``Bibliography``). |
| `**kwargs` | `Any` | `{}` |  |

Returns: `str` — ``{"final_document": ArtifactRef, "final_pdf": ArtifactRef | None, "warnings": [...]}``.

## Alias `FlowContext`

Re-exported from [`parrot.bots.flows.core.context.FlowContext`](API-Reference-parrot.bots.flows.core.context).

## Alias `Node`

Re-exported from [`parrot.bots.flows.core.node.Node`](API-Reference-parrot.bots.flows.core.node).

## Alias `rasterize_pdf`

Re-exported from [`parrot.flows.thales.rendering.document.rasterize_pdf`](API-Reference-parrot.flows.thales.rendering.document).

## Alias `register_thales_node`

Re-exported from [`parrot.flows.thales.nodes.registry.register_thales_node`](API-Reference-parrot.flows.thales.nodes.registry).

## Alias `render_document`

Re-exported from [`parrot.flows.thales.rendering.document.render_document`](API-Reference-parrot.flows.thales.rendering.document).
