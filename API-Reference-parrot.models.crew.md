# parrot.models.crew

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/models/crew.py)

Data models for Agent Crew execution results.

Provides standardized output format for all crew execution modes.

## Alias `AIMessage`

Re-exported from [`parrot.models.responses.AIMessage`](API-Reference-parrot.models.responses).

## Class `AgentExecutionInfo`

Information about an agent's execution in a crew workflow.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  |  |
| `agent_name` | `str` |  |  |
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
| `agent_id` | `str` |  | Unique identifier for the agent |
| `agent_name` | `str` |  | Human-readable name of the agent |
| `provider` | `Optional[str]` | `None` | LLM provider used (e.g., 'openai', 'anthropic', 'google') |
| `model` | `Optional[str]` | `None` | Model name used (e.g., 'gpt-4', 'claude-3-opus') |
| `execution_time` | `float` | `0.0` | Time taken to execute this agent (seconds) |
| `tool_calls` | `List[Dict[str, Any]]` | `field(default_factory=list)` | List of tool calls made by this agent |
| `status` | `Literal['completed', 'failed', 'pending', 'running']` | `'pending'` | Execution status of the agent |
| `error` | `Optional[str]` | `None` | Error message if agent failed |
| `client` | `Optional[str]` | `None` | Concrete client class name backing the agent (if available) |
| `usage` | `Optional[Dict[str, Any]]` | `None` | Token usage and timing information |

### Method `AgentExecutionInfo.to_dict`

Serialise the execution info to a plain dictionary.

`to_dict() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

## Alias `AgentResponse`

Re-exported from [`parrot.models.responses.AgentResponse`](API-Reference-parrot.models.responses).

## Class `AgentResult`

Captures a single agent execution with full context

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  |  |
| `agent_name` | `str` |  |  |
| `task` | `str` |  |  |
| `result` | `Any` |  |  |
| `ai_message` | `Optional['AIMessage']` | `None` |  |
| `metadata` | `Dict[str, Any]` | `dict()` |  |
| `execution_time` | `float` | `0.0` |  |
| `timestamp` | `datetime` | `datetime.utcnow()` |  |
| `parent_execution_id` | `Optional[str]` | `None` |  |
| `execution_id` | `str` | `(lambda: str(uuid.uuid4()))()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  |  |
| `agent_name` | `str` |  |  |
| `task` | `str` |  |  |
| `result` | `Any` |  |  |
| `ai_message` | `Optional['AIMessage']` | `None` |  |
| `metadata` | `Dict[str, Any]` | `field(default_factory=dict)` |  |
| `execution_time` | `float` | `0.0` |  |
| `timestamp` | `datetime` | `field(default_factory=datetime.utcnow)` |  |
| `parent_execution_id` | `Optional[str]` | `None` |  |
| `execution_id` | `str` | `field(default_factory=lambda: str(uuid.uuid4()))` |  |

### Method `AgentResult.to_text`

Convert execution result to text for vectorization

`to_text() -> str`

Returns: `str`

## Class `CrewResult`

Standardized result from crew execution.

This dataclass provides a consistent interface across all crew execution modes
(sequential, parallel, flow, FSM) and is compatible with OutputFormatter.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `output` | `Any` |  |  |
| `responses` | `Dict[str, ResponseType]` | `dict()` |  |
| `summary` | `str` | `''` |  |
| `agents` | `List[AgentExecutionInfo]` | `list()` |  |
| `execution_log` | `List[Dict[str, Any]]` | `list()` |  |
| `total_time` | `float` | `0.0` |  |
| `status` | `Literal['completed', 'partial', 'failed']` | `'completed'` |  |
| `errors` | `Dict[str, str]` | `dict()` |  |
| `metadata` | `Dict[str, Any]` | `dict()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `output` | `Any` |  | The final output text (alias for content) |
| `responses` | `Dict[str, ResponseType]` | `field(default_factory=dict)` | List of raw response objects (AIMessage/AgentResponse) from each agent |
| `summary` | `str` | `''` |  |
| `agents` | `List[AgentExecutionInfo]` | `field(default_factory=list)` | Detailed information about each agent's execution |
| `execution_log` | `List[Dict[str, Any]]` | `field(default_factory=list)` | Detailed log of execution steps |
| `total_time` | `float` | `0.0` | Total execution time in seconds |
| `status` | `Literal['completed', 'partial', 'failed']` | `'completed'` | Overall execution status |
| `errors` | `Dict[str, str]` | `field(default_factory=dict)` | Dictionary of errors by agent_id (if any) |
| `metadata` | `Dict[str, Any]` | `field(default_factory=dict)` | Additional metadata about the execution |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `content` | `Optional[Any]` | Alias for the final output content. |
| `final_result` | `Optional[Any]` | Compatibility alias for previous API. |
| `success` | `bool` | Boolean success flag for backward compatibility. |
| `agent_results` | `Dict[str, Any]` | Map agent IDs to their outputs. |
| `completed` | `List[str]` | Return agent IDs with successful execution. |
| `failed` | `List[str]` | Return agent IDs with failed execution. |
| `total_execution_time` | `float` | Compatibility alias for total execution time. |

### Method `CrewResult.to_dict`

Convert CrewResult to a JSON-serializable dictionary.

This method extracts only essential, serializable data from nested objects
to avoid recursion issues with the JSON encoder.

`to_dict() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

## Attribute `ResponseType`

## Class `VectorStoreProtocol`

Protocol for vector store implementations

### Method `VectorStoreProtocol.encode`

Encode texts to embeddings

`encode(texts: List[str]) -> np.ndarray`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `texts` | `List[str]` |  |  |

Returns: `np.ndarray`

## Function `build_agent_metadata`

Create execution metadata for an agent run.

`build_agent_metadata(agent_id: str, agent: Optional[Any], response: Optional[ResponseType], output: Optional[Any], execution_time: float, status: str, error: Optional[str] = None) -> AgentExecutionInfo`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  |  |
| `agent` | `Optional[Any]` |  |  |
| `response` | `Optional[ResponseType]` |  |  |
| `output` | `Optional[Any]` |  |  |
| `execution_time` | `float` |  |  |
| `status` | `str` |  |  |
| `error` | `Optional[str]` | `None` |  |

Returns: `AgentExecutionInfo`

## Function `determine_run_status`

Compute the overall status for a crew execution.

`determine_run_status(success_count: int, failure_count: int) -> Literal['completed', 'partial', 'failed']`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `success_count` | `int` |  |  |
| `failure_count` | `int` |  |  |

Returns: `Literal['completed', 'partial', 'failed']`
