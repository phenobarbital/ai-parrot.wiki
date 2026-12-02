# parrot.bots.flows.core.node

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/bots/flows/core/node.py)

Flow Primitives — Node Hierarchy.

Provides the shared Node ABC and concrete node types used by both
``AgentCrew`` and ``AgentsFlow`` orchestration engines.

**Architecture (FEAT-163 / B-lite shape):**

Nodes are frozen Pydantic ``BaseModel`` subclasses
(``model_config = ConfigDict(frozen=True, arbitrary_types_allowed=True)``).
This means:

- Field reassignment (``node.node_id = x``) raises ``ValidationError``.
- *Nested* object mutation is allowed: ``node.fsm.start()`` works because
  it mutates the FSM's internal state without reassigning the ``fsm`` field.
- ``_pre_actions`` / ``_post_actions`` are ``PrivateAttr`` lists, also
  mutable (appending does not reassign the field — frozen-safe).

**Concurrent-run safety:**

The scheduler (``AgentsFlow.run_flow``) materializes a *fresh* set of Node
instances per invocation via ``_materialize_nodes()``.  Each concurrent
``run_flow()`` call gets its own independent FSM state.

**Execute signature (changed in FEAT-163):**

``AgentNode.execute(ctx, deps, **kwargs) -> Any``

The old signature ``(prompt, *, timeout, **ctx)`` is gone.  Prompt
derivation now lives in the overridable ``_build_prompt(ctx, deps)`` helper.

Key difference from ``parrot.bots.flow.node``:
  ``Node`` carries a ``node_id`` field (unique per graph instance)
  separate from the ``name`` property (agent identity).

## Alias `ActionCallback`

Re-exported from [`parrot.bots.flows.core.types.ActionCallback`](API-Reference-parrot.bots.flows.core.types).

## Alias `AgentLike`

Re-exported from [`parrot.bots.flows.core.types.AgentLike`](API-Reference-parrot.bots.flows.core.types).

## Class `AgentNode`

A graph node that wraps an ``AgentLike`` agent and an FSM.

``node_id`` is unique per graph instance (e.g., ``"researcher-1"``).
``name`` delegates to the wrapped agent (e.g., ``"researcher"``).

The embedded ``AgentTaskMachine`` tracks this node's execution
lifecycle (idle -> ready -> running -> completed/failed).

**FEAT-163 execute signature change:**

The old signature ``execute(prompt, *, timeout, **ctx)`` has been
replaced with ``execute(ctx, deps, **kwargs)`` where:

- ``ctx``: ``FlowContext`` -- the running flow's execution state.
- ``deps``: ``DependencyResults`` -- mapping of dep node_id -> result.
- ``**kwargs``: forwarded to ``agent.ask()``.

Prompt derivation now lives in the overridable ``_build_prompt(ctx, deps)``
method.  The default reads ``ctx.get_input_for_agent(self.agent.name,
self.dependencies)`` and returns it as a string.

**FSM lifecycle is managed by the scheduler (AgentsFlow.run_flow), NOT
inside execute().**  Do not call ``self.fsm.start()`` / ``.succeed()`` /
``.fail()`` here.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `agent` | `AgentLike` |  |
| `node_id` | `str` |  |
| `dependencies` | `Set[str]` |  |
| `successors` | `Set[str]` |  |
| `fsm` | `Optional[AgentTaskMachine]` |  |
| `name` | `str` | Agent identity (delegates to ``agent.name``). |

### Method `AgentNode.model_post_init`

Auto-create the FSM if not provided; initialise logger.

