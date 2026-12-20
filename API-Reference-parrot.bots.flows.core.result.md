# parrot.bots.flows.core.result

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/bots/flows/core/result.py)

Flow Primitives — Result Models.

Provides ``FlowResult`` (replacing ``CrewResult``) and ``NodeExecutionInfo``
(replacing ``AgentExecutionInfo``) as the canonical result models for both
orchestration engines.

Also provides ``NodeResult`` (replacing ``AgentResult``) as the unified
per-node execution record for ``ExecutionMemory`` and FAISS vectorization.

All backward-compatible aliases are preserved so existing code importing
``CrewResult`` / ``AgentExecutionInfo`` continues to work via re-exports
in ``parrot.models.crew`` (wired up in TASK-920).

``AgentResult`` stays in ``parrot.models.crew`` for any remaining consumers.

## Alias `AIMessage`

Re-exported from [`parrot.models.responses.AIMessage`](API-Reference-parrot.models.responses).

## Alias `AgentResponse`

Re-exported from [`parrot.models.responses.AgentResponse`](API-Reference-parrot.models.responses).

## Class `FlowResult`

Standardised result from a flow/crew execution.

Provides a consistent interface across all execution modes (sequential,
parallel, flow, FSM).

Primary field is ``nodes`` (list of ``NodeExecutionInfo``).
Backward-compatible property ``agents`` is an alias for ``nodes`` so
existing code using ``CrewResult.agents`` continues to work.

``status`` uses ``FlowStatus`` enum; its string values match the literals
previously used in ``CrewResult`` (``"completed"``, ``"partial"``,
``"failed"``).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `output` | `Any` |  |  |
| `responses` | `Dict[str, Any]` | `dict()` |  |
| `summary` | `str` | `''` |  |
| `nodes` | `List[NodeExecutionInfo]` | `list()` |  |
| `execution_log` | `List[Dict[str, Any]]` | `list()` |  |
| `total_time` | `float` | `0.0` |  |
| `status` | `FlowStatus` | `FlowStatus.COMPLETED` |  |
| `errors` | `Dict[str, str]` | `dict()` |  |
| `metadata` | `Dict[str, Any]` | `dict()` |  |
| `infographic` | `Optional['InfographicRenderResult']` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `output` | `Any` |  | Final output from the workflow.  **Shape contract (normative, FEAT-447 G4).** ``output`` is deliberately polymorphic, and its shape is decided by how many *leaf* nodes the run actually executed (see ``AgentsFlow._aggregate_result``):  * **Exactly one executed leaf** -> the leaf's own **scalar** output (the   node's answer, already unwrapped from its envelope). This is the common   case: a linear or converging graph, and every ``AgentCrew`` run. * **A fan-out (two or more executed leaves)** -> a   ``dict[node_id, Any]`` mapping each leaf's node_id to its scalar output. * **No executed leaf** (an empty graph, or every leaf failed/skipped) ->   an **empty dict** ``{}``, since that case takes the fan-out branch with   nothing to collect. Long-standing behaviour, documented here rather   than changed: normalising it to ``None`` would be a breaking change to   an existing field's contract. Check ``status`` /   ``metadata["leaves"]`` — not the truthiness of ``output`` — to tell   "produced nothing" from "produced a falsy value".  Consumers that must not branch on shape should read :attr:`node_results` instead, which is *always* a ``dict[node_id, scalar]`` for every node, not just the leaves.  This polymorphism is intentional and pinned by tests; it is not a bug to "fix", and there is no plural ``outputs`` field. |
| `responses` | `Dict[str, Any]` | `field(default_factory=dict)` | Mapping of node IDs → raw response objects. |
| `summary` | `str` | `''` | Optional LLM-synthesised summary of results. |
| `nodes` | `List[NodeExecutionInfo]` | `field(default_factory=list)` | Execution metadata for each node (primary field, was ``agents`` in CrewResult). |
| `execution_log` | `List[Dict[str, Any]]` | `field(default_factory=list)` | Detailed log of execution steps. |
| `total_time` | `float` | `0.0` | Total wall-clock time for the run (seconds). |
| `status` | `FlowStatus` | `FlowStatus.COMPLETED` | Overall execution status (uses FlowStatus enum). |
| `errors` | `Dict[str, str]` | `field(default_factory=dict)` | Mapping of node IDs → error messages. |
| `metadata` | `Dict[str, Any]` | `field(default_factory=dict)` | Additional metadata (mode, iterations, etc.). |
| `infographic` | `Optional['InfographicRenderResult']` | `None` | Multi-tab infographic artifact populated by ``AgentCrew._finalize_infographic`` when ``generate_infographic=True`` (FEAT-308). ``None`` by default and on any render/synthesis failure. Kept as the LAST field to preserve existing positional/keyword construction and ``build_*`` helpers. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `content` | `Optional[Any]` | Alias for ``output`` (OutputFormatter compatibility).  Inherits :attr:`output`'s shape contract verbatim: a **scalar** when the run had a single executed leaf, a ``dict[node_id, Any]`` on a fan-out, ``None`` when nothing produced a result. |
| `final_result` | `Optional[Any]` | Compatibility alias for previous API.  Inherits :attr:`output`'s shape contract verbatim: a **scalar** when the run had a single executed leaf, a ``dict[node_id, Any]`` on a fan-out, ``None`` when nothing produced a result. |
| `success` | `bool` | True when ``status == FlowStatus.COMPLETED``. |
| `node_results` | `Dict[str, Any]` | Map node IDs to their scalar output values.  Handles both response shapes the two executors store in ``responses``, so callers get a scalar answer either way (FEAT-447 G4):  * ``AgentCrew`` stores ``AgentResponse`` objects -> read ``.output``. * ``AgentsFlow`` stores the ``AgentNode.execute()`` envelope dict   (``{"response", "output", "execution_time", "prompt"}``) -> read   the ``"output"`` key. Before FEAT-447 these fell through to the   ``else`` branch and callers received the whole envelope.  Anything else is returned as-is, and ``None`` stays ``None``. This is a read-only projection: ``self.responses`` is never mutated. |
| `completed` | `List[str]` | Node IDs with ``status == 'completed'``. |
| `failed` | `List[str]` | Node IDs with ``status == 'failed'``. |
| `total_execution_time` | `float` | Compatibility alias for ``total_time``. |
| `agents` | `List[NodeExecutionInfo]` | Alias for ``nodes`` (backward compat with ``CrewResult.agents``). |
| `agent_results` | `Dict[str, Any]` | Alias for ``node_results`` (backward compat with ``CrewResult.agent_results``). |

