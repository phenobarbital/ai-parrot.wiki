# parrot.core.events.lifecycle.events.flow

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/core/events/lifecycle/events/flow.py)

Flow / node orchestration lifecycle events.

FEAT-176 Phase 1.5 — flow-layer events deferred by the Phase 1 spec
("Crew / multi-agent events").

Covers the ``AgentsFlow`` scheduler lifecycle: a run-level bracket
(``FlowStartedEvent`` / ``FlowCompletedEvent``) plus one event per node
dispatch outcome (started / completed / failed / skipped — the skipped
outcome exists only in the explicit-edge OR-join mode).

Emission site: :class:`parrot.bots.flows.flow.telemetry.FlowLifecycleAdapter`
attached to ``AgentsFlow``'s node-event listener channel. Events carry the
run's :class:`TraceContext` (root span for flow events, one child span per
node) so flow spans stitch with the client/tool spans emitted inside nodes.

## Class `FlowCompletedEvent`

Emitted after the scheduler loop ends and the result is aggregated.

Emitted for every terminal status (``completed`` / ``partial`` /
``failed``) — inspect :attr:`status` to discriminate.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_name` | `str` | `''` |  |
| `run_id` | `str` | `''` |  |
| `status` | `str` | `''` |  |
| `duration_ms` | `float` | `0.0` |  |
| `completed_count` | `int` | `0` |  |
| `failed_count` | `int` | `0` |  |
| `skipped_count` | `int` | `0` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_name` | `str` | `''` | Name of the ``AgentsFlow`` instance. |
| `run_id` | `str` | `''` | Caller-supplied run identifier. |
| `status` | `str` | `''` | Aggregated run status (``FlowStatus`` value). |
| `duration_ms` | `float` | `0.0` | Wall-clock time of the whole run in milliseconds. |
| `completed_count` | `int` | `0` | Nodes that finished successfully. |
| `failed_count` | `int` | `0` | Nodes that raised (after exhausting retries). |
| `skipped_count` | `int` | `0` | Nodes skipped by OR-join skip-propagation. |

## Class `FlowStartedEvent`

Emitted when ``AgentsFlow.run_flow()`` begins dispatching.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_name` | `str` | `''` |  |
| `run_id` | `str` | `''` |  |
| `node_count` | `int` | `0` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_name` | `str` | `''` | Name of the ``AgentsFlow`` instance. |
| `run_id` | `str` | `''` | Caller-supplied run identifier (empty when the flow is run outside a runner that mints one). |
| `node_count` | `int` | `0` | Number of nodes materialized for this run. |

## Class `NodeCompletedEvent`

Emitted when a node's ``execute()`` returns successfully.

NOT emitted when the node raises (``NodeFailedEvent`` is used instead).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_name` | `str` | `''` |  |
| `node_id` | `str` | `''` |  |
| `run_id` | `str` | `''` |  |
| `duration_ms` | `float` | `0.0` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_name` | `str` | `''` | Name of the owning ``AgentsFlow``. |
| `node_id` | `str` | `''` | Graph-unique node identifier. |
| `run_id` | `str` | `''` | Caller-supplied run identifier. |
| `duration_ms` | `float` | `0.0` | Wall-clock time of the (last) execution attempt in milliseconds. |

## Class `NodeFailedEvent`

Emitted when a node fails after exhausting its retry budget.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_name` | `str` | `''` |  |
| `node_id` | `str` | `''` |  |
| `run_id` | `str` | `''` |  |
| `duration_ms` | `float` | `0.0` |  |
| `error_type` | `str` | `''` |  |
| `error_message` | `str` | `''` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_name` | `str` | `''` | Name of the owning ``AgentsFlow``. |
| `node_id` | `str` | `''` | Graph-unique node identifier. |
| `run_id` | `str` | `''` | Caller-supplied run identifier. |
| `duration_ms` | `float` | `0.0` | Wall-clock time of the failing attempt in milliseconds. |
| `error_type` | `str` | `''` | ``type(exc).__name__`` of the exception. |
| `error_message` | `str` | `''` | String representation of the exception. |

## Class `NodeSkippedEvent`

Emitted when OR-join skip-propagation marks a node as never-run.

Only produced by the explicit-edge scheduler mode: the node's incoming
edges all resolved but none fired (untaken branch, or upstream failure
routed elsewhere).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_name` | `str` | `''` |  |
| `node_id` | `str` | `''` |  |
| `run_id` | `str` | `''` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_name` | `str` | `''` | Name of the owning ``AgentsFlow``. |
| `node_id` | `str` | `''` | Graph-unique node identifier. |
| `run_id` | `str` | `''` | Caller-supplied run identifier. |

## Class `NodeStartedEvent`

Emitted when the scheduler dispatches a node.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_name` | `str` | `''` |  |
| `node_id` | `str` | `''` |  |
| `run_id` | `str` | `''` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `flow_name` | `str` | `''` | Name of the owning ``AgentsFlow``. |
| `node_id` | `str` | `''` | Graph-unique node identifier. |
| `run_id` | `str` | `''` | Caller-supplied run identifier. |
