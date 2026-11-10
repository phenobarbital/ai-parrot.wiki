# parrot.bots.flows.flow.node_configs

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/bots/flows/flow/node_configs.py)

JSON-safe ``NodeDefinition.config`` models for the built-in node types.

``NodeDefinition.config`` is a bare ``Dict[str, Any]``, which is why
``AgentsFlow._materialize_nodes`` historically could not build a
``"decision"`` or ``"interactive_decision"`` node from a definition alone —
their constructors require ``decision_config`` / ``question``, and nothing
read ``config`` to supply them. A ``FlowDefinition`` could therefore only
express ``start`` / ``agent`` / ``end`` unless the caller also passed a
matching ``node_factories`` entry.

The models here close that gap. Each is registered against its node type via
``register_node(..., config_model=...)`` so that:

* ``_materialize_nodes`` validates ``node_def.config`` and expands the result
  into the node constructor (the pattern already proven by
  ``parrot.bots.flows.plan.node.make_tool_node_factory``); and
* the authoring catalog can publish a real JSON Schema per node type instead
  of an opaque ``object``.

Why these are separate models rather than the runtime configs themselves:
``DecisionNodeConfig`` carries ``decision_schema: Optional[type]`` and
``EscalationPolicy`` carries ``hitl_manager: Any`` — live Python objects that
have no JSON representation and are excluded from serialization. A definition
loaded from JSON can never supply them, so the declarative surface omits them
entirely rather than advertising fields that cannot be set.

## Class `DecisionConfigDef`

Declarative ``config`` block for ``type: "decision"``.

Maps onto the ``decision_config`` constructor argument of
``parrot.bots.flows.flow.flow.DecisionNode``. Omits
``DecisionNodeConfig.decision_schema`` (a Python type).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | `DecisionMode` |  | Operating mode: cio, ballot or consensus |
| `decision_type` | `DecisionType` |  | binary, approval, multi_choice or custom |
| `vote_weight_strategy` | `VoteWeight` | `VoteWeight.EQUAL` | How votes are weighted |
| `custom_weights` | `Optional[Dict[str, float]]` | `None` | Per-agent weight overrides |
| `minimum_votes` | `Optional[int]` | `None` | Quorum: minimum number of votes required |
| `coordinator_agent_name` | `Optional[str]` | `None` | Coordinator agent name (consensus mode) |
| `cross_pollination_rounds` | `int` | `1` | Revision rounds (consensus mode) |
| `escalation_policy` | `Optional[EscalationPolicyDef]` | `None` |  |
| `options` | `Optional[List[Dict[str, Any]]]` | `None` | Available options (multi_choice) |
| `agent_refs` | `List[str]` |  | Names of registered agents that vote in this decision. This is the declarative half of 'agents': a JSON document names them, and AgentsFlow.from_definition resolves each one through the AgentRegistry before the node is built. |
| `agents` | `Dict[str, Any]` |  | Participating agents as live instances. Not expressible in JSON — a definition names them in 'agent_refs' instead, and the executor injects the resolved instances here. |

### Method `DecisionConfigDef.to_node_kwargs`

Expand into ``DecisionNode`` constructor keyword arguments.

``agent_refs`` is a resolution instruction, not a
``DecisionNodeConfig`` field, so it is excluded from the runtime
config; ``AgentsFlow._build_node_from_config`` merges the agents it
resolved from those refs into the ``agents`` mapping returned here.

`to_node_kwargs() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

## Class `EscalationPolicyDef`

Declarative subset of :class:`EscalationPolicy`.

Omits ``hitl_manager`` (a live ``HumanInteractionManager``): the host
application wires that at runtime, and no JSON document can express it.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` | `True` |  |
| `on_low_confidence` | `Optional[float]` | `None` | Escalate when confidence is below this value |
| `on_split_vote` | `bool` | `True` | Escalate on an evenly split vote |
| `on_explicit_keyword` | `bool` | `True` | Escalate when the decision is ESCALATE |
| `target_humans` | `List[str]` |  | Human identifiers to escalate to |
| `timeout_seconds` | `float` | `7200.0` | HITL response timeout in seconds |
| `fallback_decision` | `Optional[Any]` | `None` | Decision used if HITL is unavailable or times out |

### Method `EscalationPolicyDef.to_runtime`

Build the runtime :class:`EscalationPolicy`.

`to_runtime() -> EscalationPolicy`

Returns: `EscalationPolicy`

## Class `InteractiveDecisionConfigDef`

Declarative ``config`` block for ``type: "interactive_decision"``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  | Prompt shown to the user |
| `options` | `List[str]` |  | Choices offered to the user |

### Method `InteractiveDecisionConfigDef.to_node_kwargs`

Expand into ``InteractiveDecisionFlowNode`` constructor kwargs.

`to_node_kwargs() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

## Class `SynthesisConfigDef`

Declarative ``config`` block for ``type: "synthesis"``.

``SynthesisNode`` takes no extra constructor arguments today; the model
exists so the node type still publishes an explicit (empty, closed)
schema rather than an untyped ``object``.

### Method `SynthesisConfigDef.to_node_kwargs`

No extra constructor arguments.

`to_node_kwargs() -> Dict[str, Any]`

Returns: `Dict[str, Any]`
