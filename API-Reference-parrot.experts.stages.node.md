# parrot.experts.stages.node

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/experts/stages/node.py)

``expert_stage`` AgentsFlow node (FEAT-890 M4).

One scope-grid stage runs inside an :class:`~parrot.bots.flows.flow.flow.AgentsFlow`
as an ``expert_stage`` node. ``pipeline`` is never executed here: the scope compiler
(M5) expands it into a chain of ``expert_stage`` nodes.

Design decisions (TASK-5624):

* **Dependency injection.** A node is built from its ``NodeDefinition.config``
  alone, so live collaborators cannot travel in the config. They are read from
  ``FlowContext.shared_data`` at execution time:

  - ``"expert_registry"`` (:data:`EXPERT_REGISTRY_KEY`) — the
    :class:`~parrot.experts.registry.ExpertRegistry` (required);
  - ``"gate_host"`` (:data:`GATE_HOST_KEY`) — a
    :class:`~parrot.bots.flows.core.gates.GateHost` (required only when the stage
    declares a gate);
  - ``"run_id"`` / ``"tenant"`` — optional run identifier (usage attribution,
    episodes, gate owner) and tenant forwarded to ``ExpertRegistry.get``.

  The inline conductor is resolved with :meth:`FlowContext.resolve_agent`.
* **Mob synthesis.** Experts run concurrently; each answer is attributed to its
  expert inside an ``<expert-answer>`` block whose payload is escaped, so one
  expert's output can never close its block and impersonate another expert.
  When ``ctx.synthesis_client`` is bound, one lightweight ``ask`` over those
  blocks (plus ``config.synthesis`` as the instruction) produces the merged
  answer; otherwise the attributed blocks themselves are the stage output. The
  stock ``synthesize_results`` prompt is not reused because it asks for widgets
  and charts and cannot carry the stage's synthesis instruction.
* **Gate semantics.** ``AgentsFlow`` has no native suspend-on-result:
  ``InteractiveDecisionNode`` blocks inside ``execute`` and returns a
  ``NodeResult``. A stage gate must be durable, so this node opens the gate
  through ``GateHost.open`` (persisted, non-blocking) and returns a
  ``NodeResult`` whose ``metadata["status"]`` is :data:`STATUS_AWAITING_GATE`
  and ``metadata["gate"]`` carries the record. The gate id is also published in
  ``ctx.shared_data["pending_gates"][node_id]``. Downstream stages are held by
  the compiler's gate edges (M5), and the runner resumes the run once the gate
  is resolved.

## Attribute `ANSWER_TAG`

## Alias `AgentTaskMachine`

Re-exported from [`parrot.bots.flows.core.fsm.AgentTaskMachine`](API-Reference-parrot.bots.flows.core.fsm).

## Attribute `EXPERT_REGISTRY_KEY`

## Alias `Episode`

Re-exported from [`parrot.experts.knowledge.sources.episodes.Episode`](API-Reference-parrot.experts.knowledge.sources.episodes).

## Alias `ExpertStageConfig`

Re-exported from [`parrot.experts.grid.models.ExpertStageConfig`](API-Reference-parrot.experts.grid.models).

## Class `ExpertStageError`

An expert stage could not produce an answer.

## Class `ExpertStageNode`

Run one scope-grid stage with its experts (``subagent`` / ``mob`` / ``inline``).

The flat fields produced by ``ExpertStageConfig.model_dump()`` (what
``AgentsFlow._build_node_from_config`` expands into the constructor) are
packed back into :attr:`config`; a ready ``config=`` is accepted as well.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `config` | `ExpertStageConfig` |  |
| `dependencies` | `Set[str]` |  |
| `successors` | `Set[str]` |  |
| `fsm` | `Optional[AgentTaskMachine]` |  |
| `name` | `str` | Node name: ``expert_stage:<stage>``. |

### Method `ExpertStageNode.model_post_init`

Auto-create the FSM and initialise the node logger.

`model_post_init(__context: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `Any` |  |  |

### Method `ExpertStageNode.execute`

Dispatch on ``config.mode``, record episodes and open the gate when configured.

`execute(ctx: FlowContext, deps: Any, **kwargs: Any) -> NodeResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `FlowContext` |  | The flow execution context; collaborators come from ``ctx.shared_data``. |
| `deps` | `Any` |  | Results of completed upstream nodes (node id -> result). |
| `**kwargs` | `Any` | `{}` | Forwarded to pre/post actions. |

Returns: `NodeResult` — A NodeResult with the stage answer; ``metadata["status"]`` is data:`STATUS_AWAITING_GATE` when a gate was opened.

Raises:

- `ValueError` — For ``pipeline`` mode (expanded by the scope compiler).
- `ExpertStageError` — When no expert answered, or one failed in strict mode.
- `RuntimeError` — When a required collaborator is missing from ``ctx.shared_data``.

## Alias `FlowContext`

Re-exported from [`parrot.bots.flows.core.context.FlowContext`](API-Reference-parrot.bots.flows.core.context).

## Attribute `GATE_HOST_KEY`

## Alias `Node`

Re-exported from [`parrot.bots.flows.core.node.Node`](API-Reference-parrot.bots.flows.core.node).

## Alias `NodeResult`

Re-exported from [`parrot.bots.flows.core.result.NodeResult`](API-Reference-parrot.bots.flows.core.result).

## Attribute `PENDING_GATES_KEY`

## Attribute `RUN_ID_KEY`

## Attribute `STATUS_AWAITING_GATE`

## Attribute `STATUS_COMPLETED`

## Attribute `TENANT_KEY`

## Alias `activate_expert`

Re-exported from [`parrot.experts.activation.activate_expert`](API-Reference-parrot.experts.activation).

## Alias `build_inline_conductor`

Re-exported from [`parrot.experts.stages.inline.build_inline_conductor`](API-Reference-parrot.experts.stages.inline).

## Attribute `logger`

## Alias `record_episode`

Re-exported from [`parrot.experts.knowledge.sources.episodes.record_episode`](API-Reference-parrot.experts.knowledge.sources.episodes).

## Alias `register_node`

Re-exported from [`parrot.bots.flows.flow.flow.register_node`](API-Reference-parrot.bots.flows.flow.flow).
