# parrot.bots.flows.authoring.author

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/flows/authoring/author.py)

The node-by-node authoring loop.

Generalises ``parrot.tools.execution_plan.planner.PlanPlanner`` from "one
call writes the whole plan" to "one call writes one node", which is what
makes workflow size independent of prompt size.

Each stage is a single LLM call with a bounded prompt:

======================  ==================================================
stage                   what the prompt carries
======================  ==================================================
``skeleton``            the request + the legal node kinds
``author_node`` (× N)   the skeleton *digest* (one line per node), this
                        node's stub, this kind's JSON Schema, and the
                        catalog slice this kind needs
``author_transitions``  the skeleton digest + the authored node ids
``repair``              the rejected document + the validation report
======================  ==================================================

A per-node call never sees another node's full definition, so a
twenty-node workflow costs twenty small prompts rather than one enormous
one — the property the whole design exists to obtain.

Responses are parsed here rather than through
``AbstractClient.ask(structured_output=...)``. That path calls
``_parse_structured_output``, which falls back to returning raw text when
parsing fails; it would silently swallow exactly the failures a repair round
needs to detect. Same decision, and the same reasoning, as ``PlanPlanner``.

## Class `FlowAuthor`

Authors a workflow one component at a time.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `planner_llm` | `Optional[Union[str, Dict[str, Any], Type[Any], Any]]` |  | See :func:`resolve_planner_client`. Ignored when ``client`` is supplied. |
| `catalog` | `ComponentCatalog` |  | Catalog built from the live registries. |
| `client` | `Any` | `None` | A pre-built client, used as-is. The seam that lets the authoring loop be exercised without a provider — anything implementing ``async ask(prompt, **kwargs)`` and the async context-manager protocol works. |
| `max_nodes` | `int` | `12` | Upper bound on skeleton size — one call per node. |
| `concurrency` | `int` | `4` | How many nodes to author at once. Nodes are independent (dependencies are declared later, by the transition stage), so this is safe to raise. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `client` |  | The resolved planner client. |
| `catalog` |  | The component catalog every prompt is bounded by. |

### Method `FlowAuthor.skeleton`

Author the workflow's shape: ids, kinds and one-line purposes.

`skeleton(description: str, *, engine: str, name: Optional[str] = None) -> BlueprintSkeleton`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `description` | `str` |  | The natural-language request. |
| `engine` | `str` |  | ``"crew"`` or ``"flow"``. |
| `name` | `Optional[str]` | `None` | Optional workflow name; the model picks one when unset. |

Returns: `BlueprintSkeleton` — The parsed skeleton.

Raises:

- `FlowAuthoringError` — If the response does not parse.

### Method `FlowAuthor.author_node`

Author one node in its own bounded call.

The prompt carries the skeleton *digest* — one line per node — never
the other nodes' authored definitions. That is what keeps the
context flat as the workflow grows.

`author_node(stub: NodeStub, skeleton: BlueprintSkeleton) -> BlueprintNode`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `stub` | `NodeStub` |  | The node to author. |
| `skeleton` | `BlueprintSkeleton` |  | The skeleton, for neighbour context. |

Returns: `BlueprintNode` — The authored node.

Raises:

- `FlowAuthoringError` — If the response does not parse.

### Method `FlowAuthor.author_nodes`

Author every node concurrently.

A node that fails after its repair round is dropped rather than
failing the run: a workflow missing one step, with that step named,
is more useful than no workflow at all — and the caller reports it as
``DEGRADED``, never as success.

`author_nodes(skeleton: BlueprintSkeleton) -> tuple[List[BlueprintNode], List[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skeleton` | `BlueprintSkeleton` |  | The skeleton to fill in. |

Returns: `tuple[List[BlueprintNode], List[str]]` — ``(authored_nodes, failed_node_ids)``.

### Method `FlowAuthor.author_transitions`

Author the edges between the authored nodes.

`author_transitions(skeleton: BlueprintSkeleton, nodes: Sequence[BlueprintNode]) -> List[BlueprintTransition]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skeleton` | `BlueprintSkeleton` |  | The skeleton, for purposes and ordering. |
| `nodes` | `Sequence[BlueprintNode]` |  | The nodes that were successfully authored — transitions are constrained to these ids, so a dropped node cannot be referenced. |

Returns: `List[BlueprintTransition]` — The transition list, empty when the workflow has a single node.

Raises:

- `FlowAuthoringError` — If the response does not parse.

### Method `FlowAuthor.repair_transitions`

Re-author transitions with the validation report embedded verbatim.

Transitions are the repair target because that is where cross-node
mistakes land — a dangling reference, a cycle, a predicate reading a
field that does not exist. Per-node errors are repaired by re-running
that node alone.

`repair_transitions(skeleton: BlueprintSkeleton, nodes: Sequence[BlueprintNode], report: Any) -> List[BlueprintTransition]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skeleton` | `BlueprintSkeleton` |  | The skeleton. |
| `nodes` | `Sequence[BlueprintNode]` |  | The authored nodes. |
| `report` | `Any` |  | The failing :class:`ValidationReport`. |

Returns: `List[BlueprintTransition]` — The corrected transitions.

Raises:

- `FlowAuthoringError` — If the repaired response does not parse.

### Method `FlowAuthor.repair_node`

Re-author one node with its validation issues embedded.

`repair_node(stub: NodeStub, skeleton: BlueprintSkeleton, issues: Sequence[Any]) -> BlueprintNode`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `stub` | `NodeStub` |  | The node's skeleton stub. |
| `skeleton` | `BlueprintSkeleton` |  | The skeleton, for neighbour context. |
| `issues` | `Sequence[Any]` |  | The issues raised against this node. |

Returns: `BlueprintNode` — The corrected node.

Raises:

- `FlowAuthoringError` — If the repaired response does not parse.

## Class `FlowAuthoringError`

Raised when a response cannot be parsed into the expected model.

## Function `resolve_planner_client`

Resolve ``planner_llm`` into a live client.

Accepts exactly the formats bots accept for ``llm``/``secondary_llm``, by
delegating to the implementation ``PlanPlanner`` already uses — there is
no second notion of "how you name a model" in this codebase.

`resolve_planner_client(planner_llm: Union[str, Dict[str, Any], Type[Any], Any]) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `planner_llm` | `Union[str, Dict[str, Any], Type[Any], Any]` |  | ``"provider:model"`` string, an ``AbstractClient`` subclass or instance, or a ``model_config`` dict. |

Returns: `Any` — A live, not-yet-entered ``AbstractClient``.
