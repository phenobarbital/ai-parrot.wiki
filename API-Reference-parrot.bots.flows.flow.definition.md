# parrot.bots.flows.flow.definition

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/bots/flows/flow/definition.py)

FlowDefinition — Pydantic models for AgentsFlow JSON serialization.

This module defines the complete schema for persisting and loading AgentsFlow
workflows as JSON. The schema supports:
- Node definitions, typed by any key registered in ``NODE_REGISTRY``
- Edge definitions with conditional transitions
- Pre/post lifecycle actions
- SvelteFlow-compatible position data

Every model here is closed (``extra="forbid"``). A definition is frequently
machine-generated, and a silently-ignored unknown key is the difference
between "this flow does what it says" and "this flow quietly dropped a step".

## Attribute `ActionDefinition`

## Class `EdgeDefinition`

Definition of an edge (transition) between nodes.

Conditions:
- always: Unconditional transition
- on_success: Only if source completed successfully
- on_error: Only if source failed
- on_timeout: Only if source timed out
- on_condition: Custom CEL predicate

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `Optional[str]` | `None` | Optional unique edge ID (for UI) |
| `from_` | `str` |  | Source node ID |
| `to` | `Union[str, List[str]]` |  | Target node ID(s) - single string or array for fan-out |
| `condition` | `Literal['always', 'on_success', 'on_error', 'on_timeout', 'on_condition']` | `'on_success'` |  |
| `predicate` | `Optional[str]` | `None` | CEL expression string (required when condition='on_condition') |
| `instruction` | `Optional[str]` | `None` | Optional prompt override for target node(s) |
| `priority` | `int` | `0` | Higher priority transitions evaluated first |
| `label` | `Optional[str]` | `None` | Optional UI label |

### Method `EdgeDefinition.validate_predicate`

on_condition edges require predicate.

`validate_predicate() -> 'EdgeDefinition'`

Returns: `'EdgeDefinition'`

## Class `FlowDefinition`

Complete definition of an AgentsFlow workflow.

This is the root model for JSON serialization. It can be:
- Loaded from file or Redis
- Saved to file or Redis
- Materialized into a runnable AgentsFlow instance

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `flow` | `str` |  | Flow name (unique identifier) |
| `version` | `str` | `'1.0'` | Schema version |
| `description` | `str` | `''` | Human-readable description |
| `created_at` | `Optional[datetime]` | `None` | Creation timestamp |
| `updated_at` | `Optional[datetime]` | `None` | Last update timestamp |
| `metadata` | `FlowMetadata` |  | Flow-level configuration |
| `nodes` | `List[NodeDefinition]` |  | Node definitions |
| `edges` | `List[EdgeDefinition]` |  | Edge definitions |

### Method `FlowDefinition.validate_node_ids`

Validate all edge references point to existing node IDs.

`validate_node_ids() -> 'FlowDefinition'`

Returns: `'FlowDefinition'`

## Class `FlowMetadata`

Flow-level configuration and defaults.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `max_parallel_tasks` | `int` | `10` | Maximum concurrent agent executions |
| `default_max_retries` | `int` | `3` | Default retry count for failed agents |
| `execution_timeout` | `Optional[float]` | `None` | Maximum workflow execution time in seconds |
| `truncation_length` | `Optional[int]` | `None` | Maximum length for truncated output |
| `enable_execution_memory` | `bool` | `True` | Enable ExecutionMemory for result storage |
| `embedding_model` | `Optional[str]` | `None` | Optional embedding model for semantic search |
| `vector_dimension` | `int` | `384` | Dimension of embedding vectors |
| `vector_index_type` | `str` | `'Flat'` | FAISS index type: 'Flat', 'FlatIP', or 'HNSW' |
| `checkpoint` | `bool` | `False` | Enable AgentsFlow state checkpointing for this flow |
| `checkpoint_retention` | `Optional[int]` | `None` | Ephemeral (Redis) checkpoint TTL in seconds; defaults to FLOW_CHECKPOINT_REDIS_TTL when unset |
| `checkpoint_history` | `Optional[int]` | `None` | Max retained checkpoints per flow; defaults to FLOW_CHECKPOINT_HISTORY when unset |
| `checkpoint_include_responses` | `bool` | `False` | Include raw per-node responses in checkpoints (heavy; results-only by default) |
| `durable` | `bool` | `False` | Write-through every checkpoint to the durable store in addition to the ephemeral one |

## Class `LogActionDef`

Log a message with template variables.

