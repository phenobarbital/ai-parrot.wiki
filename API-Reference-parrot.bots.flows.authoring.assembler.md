# parrot.bots.flows.authoring.assembler

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/bots/flows/authoring/assembler.py)

Deterministic assembly: nodes + transitions → blueprint → a real definition.

No LLM runs here. The authoring stages produce fragments — a skeleton, one
node per call, a transition list — and this module joins them and compiles
the result into whichever engine's definition was asked for.

Keeping the join deterministic is the point of the whole design. A model that
had to emit a complete, internally-consistent ``CrewDefinition`` in one shot
would have to hold every node, every name and both engines' conventions in
context at once. Here it only ever has to get one node right at a time, and
the parts that are pure bookkeeping — sentinel nodes, edge direction, which
name an edge refers to — are done in code that cannot drift.

## Class `AssemblyError`

Raised when fragments cannot be joined into a coherent blueprint.

## Function `assemble`

Join authored fragments into one :class:`WorkflowBlueprint`.

Nodes are ordered to match the skeleton rather than the order they
finished authoring in, because they are authored concurrently and a
workflow whose node order changed between runs would be needlessly
non-reproducible.

Transitions that reference a node which failed to author are dropped —
keeping them would produce a blueprint that fails referential validation
for a reason the model cannot act on. The caller learns which nodes went
missing by diffing against the skeleton.

`assemble(skeleton: BlueprintSkeleton, nodes: Sequence[BlueprintNode], transitions: Sequence[BlueprintTransition], *, shared_tools: Optional[Sequence[str]] = None) -> WorkflowBlueprint`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skeleton` | `BlueprintSkeleton` |  | The stage-1 skeleton, which fixes name, engine and order. |
| `nodes` | `Sequence[BlueprintNode]` |  | Authored nodes. May be shorter than the skeleton if some failed. |
| `transitions` | `Sequence[BlueprintTransition]` |  | Authored transitions. |
| `shared_tools` | `Optional[Sequence[str]]` | `None` | Tools granted to every agent in the workflow. |

Returns: `WorkflowBlueprint` — The assembled blueprint.

Raises:

- `AssemblyError` — If no node survived, or a node is not in the skeleton.

## Function `to_crew_definition`

Compile a blueprint into a :class:`CrewDefinition`.

Agents are built inline from ``agent_class``/``system_prompt``/``tools``;
``kind="tool"`` nodes become ``ToolNodeDefinition``s.

Transitions become ``FlowRelation``s keyed by the **effective display
name** — ``AgentDefinition.name or agent_id`` — because that is what
``AgentCrew.from_definition`` keys ``crew.agents`` by and therefore what
relations resolve against. Getting this wrong does not raise: the
relation silently resolves to nothing and the edge disappears. Here the
blueprint id is used as *both* ``agent_id`` and ``name``, which makes the
two identical and the trap unreachable.

`to_crew_definition(blueprint: WorkflowBlueprint, *, tenant: str = 'global') -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `blueprint` | `WorkflowBlueprint` |  | A validated blueprint with ``engine="crew"``. |
| `tenant` | `str` | `'global'` | Tenant for crew isolation. |

Returns: `Any` — A ``CrewDefinition``.

Raises:

- `AssemblyError` — If the blueprint targets a different engine, holds a
node kind a crew cannot express, or carries a transition
``instruction`` a crew relation has nowhere to put.

## Function `to_flow_definition`

Compile a blueprint into a :class:`FlowDefinition`.

Adds the ``__start__``/``__end__`` sentinels and wires them to the graph's
roots and leaves, exactly as ``parrot.bots.flows.plan.compile`` does — a
model never has to reason about entry and exit.

`to_flow_definition(blueprint: WorkflowBlueprint) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `blueprint` | `WorkflowBlueprint` |  | A validated blueprint with ``engine="flow"``. |

Returns: `Any` — A ``FlowDefinition``.

Raises:

- `AssemblyError` — If the blueprint targets a different engine.
