# parrot.bots.flows.flow.flow

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/bots/flows/flow/flow.py)

AgentsFlow — DAG execution engine (FEAT-163).

The new executor replaces ``parrot/bots/flow/fsm.py:AgentsFlow`` with an
event-driven scheduler consuming ``parrot.bots.flows.core`` primitives.

See sdd/specs/agentsflow-refactor-spec3.spec.md for the full design.

## Class `AgentsFlow`

DAG executor consuming ``parrot.bots.flows.core`` primitives.

This is the new-style flow executor that replaces the legacy
``parrot.bots.flow.fsm.AgentsFlow``. It operates on a graph of ``Node``
instances materialized from a ``FlowDefinition`` (see ``from_definition``)
or built programmatically via ``add_node``.

Inherits ``PersistenceMixin`` for async result persistence.
Does **not** inherit ``SynthesisMixin`` — use the ``synthesize_results``
util as an ``on_complete`` hook instead (spec §1 Goals + §5 AC).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Human-readable name for this flow instance (used in logs). |
| `definition` | `Optional[FlowDefinition]` | `None` | Optional ``FlowDefinition`` captured for reference. |
| `agent_registry` | `Optional[AgentRegistry]` | `None` | Optional ``AgentRegistry`` bound to the flow's execution context. Used by ``from_definition`` (TASK-1068) for eager agent resolution. |
| `on_node_event` | `Optional[Union[Callable[[str, str, Dict[str, Any]], Any], Sequence[Callable[[str, str, Dict[str, Any]], Any]]]]` | `None` | Optional callback ``(event, node_id, info) -> None`` (sync or async) — or a sequence of them — invoked by the scheduler on lifecycle transitions. ``event`` is one of ``"flow_started"``, ``"node_started"``, ``"node_completed"``, ``"node_failed"``, ``"node_skipped"``, ``"flow_completed"`` (flow-level events carry ``node_id=""``). ``info`` carries ``"flow"`` (name) and ``"context"`` (the run's FlowContext), plus per-event extras: ``"duration_ms"`` on completions and failures, ``"error"``/``"error_type"`` on failures, ``"node_count"`` on flow_started, and ``"status"`` + outcome counts on flow_completed. Exceptions raised by a callback are logged, never propagated. More listeners can be attached later via :meth:`add_node_event_listener`. |
| `checkpoint` | `bool` | `False` | Enable AgentsFlow state checkpointing (FEAT-399). Default ``False`` — zero behavior change when omitted. |
| `checkpoint_retention` | `Optional[int]` | `None` | Ephemeral (Redis) checkpoint TTL in seconds. Defaults to ``FLOW_CHECKPOINT_REDIS_TTL``. |
| `checkpoint_history` | `Optional[int]` | `None` | Max retained checkpoints per flow. Defaults to ``FLOW_CHECKPOINT_HISTORY``. |
| `checkpoint_include_responses` | `bool` | `False` | Include raw per-node responses in checkpoints (heavy; results-only by default). |
| `checkpoint_definition` | `Optional[FlowDefinition]` | `None` | Optional externally-supplied ``FlowDefinition`` embedded in every checkpoint instead of the result of ``self.to_definition()``. Required for any explicit-edge graph with callable predicates — those fail ``to_definition()`` (line 652) since a Python callable cannot round-trip through a declarative definition. ``None`` (default) keeps the historical behavior of deriving the definition via ``to_definition()``. |
| `checkpoint_shared_data` | `Optional[Callable[[FlowContext], Dict[str, Any]]]` | `None` | Optional ``(ctx) -> dict[str, Any]`` projector used instead of the raw ``ctx.shared_data`` mapping when building every checkpoint. See ``FlowCheckpointer.__init__``'s ``shared_data_projector`` for the full rationale (never persist live objects). ``None`` (default) keeps the historical behavior. |
| `checkpoint_input` | `Optional[CheckpointInputMetadata]` | `None` | Optional immutable ``CheckpointInputMetadata`` embedded on every checkpoint this flow builds. Compared against ``resume(expected_input=...)`` to reject reusing a ``run_id`` whose recorded input no longer matches. ``None`` (default, the only value generic non-dev-workflow callers ever pass) leaves ``FlowCheckpoint.input_metadata`` unset. |
| `checkpoint_required` | `bool` | `False` | When True, the explicit-mode scheduler awaits ``FlowCheckpointer.checkpoint(ctx)`` after every successful node's ``mark_completed()`` (and after any retry-reset is applied) and BEFORE dispatching any downstream/back-edge target — a required persistence barrier, not best-effort telemetry. A ``CheckpointPersistenceError`` (including a lost resume lease) fails the run: already-active sibling tasks are cancelled and no new work is dispatched. Required mode also bypasses the fire-and-forget ``make_listener()`` write path entirely — the awaited barrier is the sole persistence mechanism (spec §7: "required persistence must not run through make_listener()"). Default ``False`` keeps the existing best-effort listener path byte-for-byte unchanged. |
| `durable` | `bool` | `False` | Write-through every checkpoint to the durable store too. |
| `checkpoint_store` | `Optional[Union[str, CheckpointStore]]` | `None` | Ephemeral ``CheckpointStore`` name/instance/None (env fallback) — resolved via ``get_checkpoint_store()``. |
| `durable_store` | `Optional[Union[str, CheckpointStore]]` | `None` | Durable ``CheckpointStore`` name/instance/None. |
| `flow_id` | `Optional[str]` | `None` | Stable identifier for this flow run, used as the checkpoint key. Auto-generated (UUID4) when omitted. |
| `persist_results` | `bool` | `True` | Opt-out for result persistence (FEAT-147). |
| `result_storage` | `Union[str, 'ResultStorage', None]` | `None` | Backend name/instance for ``ResultStorage`` resolution; ignored when ``persist_results`` is ``False``. |
| `**kwargs` | `Any` | `{}` | Forwarded to ``PersistenceMixin`` (and ultimately ``object.__init__``). |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `flow_id` | `str` |  |

### Method `AgentsFlow.add_node`

Add a ``Node`` instance to the internal graph.

`add_node(node: Node) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `Node` |  | The ``Node`` to add. Its ``node_id`` must be unique within this flow. |

Raises:

- `ValueError` — If a node with the same ``node_id`` is already present.

### Method `AgentsFlow.add_edge`

Declare a transition edge between two programmatically-added nodes.

When at least one edge is declared, the scheduler switches to
explicit-edge mode: dependencies are derived from the edge list
(``Node.dependencies`` / ``Node.successors`` are no longer required)
and join semantics become OR-join with skip-propagation — a node is
dispatched once **all** incoming edges are resolved (source completed,
failed, or skipped) and **at least one** of them fired; if none fired,
the node is marked skipped and the skip propagates downstream.

`add_edge(from_: str, to: str, *, condition: str = 'always', predicate: Optional[Union[str, Callable[[Any], bool]]] = None) -> FlowEdge`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `from_` | `str` |  | Source node_id. |
| `to` | `str` |  | Target node_id. |
| `condition` | `str` | `'always'` | One of ``EDGE_CONDITIONS``. Defaults to ``"always"`` (fires when the source completes without error). When a ``predicate`` is supplied the condition is promoted to ``"on_condition"`` automatically. |
| `predicate` | `Optional[Union[str, Callable[[Any], bool]]]` | `None` | CEL expression string or Python callable ``(source_result) -> bool``. |

Returns: `FlowEdge` — The created :class:`FlowEdge`.

Raises:

- `ValueError` — On unknown ``condition``, or ``"on_condition"``
without a ``predicate``.

### Method `AgentsFlow.add_node_event_listener`

Attach an additional node-event listener.

Listeners are invoked in registration order with the same
``(event, node_id, info)`` contract as the constructor's
``on_node_event`` parameter. Use this to compose several consumers
(e.g. a Redis publisher plus a lifecycle-telemetry adapter).

`add_node_event_listener(callback: Callable[[str, str, Dict[str, Any]], Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `callback` | `Callable[[str, str, Dict[str, Any]], Any]` |  | Sync or async callable ``(event, node_id, info)``. |

### Method `AgentsFlow.from_definition`

Materialize an executable ``AgentsFlow`` from a ``FlowDefinition``.

Eagerly resolves every ``NodeDefinition.agent_ref`` against
``agent_registry`` at construction time so mis-configured refs fail
fast (spec §8 OQ-5). The returned flow stores the definition and a
pre-resolved ``{node_id: AgentLike}`` map; actual ``Node`` instances
are re-created fresh inside each ``run_flow()`` call for concurrent
safety (B-lite contract — TASK-1067 ``_materialize_nodes``).

`from_definition(definition: FlowDefinition, *, agent_registry: Optional[AgentRegistry] = None, node_factories: Optional[dict[str, Callable[['NodeDefinition', set[str], set[str]], Node]]] = None, checkpoint: Optional[bool] = None, checkpoint_retention: Optional[int] = None, checkpoint_history: Optional[int] = None, checkpoint_include_responses: Optional[bool] = None, durable: Optional[bool] = None, checkpoint_store: Optional[Union[str, CheckpointStore]] = None, durable_store: Optional[Union[str, CheckpointStore]] = None, flow_id: Optional[str] = None) -> 'AgentsFlow'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definition` | `FlowDefinition` |  | A validated ``FlowDefinition``. Cycle detection and referential integrity are enforced by ``FlowDefinition``'s own model-validators (TASK-1064); they are not re-checked here. |
| `agent_registry` | `Optional[AgentRegistry]` | `None` | ``AgentRegistry`` used to resolve ``agent_ref`` strings. If ``None``, ``from_definition`` raises ``ValueError`` (no global singleton is assumed). |
| `node_factories` | `Optional[dict[str, Callable[['NodeDefinition', set[str], set[str]], Node]]]` | `None` | Optional ``{node_type: factory}`` map for custom (non ``agent``/``start``/``end``) node types. ``factory`` is called as ``factory(node_def, deps, succs) -> Node`` inside ``_materialize_nodes()`` (fresh per ``run_flow()``), letting the node close over live dependencies (dispatcher, toolkits, …) that cannot travel through the plain ``NodeDefinition.config`` dict. Node types still must be registered in ``NODE_REGISTRY``. |
| `checkpoint` | `Optional[bool]` | `None` | Explicit override for checkpointing (FEAT-399). When ``None`` (default), falls back to ``definition.metadata.checkpoint``. A constructor-level override always wins over the metadata block. |
| `checkpoint_retention` | `Optional[int]` | `None` | See ``AgentsFlow.__init__``; falls back to ``definition.metadata.checkpoint_retention`` when ``None``. |
| `checkpoint_history` | `Optional[int]` | `None` | See ``AgentsFlow.__init__``; falls back to ``definition.metadata.checkpoint_history`` when ``None``. |
| `checkpoint_include_responses` | `Optional[bool]` | `None` | See ``AgentsFlow.__init__``; falls back to ``definition.metadata.checkpoint_include_responses``. |
| `durable` | `Optional[bool]` | `None` | See ``AgentsFlow.__init__``; falls back to ``definition.metadata.durable`` when ``None``. |
| `checkpoint_store` | `Optional[Union[str, CheckpointStore]]` | `None` | See ``AgentsFlow.__init__``. |
| `durable_store` | `Optional[Union[str, CheckpointStore]]` | `None` | See ``AgentsFlow.__init__``. |
| `flow_id` | `Optional[str]` | `None` | See ``AgentsFlow.__init__``. |

Returns: `'AgentsFlow'` — Configured ``AgentsFlow`` instance ready to ``run_flow()``.

Raises:

- `ValueError` — If ``agent_registry`` is ``None`` or if any
``NodeDefinition.type`` is not in ``NODE_REGISTRY``.
- `AgentNotFoundError` — If any ``NodeDefinition.agent_ref`` cannot be
resolved in ``agent_registry``.

### Method `AgentsFlow.to_definition`

Export this flow's graph to a ``FlowDefinition`` (spec §3 Module 7).

For a flow already built via ``from_definition()``, returns the
bound ``FlowDefinition`` unchanged. For a programmatic flow (built
via ``add_node``/``add_edge``), inverts the mapping performed by
``from_definition``/``_materialize_nodes`` to construct one: every
node's type must be registered in ``NODE_REGISTRY``, and every
``agent``-type node must expose a resolvable string ``agent_ref``
(its wrapped agent's ``.name``). This is a pure export — it never
mutates the flow.

`to_definition() -> FlowDefinition`

Returns: `FlowDefinition` — A validated ``FlowDefinition`` equivalent to this flow's graph.

Raises:

- `FlowNotExportableError` — If a node's class is not registered in
``NODE_REGISTRY``, an ``agent``-type node has no resolvable
string ``agent_ref``, or an edge's ``predicate`` is a live
Python callable (only CEL expression strings round-trip).

### Method `AgentsFlow.run_flow`

Run the flow DAG with event-driven scheduling.

Each node runs as a separate ``asyncio.create_task``; a single
``asyncio.Queue`` collects completion events. The scheduler dispatches
downstream nodes incrementally — fast nodes do not wait for slow siblings.
FSM transitions are managed here, outside of ``Node.execute()``.

Fresh Node instances are materialized at the start of each call via
``_materialize_nodes()`` so concurrent invocations on the same
``AgentsFlow`` instance do NOT share FSM state (B-lite contract).

When checkpointing is enabled (``checkpoint=True``, or this instance
was produced by ``resume()``), a ``FlowCheckpointer`` is attached for
the duration of this call: its listener is registered, the resume
lease is acquired (skipped if already held by ``resume()``), and
``checkpointer.aclose()`` always runs in a ``finally`` block —
checkpoint write failures never fail or block this call (spec §7).

`run_flow(ctx: Optional[Union[FlowContext, str]] = None, *, on_complete: Tuple[Callable[[FlowContext, FlowResult], Awaitable[None]], ...] = ()) -> FlowResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Optional[Union[FlowContext, str]]` | `None` | Optional pre-built ``FlowContext`` or a string prompt. If a string is provided, a FlowContext is created with ``initial_task`` set to that string. If ``None`` and this instance holds a resume-seeded context (from ``AgentsFlow.resume()``), that seeded context is used (consumed once). Otherwise a new FlowContext is created with an empty task. |
| `on_complete` | `Tuple[Callable[[FlowContext, FlowResult], Awaitable[None]], ...]` | `()` | Tuple of async callables invoked after the main loop. Each receives ``(ctx, result)``; exceptions are caught and logged but do NOT affect ``FlowResult.status``. |

Returns: `FlowResult` — Aggregated ``FlowResult`` describing the run.

Raises:

- `FlowNotExportableError` — If ``checkpoint=True`` and this flow's
graph cannot be exported (fail-fast, before any node runs).
- `FlowLockedError` — If checkpointing is enabled and another holder
already holds the resume lease for this ``flow_id``.

### Method `AgentsFlow.suspend`

Suspend this flow: dump ephemeral history to durable storage.

Copies the ephemeral store's retained checkpoint history to the
durable store, then writes a final ``status="suspended"``
checkpoint to both — usable mid-run (e.g. from a signal handler or
the graceful-shutdown recovery service) as well as standalone.

`suspend() -> FlowCheckpoint`

Returns: `FlowCheckpoint` — The final ``status="suspended"`` ``FlowCheckpoint``.

Raises:

- `ValueError` — If this flow has no active checkpointer (checkpointing
was never enabled for it) or no active run to snapshot.

### Method `AgentsFlow.resume`

Reconstruct and resume a checkpointed flow (spec §3 Module 7).

Loads the checkpoint (durable store first, ephemeral fallback),
acquires the resume lease fail-fast, rebuilds the flow via
``from_definition()`` (or ``flow_factory``, see below), and seeds a
``FlowContext`` from the checkpoint so completed nodes are never
re-executed when the returned flow's ``run_flow()`` is called.

`resume(flow_id: str, checkpoint_id: Optional[int] = None, *, agent_registry: AgentRegistry, store: Optional[Union[str, CheckpointStore]] = None, durable_store: Optional[Union[str, CheckpointStore]] = None, flow_factory: Optional[Callable[[FlowDefinition], 'AgentsFlow']] = None, seed_context: Optional[FlowContext] = None, expected_input: Optional[CheckpointInputMetadata] = None) -> 'AgentsFlow'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_id` | `str` |  | The flow run's identifier (checkpoint key). |
| `checkpoint_id` | `Optional[int]` | `None` | Optional specific checkpoint to resume/re-fork from; defaults to the latest checkpoint for ``flow_id``. |
| `agent_registry` | `AgentRegistry` |  | ``AgentRegistry`` used to re-resolve agent refs (required — same contract as ``from_definition()``). |
| `store` | `Optional[Union[str, CheckpointStore]]` | `None` | Ephemeral ``CheckpointStore`` name/instance/None (env fallback). |
| `durable_store` | `Optional[Union[str, CheckpointStore]]` | `None` | Durable ``CheckpointStore`` name/instance/None. Checked first when given; falls back to the ephemeral store. |
| `flow_factory` | `Optional[Callable[[FlowDefinition], 'AgentsFlow']]` | `None` | Optional ``(definition) -> AgentsFlow`` that rebuilds the graph instead of ``from_definition()``. **Required for any flow whose routing depends on more than the node topology**, for two reasons that compound:  * ``from_definition()`` reconstructs a custom node type through   the generic fallback ``cls(node_id=…, dependencies=…,   successors=…)``. For a node whose fields all have defaults   that does not raise — it silently produces a node with every   live dependency (agents, repositories, clients) set to   ``None``. Passing ``node_factories`` would fix this half. * A flow rebuilt from a definition has ``self._definition`` set,   and ``run_flow()`` selects the explicit-edge scheduler with   ``self._definition is None and bool(self._edges)``. So a   resumed flow silently drops to AND-join semantics with no   back-edge detection and **no predicate evaluation at all**,   however the original was built. ``node_factories`` cannot fix   this half.  Handing the caller its own builder back fixes both at once: it already has a function that produces the graph exactly as it was. ``None`` keeps the historical behaviour. |
| `seed_context` | `Optional[FlowContext]` | `None` | Optional caller-created live ``FlowContext`` (e.g. one already bound to a fresh ``SessionHost``, dispatcher, or trace context for this process). When given, resume seeds *this* context in place — via ``mark_completed()`` only, which never touches ``shared_data``/``agent_registry``/ ``synthesis_client``/``trace_context`` — instead of building a brand-new internal ``FlowContext``. The caller's live objects are therefore never overwritten by checkpoint data. ``None`` keeps the historical behaviour of seeding a fresh context. |
| `expected_input` | `Optional[CheckpointInputMetadata]` | `None` | Optional ``CheckpointInputMetadata`` the caller expects this checkpoint to carry (spec §2 step 2: "A checkpoint hit must match the expected fingerprint"). When given, resume raises ``CheckpointFingerprintMismatchError`` if the loaded checkpoint's ``input_metadata`` is missing or does not equal ``expected_input`` — reusing a ``run_id`` across an incompatible workflow, topology version, or input fingerprint must fail loudly instead of silently resuming the wrong run. Checked fail-fast, before the resume lease is acquired. ``None`` (default) skips this check entirely. |

Returns: `'AgentsFlow'` — A configured ``AgentsFlow`` instance ready for ``run_flow()`` (with no arguments — the resume-seeded context is used automatically).

Raises:

- `CheckpointNotFoundError` — If no matching checkpoint exists
(missing or TTL-expired).
- `FlowLockedError` — If another holder already holds the resume
lease for ``flow_id``.
- `ValueError` — If ``flow_factory`` returns a graph missing a node the
checkpoint recorded as completed.
- `CheckpointFingerprintMismatchError` — If ``expected_input`` is given
and does not match the loaded checkpoint's ``input_metadata``.

## Class `CompletionEvent`

Event pushed to the scheduler's completion queue when a node finishes.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  |  |
| `result` | `Any` | `None` |  |
| `error` | `Optional[BaseException]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  | Identifier of the node that finished. |
| `result` | `Any` | `None` | The result value returned by the node (``None`` on error). |
| `error` | `Optional[BaseException]` | `None` | The exception raised by the node (``None`` on success). |

## Class `DecisionNode`

Wraps the legacy DecisionFlowNode as a frozen Pydantic Node.

Holds a ``DecisionNodeConfig`` and a dict of participating agents;
constructs a fresh ``DecisionFlowNode`` on each ``execute()`` call so
per-run state is isolated (B-lite contract).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `node_id` | `str` |  |
| `decision_config` | `DecisionNodeConfig` |  |
| `agents` | `Dict[str, Any]` | Participating agents forwarded to DecisionFlowNode.  Typed as Dict[str, Any] because arbitrary agent types (BasicAgent, AbstractBot, etc.) are allowed. |
| `dependencies` | `Set[str]` |  |
| `successors` | `Set[str]` |  |
| `fsm` | `Optional[AgentTaskMachine]` |  |
| `name` | `str` | Node identifier. |

### Method `DecisionNode.model_post_init`

Auto-create FSM and call parent hook.

`model_post_init(__context: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `Any` |  |  |

### Method `DecisionNode.execute`

Execute the decision node.

Constructs a fresh legacy DecisionFlowNode from the stored config and
agents, calls its .ask() method with a prompt derived from the context,
and returns the DecisionResult.

`execute(ctx: FlowContext, deps: DependencyResults, **kwargs: Any) -> DecisionResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `FlowContext` |  | The current flow execution context. |
| `deps` | `DependencyResults` |  | Results from completed dependencies. |
| `**kwargs` | `Any` | `{}` | Extra execution context (session_id, user_id, timeout, …). |

Returns: `DecisionResult` — DecisionResult with final_decision and voting details.

## Attribute `EDGE_CONDITIONS`

## Class `FlowEdge`

Programmatic transition edge between two nodes.

Counterpart of the declarative ``EdgeDefinition`` for flows built with
``add_node()`` / ``add_edge()`` instead of a ``FlowDefinition``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `from_` | `str` |  |  |
| `to` | `str` |  |  |
| `condition` | `str` | `'always'` |  |
| `predicate` | `Optional[Union[str, Callable[[Any], bool]]]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `from_` | `str` |  | Source node_id. |
| `to` | `str` |  | Target node_id. |
| `condition` | `str` | `'always'` | One of ``EDGE_CONDITIONS``. ``"on_condition"`` requires a ``predicate``. |
| `predicate` | `Optional[Union[str, Callable[[Any], bool]]]` | `None` | Either a CEL expression string or a Python callable ``(source_result) -> bool`` evaluated against the source node's result when ``condition == "on_condition"``. |

## Class `InteractiveDecisionFlowNode`

DAG-executor wrapper for the CLI-blocking interactive decision node.

Registered in NODE_REGISTRY under ``"interactive_decision"``.  The
canonical implementation (with the interactive prompt logic) lives in
:class:`parrot.bots.flows.flow.nodes.InteractiveDecisionNode`.

This wrapper delegates ``execute()`` to a fresh canonical node per
invocation so per-run state is isolated.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `node_id` | `str` |  |
| `question` | `str` |  |
| `options` | `List[str]` |  |
| `dependencies` | `Set[str]` |  |
| `successors` | `Set[str]` |  |
| `fsm` | `Optional[AgentTaskMachine]` |  |
| `name` | `str` | Node identifier. |

### Method `InteractiveDecisionFlowNode.model_post_init`

Auto-create FSM and call parent hook.

`model_post_init(__context: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `Any` |  |  |

### Method `InteractiveDecisionFlowNode.execute`

Present a CLI menu and return the user's selection as a DecisionResult.

Uses the canonical nodes.InteractiveDecisionNode implementation via
delegation — constructs a fresh node per execute() call so per-run
state is isolated.

`execute(ctx: FlowContext, deps: DependencyResults, **kwargs: Any) -> DecisionResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `FlowContext` |  | The current flow execution context. |
| `deps` | `DependencyResults` |  | Results from completed dependencies. |
| `**kwargs` | `Any` | `{}` | Extra execution context forwarded to the node. |

Returns: `DecisionResult` — DecisionResult with the user's selection in final_decision.

## Attribute `InteractiveDecisionNode`

## Attribute `NODE_REGISTRY`

Module-level mapping of node type name → Node subclass.

Populated at module load time by ``register_node()`` calls at the bottom of
this file (core types: ``"agent"``, ``"start"``, ``"end"``) and by
``TASK-1066`` for ``"decision"``, ``"interactive_decision"``, ``"synthesis"``.

Type: `dict[str, Type[Node]]`

## Class `SynthesisNode`

In-graph result synthesis using the ``synthesize_results`` util.

Acts as a leaf or near-leaf node that aggregates upstream agent results
and passes them to the shared ``synthesize_results`` function (TASK-1063).
The result is a string summary.

The ``ctx.synthesis_client`` attribute must be set before the scheduler
runs this node (or a RuntimeError is raised).

NOTE: FEAT-196 deferred — once the scheduler exposes a partial FlowResult
on the context, pass it directly to ``synthesize_results`` instead of
constructing a minimal view from ``deps``. Tracked as tech debt post-migration.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `node_id` | `str` |  |
| `dependencies` | `Set[str]` |  |
| `successors` | `Set[str]` |  |
| `fsm` | `Optional[AgentTaskMachine]` |  |
| `name` | `str` | Node identifier. |

### Method `SynthesisNode.model_post_init`

Auto-create FSM and call parent hook.

`model_post_init(__context: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `Any` |  |  |

### Method `SynthesisNode.execute`

Run LLM synthesis over the accumulated dependency results.

Builds a minimal ``FlowResult``-like view from ``deps`` and delegates
to ``synthesize_results(ctx, partial_result)``.

`execute(ctx: FlowContext, deps: DependencyResults, **kwargs: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `FlowContext` |  | The current flow execution context. Must have ``synthesis_client`` set (see ``FlowContext.synthesis_client``). |
| `deps` | `DependencyResults` |  | Mapping of completed dependency node_id → result string. |
| `**kwargs` | `Any` | `{}` | Forwarded to ``synthesize_results`` (max_tokens, temperature, user_id, session_id). |

Returns: `str` — Synthesis summary string.

## Function `register_node`

Register a Node subclass under ``name`` in ``NODE_REGISTRY``.

This is a decorator factory; apply it to a Node subclass:

Example::

    @register_node("my-type", config_model=MyNodeConfig)
    class MyNode(AgentNode):
        ...

`register_node(name: str, *, config_model: Optional[Type[BaseModel]] = None) -> Callable[[Type[Node]], Type[Node]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | The type key under which to register the class. Must be unique across the registry. |
| `config_model` | `Optional[Type[BaseModel]]` | `None` | Optional Pydantic model describing this type's ``NodeDefinition.config`` block. When supplied, the model's validated fields are expanded into the node constructor by ``AgentsFlow._materialize_nodes``, so the type becomes usable from a pure ``FlowDefinition`` with no ``node_factories`` entry. Keyword-only and optional, so existing call sites are unaffected. |

Returns: `Callable[[Type[Node]], Type[Node]]` — A decorator that registers the class and returns it unchanged.

Raises:

- `ValueError` — If ``name`` is already registered.
- `TypeError` — If the decorated class is not a ``Node`` subclass, or
``config_model`` is not a ``BaseModel`` subclass.
