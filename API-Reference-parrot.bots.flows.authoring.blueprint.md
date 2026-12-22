# parrot.bots.flows.authoring.blueprint

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/bots/flows/authoring/blueprint.py)

``WorkflowBlueprint`` — the one artifact an authoring model produces.

The blueprint exists because ``CrewDefinition`` and ``FlowDefinition`` are
asymmetric in ways no single prompt can straddle:

===================  ==============================  ============================
                     CrewDefinition                  FlowDefinition
===================  ==============================  ============================
agent reference      inline (class + config +        ``agent_ref`` resolved from
                     system_prompt) — *constructs*   ``AgentRegistry`` — *looks
                     the agent                       up* an existing agent
edges                ``FlowRelation`` by effective   ``EdgeDefinition`` by node
                     display name, unconditional     id, 5 conditions + CEL
execution mode       explicit field                  implied by the DAG
tool node            ``ToolNodeDefinition``          ``type: "tool"``
===================  ==============================  ============================

Asking a model to emit either target directly means teaching it both sets of
rules and hoping it picks the right one. Instead it emits *this* — one flat,
engine-neutral shape — and ``assembler.py`` absorbs the asymmetry in
deterministic code. Same split as ``ExecutionPlan`` → ``to_flow_definition``,
for the same reason: the surface a model writes should be the smallest one
that can express the intent, not the one the executor happens to consume.

Every model is closed (``extra="forbid"``). A hallucinated field must fail
loudly here, while a repair round can still fix it, rather than being
dropped on the floor and discovered as a missing workflow step later.

## Class `BlueprintNode`

A fully authored node.

Which fields apply depends on ``kind``; the model validator enforces the
combinations rather than leaving a half-specified node to fail later at
compile or run time.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  | lower_snake_case node id, matching its stub |
| `kind` | `NodeKind` |  |  |
| `title` | `str` | `''` | Human-readable display name |
| `purpose` | `str` | `''` | What this node does |
| `agent_ref` | `Optional[str]` | `None` | Name of an agent already registered in the AgentRegistry. Required when engine='flow'. |
| `agent_class` | `Optional[str]` | `None` | Agent class to construct (engine='crew' only), e.g. 'BasicAgent' |
| `system_prompt` | `Optional[str]` | `None` | System prompt for an inline agent |
| `model` | `Optional[str]` | `None` | LLM as 'provider:model', e.g. 'openai:gpt-4o' |
| `tools` | `List[str]` |  | Tool names from the catalog. Never invent a name. |
| `tool` | `Optional[str]` | `None` | Catalog tool name executed by a tool node |
| `args` | `List[Any]` |  |  |
| `kwargs` | `Dict[str, Any]` |  |  |
| `config` | `Dict[str, Any]` |  | Type-specific config, validated against the node type's schema |

## Class `BlueprintSkeleton`

The workflow's shape, before any node is filled in.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Human-readable workflow name |
| `description` | `str` | `''` | What the workflow accomplishes |
| `engine` | `Engine` |  | 'crew' builds agents inline from the blueprint; 'flow' resolves existing agents from the AgentRegistry by agent_ref |
| `nodes` | `List[NodeStub]` |  |  |

### Method `BlueprintSkeleton.summarize`

Render the one-line-per-node digest given to per-node calls.

`summarize() -> str`

Returns: `str` — A compact listing: enough for a node to know its neighbours exist and what they do, without carrying their full definitions.

## Class `BlueprintTransition`

A directed edge between blueprint nodes.

``condition``/``predicate`` are expressible for both engines but only
*meaningful* for ``flow``; the validator rejects them for a crew rather
than compiling them away silently, since a dropped condition changes
what the workflow does.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `Union[str, List[str]]` |  | Upstream node id(s) |
| `target` | `Union[str, List[str]]` |  | Downstream node id(s) |
| `condition` | `Literal['always', 'on_success', 'on_error', 'on_timeout', 'on_condition']` | `'on_success'` |  |
| `predicate` | `Optional[str]` | `None` | CEL expression, required when condition='on_condition'. Only 'result', 'error' and 'ctx' are in scope. |
| `instruction` | `Optional[str]` | `None` | Prompt override for the target node(s) |

### Method `BlueprintTransition.source_ids`

Normalise ``source`` to a list.

`source_ids() -> List[str]`

Returns: `List[str]`

### Method `BlueprintTransition.target_ids`

Normalise ``target`` to a list.

`target_ids() -> List[str]`

Returns: `List[str]`

## Attribute `NODE_ID_RE`

## Class `NodeStub`

One line of the skeleton: what a node is, before it is authored.

The skeleton stage emits these and nothing else. They are what every
per-node call sees of the *other* nodes, which is what keeps a long
workflow from filling the context window.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  | lower_snake_case node id, unique in the workflow |
| `kind` | `NodeKind` |  | What sort of node this is |
| `purpose` | `str` |  | One or two sentences: what this node does and why it exists |

## Class `WorkflowBlueprint`

The assembled, engine-neutral workflow.

Produced by ``assembler.assemble`` from a skeleton plus its authored
nodes and transitions; consumed by ``validate_blueprint`` and then by
one of the two compilers.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `description` | `str` | `''` |  |
| `engine` | `Engine` |  |  |
| `execution_mode` | `Literal['sequential', 'parallel', 'flow', 'loop']` | `'flow'` |  |
| `nodes` | `List[BlueprintNode]` |  |  |
| `transitions` | `List[BlueprintTransition]` |  |  |
| `shared_tools` | `List[str]` |  | Tools every agent in the workflow gets |

### Method `WorkflowBlueprint.node_ids`

Node ids in declaration order.

`node_ids() -> List[str]`

Returns: `List[str]`

### Method `WorkflowBlueprint.node`

Look up one node by id.

`node(node_id: str) -> Optional[BlueprintNode]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  |  |

Returns: `Optional[BlueprintNode]`
