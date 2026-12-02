# parrot.bots.flows.plan.node

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/bots/flows/plan/node.py)

``PlanToolNode`` — the executor for a plan node inside ``AgentsFlow``.

This is where the architecture's central invariant is actually enforced: a
tool payload goes **to working memory**, and what enters ``FlowContext`` — and
therefore anything a model can ever see — is an :class:`~.models.ArtifactRef`.

Differences from the stock ``parrot.bots.flows.crew.tool_node.ToolNode``, all
deliberate:

``execute_tool`` instead of ``tool.execute``
    ``ToolNode._invoke`` calls the tool object directly, bypassing
    ``ToolManager.execute_tool`` and with it ``_postprocess_result``, the
    result hooks, and permission/credential propagation. A plan node goes
    through the manager.

``ArtifactRef`` instead of ``extract_tool_output``
    ``extract_tool_output`` JSON-encodes the payload into ``ctx.results``.
    For a 40 MB scanner report that is precisely the failure this design
    exists to prevent.

fan-out and guards
    ``for_each`` expands *inside* this node, so the DAG stays static and
    exportable; ``when`` is evaluated here against accumulated facets.

The node is constructed by a ``node_factories["tool"]`` closure (see
:func:`make_tool_node_factory`) so the live ``ToolManager`` and
``WorkingMemoryToolkit`` reach it without being serialised into
``NodeDefinition.config``.

Task-memory correlation (FEAT-538)
----------------------------------

When task memory is enabled the node carries the plan's
run/node/item/attempt identifiers into each dispatch and keeps its attempt
receipt alive across the post-dispatch boundary. That boundary is the whole
problem: :meth:`PlanToolNode._store` runs *after* :meth:`_call_with_retry`
has returned, by which time the dispatcher has reset its per-invocation
context, so an artifact stored there would otherwise have no producer at
all. :meth:`TurnTaskSession.retained_producer` pins the producing attempt
for exactly that window.

Three deliberate refusals to guess:

* A plan node id is **not** a domain step id. Without an explicit
  ``step_mapping`` entry the call keeps ``plan`` provenance and stays
  task-level, and nothing creates a task or a step on a plan's behalf.
* The node's own receipt is the *aggregate* over whatever the manager
  dispatched underneath it. It is distinguishable from those physical
  attempts (they name it as parent) and is never counted as a second
  execution of each of them.
* An attempt whose outcome could not be established is **not** retried.
  An unknown external effect may already have happened; running it again
  because we cannot tell is how a plan performs a side effect twice.
  Ordinary configured transient retries are untouched.

Every one of these is inert when task memory is absent: with no turn
session there is no receipt, no version, and the legacy alias-only
behaviour is preserved exactly (AC13).

## Attribute `MAX_RECORDED_ERRORS`

## Class `PlanToolNode`

Execute one :class:`~.models.PlanNode`, storing payloads out of context.

Frozen Pydantic, like every ``Node``: mutable per-run state lives in
private attributes. The FSM lifecycle is driven by the scheduler — this
class must not touch it.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `plan_node` | `PlanNode` | The node specification being executed. |
| `tool_manager` | `Any` | Live manager used to dispatch the tool. |
| `working_memory` | `Any` | Toolkit whose catalog receives the payloads. |
| `dependencies` | `Set[str]` | Node ids that must complete first. |
| `successors` | `Set[str]` | Node ids dispatched afterwards. |
| `permission_context` | `Optional[Any]` | Optional context forwarded to ``execute_tool``. |
| `plan_run_id` | `Optional[str]` | Identity of the plan run this node belongs to, recorded on every attempt receipt. ``None`` when the executor did not supply one. |
| `step_mapping` | `Dict[str, str]` | Explicit ``{plan_node_id: domain_step_id}`` mapping. Supplying an entry is the ONLY way a plan call is attributed to a specific task step; an unmapped node stays task-level with ``plan`` provenance rather than borrowing its own id as a step id. |
| `is_configured` | `bool` |  |
| `fsm` | `Optional[Any]` |  |
| `name` | `str` | Node identity. |
| `agent` | `'PlanToolNode'` | Self-reference for flow plumbing that reads ``node.agent``. |

### Method `PlanToolNode.model_post_init`

Compile the guard and create the FSM if the base class did not.

`model_post_init(__context: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `Any` |  |  |

### Method `PlanToolNode.configure`

No-op — a tool node needs no LLM configuration.

`configure() -> None`

### Method `PlanToolNode.execute`

Run this node and return its :class:`~.models.ArtifactRef`.

The return value becomes ``ctx.results[node_id]``, so it must stay
small: no payload, no unbounded error list.

`execute(ctx: Any, deps: Any = None, **kwargs: Any) -> ArtifactRef`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  | The live ``FlowContext``. |
| `deps` | `Any` | `None` | Dependency results (unused; state is read from ``ctx``). |
| `**kwargs` | `Any` | `{}` | Forwarded to pre/post actions. |

Returns: `ArtifactRef` — class:`~.models.ArtifactRef` describing what was stored.

## Class `ToolExecutionError`

A plan node's tool call failed after exhausting its retries.

## Class `UnknownToolOutcomeError`

A dispatch whose terminal outcome could not be established.

The typed non-retryable outcome the specification requires (§ Failure
Modes). It is raised *instead of* a retry, never after one: the tool's
external effect may already have happened, and repeating it because
the runtime could not read its own record is precisely the duplicate
side effect the plan retry policy must not cause.

Subclasses :class:`ToolExecutionError` so existing per-item error
handling (``for_each.on_item_error``) keeps working unchanged.

## Function `make_tool_node_factory`

Build the ``node_factories["tool"]`` callable for ``from_definition``.

The live ``ToolManager`` and ``WorkingMemoryToolkit`` reach each node
through this closure rather than through ``NodeDefinition.config``, which
is a plain JSON dict — that is exactly the case ``node_factories`` exists
for, and it is what lets the analyst agent read the same catalog the
executor wrote.

The plan-run correlation travels the same way and for the same reason:
``plan_run_id`` and ``step_mapping`` are runtime bindings, not plan
text, so a plan file can never author its own step attribution.

`make_tool_node_factory(tool_manager: Any, working_memory: Any, *, permission_context: Optional[Any] = None, plan_run_id: Optional[str] = None, step_mapping: Optional[Mapping[str, str]] = None) -> Callable[[Any, Set[str], Set[str]], PlanToolNode]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_manager` | `Any` |  | The agent's manager; nodes dispatch through it. |
| `working_memory` | `Any` |  | The shared ``WorkingMemoryToolkit`` instance. |
| `permission_context` | `Optional[Any]` | `None` | Optional context forwarded to ``execute_tool``. |
| `plan_run_id` | `Optional[str]` | `None` | Identity of this plan run, recorded on every attempt receipt when task memory is enabled. |
| `step_mapping` | `Optional[Mapping[str, str]]` | `None` | Explicit ``{plan_node_id: domain_step_id}`` mapping. Unmapped nodes stay task-level with ``plan`` provenance; a plan node id is never used as a step id by default. |

Returns: `Callable[[Any, Set[str], Set[str]], PlanToolNode]` — A factory called as ``factory(node_def, deps, succs) -> PlanToolNode`` once per ``run_flow()``.