Template variables: {node_name}, {result}, {prompt}

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['log']` | `'log'` |  |
| `level` | `Literal['debug', 'info', 'warning', 'error']` | `'info'` |  |
| `message` | `str` |  | Message template with {node_name}, {result}, {prompt} |

## Class `MetricActionDef`

Emit a metric.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['metric']` | `'metric'` |  |
| `name` | `str` |  | Metric name (e.g., 'flow.node.completed') |
| `tags` | `Dict[str, str]` |  |  |
| `value` | `float` | `1.0` |  |

## Class `NodeDefinition`

Definition of a node in the flow.

The set of valid ``type`` values is exactly the ``NODE_REGISTRY`` keys —
see :func:`parrot.bots.flows.flow.flow.register_node`. Do not maintain a
second list here: the registry is populated by import side effects
(``dev_loop.*``, ``"tool"``), so any hand-written enumeration drifts.

Membership is deliberately *not* checked at parse time. Because
registration is an import side effect, a definition is routinely loaded
(from disk, Redis or an API payload) before the modules that register its
types have been imported, and rejecting it then would be wrong. The check
belongs where the types must actually exist: ``AgentsFlow.from_definition``
at build time, and — for machine-generated documents — the authoring
validator, which builds its type enum from the live registry.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  | Unique node identifier |
| `type` | `str` |  | Node type. Must be a key registered in ``NODE_REGISTRY`` via ``@register_node`` — core types are 'start', 'end', 'agent', 'decision', 'interactive_decision' and 'synthesis'; packages register more (e.g. 'tool', 'dev_loop.development'). Membership is enforced by ``AgentsFlow.from_definition`` at build time. |
| `label` | `Optional[str]` | `None` | Human-readable label for UI |
| `agent_ref` | `Optional[str]` | `None` | Registered agent name (required for type='agent') |
| `instruction` | `Optional[str]` | `None` | Optional prompt override for this node |
| `max_retries` | `int` | `0` | How many times a failed node is re-executed. Defaults to 0 — no retries. The field predates the machinery that reads it: until ``Node.max_retries`` existed, nothing consumed this value and every definition-driven node ran exactly once regardless of what it said. Defaulting to 3 now that it IS read would hand three silent re-executions (extra LLM spend, repeated tool side effects) to every already-stored flow that never asked for them. Retries are opt-in: set it explicitly. |
| `config` | `Dict[str, Any]` |  | Type-specific configuration (e.g., decision mode, question/options) |
| `pre_actions` | `List[ActionDefinition]` |  | Actions to run before node execution |
| `post_actions` | `List[ActionDefinition]` |  | Actions to run after node execution |
| `metadata` | `Dict[str, Any]` |  | Arbitrary metadata forwarded to Node.metadata |
| `position` | `NodePosition` |  | UI position hint (ignored at runtime) |

### Method `NodeDefinition.validate_agent_ref`

Agent nodes require agent_ref.

`validate_agent_ref() -> 'NodeDefinition'`

Returns: `'NodeDefinition'`

## Class `NodePosition`

UI position hint for visual flow builders (SvelteFlow compatible).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `x` | `float` | `0.0` |  |
| `y` | `float` | `0.0` |  |

## Class `NotifyActionDef`

Send a notification to a channel.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['notify']` | `'notify'` |  |
| `channel` | `Literal['slack', 'teams', 'email', 'log']` | `'log'` |  |
| `message` | `str` |  | Notification message |
| `target` | `Optional[str]` | `None` | Target channel/address (optional, falls back to configured default) |

## Class `SetContextActionDef`

Extract a value from result and set in shared context.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['set_context']` | `'set_context'` |  |
| `key` | `str` |  | Context key to set |
| `value_from` | `str` |  | Dot-notation path into result (e.g., 'result.final_decision') |

## Class `TransformActionDef`

Transform result using a safe expression.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['transform']` | `'transform'` |  |
| `expression` | `str` |  | Safe expression to transform result (e.g., 'result.lower()') |

## Class `ValidateActionDef`

Validate result against a JSON schema.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['validate']` | `'validate'` |  |
| `schema_` | `Dict[str, Any]` |  | JSON Schema to validate against |
| `on_failure` | `Literal['raise', 'skip', 'fallback']` | `'raise'` |  |
| `fallback_value` | `Any` | `None` |  |

## Class `WebhookActionDef`

Make an HTTP webhook call.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['webhook']` | `'webhook'` |  |
| `url` | `str` |  | Webhook URL |
| `method` | `Literal['POST', 'PUT']` | `'POST'` |  |
| `headers` | `Dict[str, str]` |  |  |
| `body_template` | `Optional[str]` | `None` | JSON body template with {node_name}, {result} placeholders |