`model_post_init(__context: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `Any` |  |  |

### Method `AgentNode.execute`

Execute the agent with pre/post hooks.

Derives the prompt via ``_build_prompt(ctx, deps)``, calls
``run_pre_actions``, invokes the underlying agent via
``agent.ask(question=prompt, _trusted_source=True, **kwargs)``,
calls ``run_post_actions``, and returns a result dict.

**The FSM lifecycle (start/succeed/fail) is managed externally
by the scheduler -- do NOT call it here.**

`execute(ctx: 'FlowContext', deps: DependencyResults, **kwargs: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `'FlowContext'` |  | The current flow execution context. |
| `deps` | `DependencyResults` |  | Mapping of completed dependency node_id -> result string. |
| `**kwargs` | `Any` | `{}` | Additional keyword arguments forwarded to the agent. |

Returns: `Any` — Dict with keys ``'response'``, ``'output'``, ``'execution_time'``, and ``'prompt'``.

## Alias `AgentTaskMachine`

Re-exported from [`parrot.bots.flows.core.fsm.AgentTaskMachine`](API-Reference-parrot.bots.flows.core.fsm).

## Alias `DependencyResults`

Re-exported from [`parrot.bots.flows.core.types.DependencyResults`](API-Reference-parrot.bots.flows.core.types).

## Class `EndNode`

Virtual exit-point node for flow/crew DAGs.

Marks the successful completion of a DAG flow.  Completes instantly,
returning whatever result is passed to it.

The ``node_id`` doubles as the node's display name (accessed via the
abstract ``name`` property).  Constructors that accept a positional
``name`` string set ``node_id`` to that value.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**data` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `node_id` | `str` |  |
| `is_configured` | `bool` |  |
| `metadata` | `Dict[str, Any]` |  |
| `dependencies` | `Set[str]` | Node IDs that must complete before this node can run. |
| `successors` | `Set[str]` | Node IDs to dispatch after this node completes (typically empty). |
| `name` | `str` | Node identifier (same as ``node_id`` for start/end nodes). |

### Method `EndNode.ask`

No-op execution -- passes the prompt through unchanged.

`ask(question: str = '', **ctx: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` | `''` | The prompt/question to forward. |
| `**ctx` | `Any` | `{}` | Additional context. |

Returns: `str` — The unmodified ``question`` string.

### Method `EndNode.execute`

Execute end node -- collects final output from dependencies.

`execute(ctx: Any, deps: Any, **kwargs: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  | FlowContext or any context object. |
| `deps` | `Any` |  | Dependency results from upstream nodes. |
| `**kwargs` | `Any` | `{}` | Additional keyword arguments. |

Returns: `Any` — The last dependency result or empty string.

### Method `EndNode.configure`

No-op -- nothing to configure.

`configure() -> None`

## Alias `FlowContext`

Re-exported from [`parrot.bots.flows.core.context.FlowContext`](API-Reference-parrot.bots.flows.core.context).

## Class `Node`

Abstract base for all flow/crew nodes (frozen Pydantic).

Extends the pattern in ``parrot.bots.flow.node.Node`` by adding a
``node_id`` field so each graph instance can be uniquely addressed
independently from the underlying agent's name.

Frozen-model contract:
- ``node.field = value`` raises ``ValidationError`` (Pydantic v2 frozen).
- ``node._pre_actions.append(cb)`` is allowed (mutating list, not
  reassigning the private attr).
- Nested object mutation (e.g., ``node.fsm.start()``) is allowed because
  the ``fsm`` field itself is not being reassigned.

Subclasses must implement the abstract ``name`` property.

Pre-actions receive ``(node_name, prompt, **ctx)`` and run before the
node executes.  Post-actions receive ``(node_name, result, **ctx)`` and
run after execution.

Example::

    class MyNode(Node):
        my_field: str

        @property
        def name(self) -> str:
            return self.my_field

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  |  |
| `max_retries` | `int` | `0` | Retry budget for this node. ``AgentsFlow`` reads it off the node instance; ``_materialize_nodes`` mirrors ``NodeDefinition.max_retries`` onto it. Defaults to 0 so programmatically built graphs keep their previous no-retry behaviour. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` | Human-readable agent/node name. |
| `logger` | `logging.Logger` | Per-node logger (lazy-initialised in model_post_init). |

### Method `Node.model_post_init`

Initialise private attrs that require post-construction logic.

`model_post_init(__context: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `Any` |  |  |

### Method `Node.add_pre_action`

Register a callback to run before node execution.

`add_pre_action(action: ActionCallback) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `action` | `ActionCallback` |  | Callable that accepts ``(node_name, prompt, **ctx)``. |

### Method `Node.add_post_action`

Register a callback to run after node execution.

`add_post_action(action: ActionCallback) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `action` | `ActionCallback` |  | Callable that accepts ``(node_name, result, **ctx)``. |

### Method `Node.run_pre_actions`

Execute all registered pre-actions in order.

`run_pre_actions(prompt: str = '', **ctx: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` | `''` | Input prompt about to be processed. |
| `**ctx` | `Any` | `{}` | Additional context forwarded to each callback. |

### Method `Node.run_post_actions`

Execute all registered post-actions in order.

`run_post_actions(result: Any = None, **ctx: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `Any` | `None` | Output produced by the node. |
| `**ctx` | `Any` | `{}` | Additional context forwarded to each callback. |

## Class `StartNode`

Virtual entry-point node for flow/crew DAGs.

Carries no agent -- completes instantly and forwards the initial
prompt to all downstream successors.

Duck-typing attributes (``is_configured``, ``configure``, ``ask``)
let engine code treat it uniformly with agent nodes.

The ``node_id`` doubles as the node's display name (accessed via the
abstract ``name`` property).  Constructors that accept a positional
``name`` string set ``node_id`` to that value.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**data` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `node_id` | `str` |  |
| `is_configured` | `bool` |  |
| `metadata` | `Dict[str, Any]` |  |
| `dependencies` | `Set[str]` | Node IDs that must complete before this node can run. |
| `successors` | `Set[str]` | Node IDs to dispatch after this node completes. |
| `name` | `str` | Node identifier (same as ``node_id`` for start/end nodes). |

### Method `StartNode.ask`

No-op execution -- passes the prompt through unchanged.

`ask(question: str = '', **ctx: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` | `''` | The prompt/question to forward. |
| `**ctx` | `Any` | `{}` | Additional context. |

Returns: `str` — The unmodified ``question`` string.

### Method `StartNode.execute`

Execute start node -- forwards initial task from context.

Returns the initial task as a plain string so CEL predicates on
outgoing edges can compare ``result == "..."`` directly.

`execute(ctx: Any, deps: Any, **kwargs: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  | FlowContext or any context object. |
| `deps` | `Any` |  | Dependency results (empty for start nodes). |
| `**kwargs` | `Any` | `{}` | Additional keyword arguments. |

Returns: `Any` — The initial task string from ctx, or empty string.

### Method `StartNode.configure`

No-op -- nothing to configure.

`configure() -> None`