### Method `FlowResult.to_dict`

Serialise to a JSON-serialisable dictionary.

`to_dict() -> Dict[str, Any]`

Returns: `Dict[str, Any]` — Dictionary containing all essential fields.

## Alias `FlowStatus`

Re-exported from [`parrot.bots.flows.core.types.FlowStatus`](API-Reference-parrot.bots.flows.core.types).

## Alias `InfographicRenderResult`

Re-exported from [`parrot.tools.infographic_toolkit.InfographicRenderResult`](API-Reference-parrot.tools.infographic_toolkit).

## Class `NodeExecutionInfo`

Execution metadata for a single node in a flow/crew run.

Primary fields use node-centric naming (``node_id``, ``node_name``).
Backward-compatible aliases (``agent_id``, ``agent_name``) are provided
as ``@property`` accessors so existing code continues to work.

Mirrors all fields of ``parrot.models.crew.AgentExecutionInfo``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  |  |
| `node_name` | `str` |  |  |
| `provider` | `Optional[str]` | `None` |  |
| `model` | `Optional[str]` | `None` |  |
| `execution_time` | `float` | `0.0` |  |
| `tool_calls` | `List[Dict[str, Any]]` | `list()` |  |
| `status` | `Literal['completed', 'failed', 'pending', 'running']` | `'pending'` |  |
| `error` | `Optional[str]` | `None` |  |
| `client` | `Optional[str]` | `None` |  |
| `usage` | `Optional[Dict[str, Any]]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  | Unique identifier for this node instance in the graph. |
| `node_name` | `str` |  | Human-readable name (usually the agent's name). |
| `provider` | `Optional[str]` | `None` | LLM provider (e.g., ``'openai'``, ``'anthropic'``). |
| `model` | `Optional[str]` | `None` | Model name (e.g., ``'gpt-4'``, ``'claude-3-opus'``). |
| `execution_time` | `float` | `0.0` | Wall-clock time for this node's execution (seconds). |
| `tool_calls` | `List[Dict[str, Any]]` | `field(default_factory=list)` | List of tool-call records made during execution. |
| `status` | `Literal['completed', 'failed', 'pending', 'running']` | `'pending'` | Execution status. |
| `error` | `Optional[str]` | `None` | Error message if the node failed. |
| `client` | `Optional[str]` | `None` | Concrete client class name backing the node's agent. |
| `usage` | `Optional[Dict[str, Any]]` | `None` | Token usage and timing information from the LLM. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `agent_id` | `str` | Alias for ``node_id`` (backward compatibility with AgentExecutionInfo). |
| `agent_name` | `str` | Alias for ``node_name`` (backward compatibility with AgentExecutionInfo). |

### Method `NodeExecutionInfo.to_dict`

Serialise to a plain JSON-serialisable dictionary.

`to_dict() -> Dict[str, Any]`

Returns: `Dict[str, Any]` — Dictionary with all fields including backward-compat aliases.

## Class `NodeResult`

Per-node execution record for storage and vectorization.

Replaces ``AgentResult`` (``parrot.models.crew``) for all flow-internal
usage. Uses node-centric naming (``node_id``/``node_name``) while
providing backward-compat ``agent_id``/``agent_name`` property aliases.

The ``to_text()`` method produces rich text suitable for FAISS
vectorization, handling ``DataFrame``, ``dict``, ``list``, and plain
string results.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  | Unique identifier for this node's execution. |
| `node_name` | `str` |  | Human-readable name of the node/agent. |
| `task` | `str` |  | The task/prompt string given to the node. |
| `result` | `Any` |  | The result value produced by the node. |
| `ai_message` | `Optional[Any]` | `None` | Optional raw AI message from the LLM. |
| `metadata` | `Dict[str, Any]` | `dict()` | Arbitrary additional metadata dict. |
| `execution_time` | `float` | `0.0` | Wall-clock time for this execution (seconds). |
| `timestamp` | `datetime` | `(lambda: datetime.now(tz=timezone.utc))()` | UTC timestamp of this execution record. |
| `parent_execution_id` | `Optional[str]` | `None` | If this is a re-execution, the parent's ID. |
| `execution_id` | `str` | `(lambda: str(uuid.uuid4()))()` | Unique ID for this execution record (auto-generated). |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  |  |
| `node_name` | `str` |  |  |
| `task` | `str` |  |  |
| `result` | `Any` |  |  |
| `ai_message` | `Optional[Any]` | `None` |  |
| `metadata` | `Dict[str, Any]` | `field(default_factory=dict)` |  |
| `execution_time` | `float` | `0.0` |  |
| `timestamp` | `datetime` | `field(default_factory=lambda: datetime.now(tz=timezone.utc))` |  |
| `parent_execution_id` | `Optional[str]` | `None` |  |
| `execution_id` | `str` | `field(default_factory=lambda: str(uuid.uuid4()))` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `agent_id` | `str` | Alias for ``node_id`` (backward compat with ``AgentResult.agent_id``). |
| `agent_name` | `str` | Alias for ``node_name`` (backward compat with ``AgentResult.agent_name``). |

### Method `NodeResult.to_dict`

Serialise to a plain, JSON-safe dictionary.

Never raises, regardless of what ``result`` holds (``DataFrame``,
arbitrary object, dict, list, etc.). ``ai_message`` is deliberately
excluded — it is a raw LLM object and not JSON-safe.

`to_dict() -> Dict[str, Any]`

Returns: `Dict[str, Any]` — Dictionary with node identity, task, safely-serialised result, metadata, timing, and correlation ids.

### Method `NodeResult.to_text`

Convert execution result to rich text for FAISS vectorization.

Handles ``pandas.DataFrame``, ``dict``, ``list``, and plain string
results.  ``DataFrame`` is imported lazily to avoid a hard dependency.

`to_text() -> str`

Returns: `str` — Formatted string describing the node's execution.

## Attribute `ResponseType`

## Function `build_node_metadata`

Create execution metadata for a node run.

Mirrors ``build_agent_metadata()`` from ``parrot.models.crew`` but
returns a ``NodeExecutionInfo`` instead of ``AgentExecutionInfo``.

``response`` is first normalised through :func:`_unwrap_response`, so both
the bare ``AgentResponse`` an ``AgentCrew`` passes and the envelope dict an
``AgentNode`` returns yield the same metadata (FEAT-447 G1/G5).

`build_node_metadata(node_id: str, agent: Optional[Any], response: Optional[Any], output: Optional[Any], execution_time: float, status: str, error: Optional[str] = None) -> NodeExecutionInfo`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  | Unique identifier for this node instance. |
| `agent` | `Optional[Any]` |  | The agent object (used to extract name/provider/model/client). |
| `response` | `Optional[Any]` |  | Raw response object from the agent, or the envelope dict returned by ``AgentNode.execute()``. |
| `output` | `Optional[Any]` |  | Extracted output value. Passed through untouched -- it is *not* unwrapped, so ``NodeExecutionInfo`` semantics are unchanged. |
| `execution_time` | `float` |  | Wall-clock time for the execution. |
| `status` | `str` |  | Status string (normalised to allowed literals). |
| `error` | `Optional[str]` | `None` | Error message if execution failed. |

Returns: `NodeExecutionInfo` — Populated ``NodeExecutionInfo`` instance.

## Function `determine_run_status`

Compute the overall status for a crew/flow execution.

`determine_run_status(success_count: int, failure_count: int) -> Literal['completed', 'partial', 'failed']`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `success_count` | `int` |  | Number of nodes that completed successfully. |
| `failure_count` | `int` |  | Number of nodes that failed. |

Returns: `Literal['completed', 'partial', 'failed']` — - ``"completed"`` if no failures (including the ``(0, 0)`` case where
no nodes ran — callers that consider an empty run an error should
check ``success_count > 0`` themselves). - ``"failed"`` if no successes (all nodes failed). - ``"partial"`` if there are both successes and failures.
