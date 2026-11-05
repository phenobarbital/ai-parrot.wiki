# parrot.a2a.client

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/a2a/client.py)

A2A Client - Connect to remote A2A agents from AI-Parrot.

## Class `A2AAgentConnection`

Represents a connection to a remote A2A agent.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |
| `card` | `AgentCard` |  |  |
| `client` | `'A2AClient'` |  |  |
| `name` | `str` | `''` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |
| `card` | `AgentCard` |  |  |
| `client` | `'A2AClient'` |  |  |
| `name` | `str` | `''` |  |

## Class `A2AClient`

Client for communicating with remote A2A agents.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base_url` | `str` |  | Base URL of the A2A agent (e.g., "https://agent.example.com") |
| `timeout` | `float` | `60.0` | Request timeout in seconds |
| `headers` | `Optional[Dict[str, str]]` | `None` | Additional headers to send with requests |
| `auth_token` | `Optional[str]` | `None` | Bearer token for authentication |
| `api_key` | `Optional[str]` | `None` | API key for authentication (sent as X-API-Key header) |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `agent_card` | `Optional[AgentCard]` | Get the cached agent card. |
| `is_connected` | `bool` |  |

### Method `A2AClient.connect`

Establish connection and discover remote agent.

`connect(session: Optional[aiohttp.ClientSession] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `Optional[aiohttp.ClientSession]` | `None` |  |

### Method `A2AClient.disconnect`

Close the connection.

`disconnect() -> None`

### Method `A2AClient.discover`

Fetch the remote agent's card.

Tries the A2A v1.0 discovery URI (``/.well-known/agent-card.json``)
first and falls back to the v0.3 URI (``/.well-known/agent.json``).
The server's protocol version is detected from the card shape
(presence of ``supportedInterfaces`` => v1.0) and cached on
``self._server_version``.

`discover() -> AgentCard`

Returns: `AgentCard`

### Method `A2AClient.get_skills`

Get available skills from the remote agent.

`get_skills() -> List[AgentSkill]`

Returns: `List[AgentSkill]`

### Method `A2AClient.get_skill`

Get a specific skill by ID.

`get_skill(skill_id: str) -> Optional[AgentSkill]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skill_id` | `str` |  |  |

Returns: `Optional[AgentSkill]`

### Method `A2AClient.send_message`

Send a message to the remote agent and wait for response.

`send_message(content: str, *, context_id: Optional[str] = None, metadata: Optional[Dict[str, Any]] = None) -> Task`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str` |  | The message content |
| `context_id` | `Optional[str]` | `None` | Optional context ID for multi-turn conversations |
| `metadata` | `Optional[Dict[str, Any]]` | `None` | Optional metadata to include |

Returns: `Task` — Task with the response

### Method `A2AClient.stream_message`

Send a message and stream the response.

`stream_message(content: str, *, context_id: Optional[str] = None, metadata: Optional[Dict[str, Any]] = None) -> AsyncIterator[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str` |  | The message content |
| `context_id` | `Optional[str]` | `None` | Optional context ID |
| `metadata` | `Optional[Dict[str, Any]]` | `None` | Optional metadata |

Returns: `AsyncIterator[str]`

### Method `A2AClient.invoke_skill`

Invoke a specific skill on the remote agent.

`invoke_skill(skill_id: str, params: Optional[Dict[str, Any]] = None, *, context_id: Optional[str] = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skill_id` | `str` |  | The skill ID to invoke |
| `params` | `Optional[Dict[str, Any]]` | `None` | Parameters to pass to the skill |
| `context_id` | `Optional[str]` | `None` | Optional context ID |

Returns: `Any` — The skill result (extracted from artifacts)

### Method `A2AClient.get_task`

Get a task by ID.

`get_task(task_id: str) -> Task`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task_id` | `str` |  |  |

Returns: `Task`

### Method `A2AClient.list_tasks`

List tasks with optional filtering.

`list_tasks(context_id: Optional[str] = None, status: Optional[str] = None, page_size: int = 50) -> List[Task]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context_id` | `Optional[str]` | `None` |  |
| `status` | `Optional[str]` | `None` |  |
| `page_size` | `int` | `50` |  |

Returns: `List[Task]`

### Method `A2AClient.cancel_task`

Cancel a running task.

`cancel_task(task_id: str) -> Task`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task_id` | `str` |  |  |

Returns: `Task`

### Method `A2AClient.create_push_config`

Register a push-notification webhook config for a task.

`create_push_config(task_id: str, url: str, *, config_id: str = '', authentication: Optional[Dict[str, Any]] = None, metadata: Optional[Dict[str, Any]] = None) -> TaskPushNotificationConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task_id` | `str` |  |  |
| `url` | `str` |  |  |
| `config_id` | `str` | `''` |  |
| `authentication` | `Optional[Dict[str, Any]]` | `None` |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |

Returns: `TaskPushNotificationConfig`

### Method `A2AClient.get_push_config`

Fetch a single push-notification config.

`get_push_config(task_id: str, config_id: str) -> TaskPushNotificationConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task_id` | `str` |  |  |
| `config_id` | `str` |  |  |

Returns: `TaskPushNotificationConfig`

### Method `A2AClient.list_push_configs`

List all push-notification configs registered for a task.

`list_push_configs(task_id: str) -> List[TaskPushNotificationConfig]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task_id` | `str` |  |  |

Returns: `List[TaskPushNotificationConfig]`

### Method `A2AClient.delete_push_config`

Delete a push-notification config; returns True on success.

`delete_push_config(task_id: str, config_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task_id` | `str` |  |  |
| `config_id` | `str` |  |  |

Returns: `bool`

### Method `A2AClient.rpc_call`

Make a JSON-RPC call to the remote agent.

`rpc_call(method: str, params: Optional[Dict[str, Any]] = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `method` | `str` |  |  |
| `params` | `Optional[Dict[str, Any]]` | `None` |  |

Returns: `Any`

## Class `A2ARemoteAgentInput`

Input schema for A2A remote agent tool.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `question` | `str` |  |
| `context_id` | `Optional[str]` |  |

## Class `A2ARemoteAgentTool`

Wraps a remote A2A agent as a tool that can be used by local agents.

This creates a tool that, when invoked, sends the query to the remote agent.
Properly inherits from AbstractTool for ToolManager compatibility.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `A2AClient` |  | Connected A2AClient instance |
| `tool_name` | `Optional[str]` | `None` | Custom name for the tool (defaults to ask_<agent_name>) |
| `tool_description` | `Optional[str]` | `None` | Custom description (defaults to agent card description) |
| `use_streaming` | `bool` | `False` | Whether to use streaming for responses |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |
| `args_schema` | `Type[BaseModel]` |  |

### Method `A2ARemoteAgentTool.clone`

Clone this tool (shares the client reference).

`clone() -> 'A2ARemoteAgentTool'`

Returns: `'A2ARemoteAgentTool'`

## Class `A2ARemoteSkillTool`

Wraps a specific skill from a remote A2A agent as a tool.

Properly inherits from AbstractTool for ToolManager compatibility.
Dynamically generates input schema from the skill's input_schema.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `A2AClient` |  | Connected A2AClient instance |
| `skill` | `AgentSkill` |  | The AgentSkill to wrap as a tool |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |
| `args_schema` | `Type[BaseModel]` |  |

### Method `A2ARemoteSkillTool.clone`

Clone this tool (shares the client and skill references).

`clone() -> 'A2ARemoteSkillTool'`

Returns: `'A2ARemoteSkillTool'`

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](API-Reference-parrot.tools.abstract).

## Alias `AbstractToolArgsSchema`

Re-exported from [`parrot.tools.abstract.AbstractToolArgsSchema`](API-Reference-parrot.tools.abstract).

## Alias `AgentCard`

Re-exported from [`parrot.a2a.models.AgentCard`](API-Reference-parrot.a2a.models).

## Alias `AgentSkill`

Re-exported from [`parrot.a2a.models.AgentSkill`](API-Reference-parrot.a2a.models).

## Alias `Artifact`

Re-exported from [`parrot.a2a.models.Artifact`](API-Reference-parrot.a2a.models).

## Alias `Message`

Re-exported from [`parrot.a2a.models.Message`](API-Reference-parrot.a2a.models).

## Alias `Part`

Re-exported from [`parrot.a2a.models.Part`](API-Reference-parrot.a2a.models).

## Alias `Task`

Re-exported from [`parrot.a2a.models.Task`](API-Reference-parrot.a2a.models).

## Alias `TaskPushNotificationConfig`

Re-exported from [`parrot.a2a.models.TaskPushNotificationConfig`](API-Reference-parrot.a2a.models).

## Alias `TaskState`

Re-exported from [`parrot.a2a.models.TaskState`](API-Reference-parrot.a2a.models).

## Alias `TaskStatus`

Re-exported from [`parrot.a2a.models.TaskStatus`](API-Reference-parrot.a2a.models).

## Alias `parse_task_state`

Re-exported from [`parrot.a2a.models.parse_task_state`](API-Reference-parrot.a2a.models).
