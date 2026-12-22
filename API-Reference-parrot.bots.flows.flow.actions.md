# parrot.bots.flows.flow.actions

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/flows/flow/actions.py)

Action Registry — Lifecycle hooks for AgentsFlow nodes.

This module defines the ACTION_REGISTRY and all built-in action implementations.
Actions are executed as pre/post hooks on flow nodes and can:
- Log messages with template variables
- Send notifications to external channels
- Make HTTP webhook calls
- Emit metrics
- Extract and set context values
- Validate results against JSON schemas
- Transform results

## Attribute `ACTION_REGISTRY`

Type: `Dict[str, Type['BaseAction']]`

## Class `BaseAction`

Abstract base class for all flow lifecycle actions.

Actions are executed as pre/post hooks on flow nodes. They receive:
- node_name: The name of the node triggering the action
- payload: For pre-actions this is the prompt, for post-actions the result
- **ctx: Additional context (session_id, user_id, shared_context, etc.)

Subclasses must implement `async def __call__`.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `ActionDefinition` |  | Pydantic model with action-specific configuration |

## Class `LogAction`

Log a message with template variables.

Template variables:
- {node_name}: Name of the node
- {result}: The payload (result or prompt)
- {prompt}: Alias for payload (for pre-actions)
- Any key from ctx

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `config` | `LogActionDef` |  |

## Class `MetricAction`

Emit a metric.

This is an interface for metrics emission. The actual metric backend
(Prometheus, StatsD, etc.) is out of scope - this logs the metric.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `config` | `MetricActionDef` |  |

## Class `NotifyAction`

Send a notification to a channel.

Supported channels:
- log: Just logs the notification
- slack: Logs (actual integration out of scope)
- teams: Logs (actual integration out of scope)
- email: Logs (actual integration out of scope)

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `config` | `NotifyActionDef` |  |

## Class `SetContextAction`

Extract a value from the result and set it in the shared context.

Uses dot-notation to navigate nested structures (e.g., "result.decision.value").

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `config` | `SetContextActionDef` |  |

## Class `TransformAction`

Transform the result using a safe expression.

Supports simple transformations like:
- "result.lower()" - call method on result
- "result.strip()" - call method
- "result.upper()" - call method

NOTE: This uses safe attribute access only, NOT eval().
Complex transformations should use a proper expression language (CEL).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `config` | `TransformActionDef` |  |

## Class `ValidateAction`

Validate the result against a JSON schema.

Behavior on validation failure depends on `on_failure`:
- "raise": Raise ValueError
- "skip": Log warning and continue
- "fallback": Replace result with fallback_value (not implemented here)

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `config` | `ValidateActionDef` |  |

## Class `WebhookAction`

Make an HTTP webhook call.

Supports POST and PUT methods with optional headers and body template.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `config` | `WebhookActionDef` |  |

## Function `create_action`

Create an action instance from a configuration.

`create_action(config: ActionDefinition) -> BaseAction`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `ActionDefinition` |  | Action definition (Pydantic model) |

Returns: `BaseAction` — Instantiated action ready to execute

Raises:

- `ValueError` — If action type is not registered

## Function `register_action`

Decorator to register an action class in the ACTION_REGISTRY.

`register_action(action_type: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `action_type` | `str` |  | The string identifier for this action (e.g., "log", "webhook") |
