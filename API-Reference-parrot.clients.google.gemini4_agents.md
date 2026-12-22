# parrot.clients.google.gemini4_agents

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-client-google/src/parrot/clients/google/gemini4_agents.py)

Managed agents and remote sandbox environments for the Gemini 4 client.

## Alias `AIMessage`

Re-exported from [`parrot.models.AIMessage`](API-Reference-parrot.models).

## Alias `CompletionUsage`

Re-exported from [`parrot.models.CompletionUsage`](API-Reference-parrot.models).

## Alias `EnvironmentConfig`

Re-exported from [`parrot.clients.google.gemini4_io.EnvironmentConfig`](API-Reference-parrot.clients.google.gemini4_io).

## Class `Gemini4AgentsMixin`

Google Managed Agents and their sandbox environments.

### Method `Gemini4AgentsMixin.run_managed_agent`

Invoke a Google Managed Agent (Antigravity / Deep Research) asynchronously.

Foreground runs execute the local function tools the agent asks for. Background runs return at
once, so their function calls are reported in ``metadata['pending_function_calls']`` by
``wait_for_interaction()`` and are not executed.

`run_managed_agent(prompt: str, *, agent: Union[str, ManagedAgent] = ManagedAgent.ANTIGRAVITY, agent_config: Optional[Union[ManagedAgentConfig, Dict[str, Any]]] = None, model: Optional[Union[str, Gemini4Model]] = None, environment: Optional[Union[str, EnvironmentConfig]] = 'remote', environment_id: Optional[str] = None, previous_interaction_id: Optional[str] = None, system_instruction: Optional[str] = None, files: Optional[List[Union[str, Path]]] = None, media: Optional[Sequence[MediaInput]] = None, tools: Optional[List[Dict[str, Any]]] = None, background: bool = False, max_total_tokens: Optional[int] = None, timeout: Optional[float] = None, max_iterations: int = 15, continuation_token: Optional[str] = None, continuation_steps: Optional[Sequence[Any]] = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `agent` | `Union[str, ManagedAgent]` | `ManagedAgent.ANTIGRAVITY` |  |
| `agent_config` | `Optional[Union[ManagedAgentConfig, Dict[str, Any]]]` | `None` |  |
| `model` | `Optional[Union[str, Gemini4Model]]` | `None` |  |
| `environment` | `Optional[Union[str, EnvironmentConfig]]` | `'remote'` |  |
| `environment_id` | `Optional[str]` | `None` |  |
| `previous_interaction_id` | `Optional[str]` | `None` |  |
| `system_instruction` | `Optional[str]` | `None` |  |
| `files` | `Optional[List[Union[str, Path]]]` | `None` |  |
| `media` | `Optional[Sequence[MediaInput]]` | `None` |  |
| `tools` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `background` | `bool` | `False` |  |
| `max_total_tokens` | `Optional[int]` | `None` |  |
| `timeout` | `Optional[float]` | `None` |  |
| `max_iterations` | `int` | `15` |  |
| `continuation_token` | `Optional[str]` | `None` |  |
| `continuation_steps` | `Optional[Sequence[Any]]` | `None` |  |

Returns: `AIMessage`

### Method `Gemini4AgentsMixin.stream_managed_agent`

Stream text deltas and a terminal ``AIMessage`` from a Google Managed Agent.

`stream_managed_agent(prompt: str, *, agent: Union[str, ManagedAgent] = ManagedAgent.ANTIGRAVITY, agent_config: Optional[Union[ManagedAgentConfig, Dict[str, Any]]] = None, model: Optional[Union[str, Gemini4Model]] = None, environment: Optional[Union[str, EnvironmentConfig]] = 'remote', environment_id: Optional[str] = None, previous_interaction_id: Optional[str] = None, system_instruction: Optional[str] = None, files: Optional[List[Union[str, Path]]] = None, media: Optional[Sequence[MediaInput]] = None, tools: Optional[List[Dict[str, Any]]] = None, max_total_tokens: Optional[int] = None, timeout: Optional[float] = None, max_iterations: int = 15, continuation_token: Optional[str] = None, continuation_steps: Optional[Sequence[Any]] = None) -> AsyncIterator[Union[str, AIMessage]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `agent` | `Union[str, ManagedAgent]` | `ManagedAgent.ANTIGRAVITY` |  |
| `agent_config` | `Optional[Union[ManagedAgentConfig, Dict[str, Any]]]` | `None` |  |
| `model` | `Optional[Union[str, Gemini4Model]]` | `None` |  |
| `environment` | `Optional[Union[str, EnvironmentConfig]]` | `'remote'` |  |
| `environment_id` | `Optional[str]` | `None` |  |
| `previous_interaction_id` | `Optional[str]` | `None` |  |
| `system_instruction` | `Optional[str]` | `None` |  |
| `files` | `Optional[List[Union[str, Path]]]` | `None` |  |
| `media` | `Optional[Sequence[MediaInput]]` | `None` |  |
| `tools` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `max_total_tokens` | `Optional[int]` | `None` |  |
| `timeout` | `Optional[float]` | `None` |  |
| `max_iterations` | `int` | `15` |  |
| `continuation_token` | `Optional[str]` | `None` |  |
| `continuation_steps` | `Optional[Sequence[Any]]` | `None` |  |

Returns: `AsyncIterator[Union[str, AIMessage]]`

### Method `Gemini4AgentsMixin.create_environment`

Provision a remote sandbox environment via ``client.aio.environments.create``.

`create_environment(config: EnvironmentConfig) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `EnvironmentConfig` |  |  |

Returns: `Dict[str, Any]`

### Method `Gemini4AgentsMixin.upload_environment_file`

Upload a file into a remote sandbox via ``client.aio.environments.files.upload``.

`upload_environment_file(environment_id: str, remote_path: str, file: Union[str, Path, bytes], *, mime_type: Optional[str] = None, overwrite: bool = True) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `environment_id` | `str` |  |  |
| `remote_path` | `str` |  |  |
| `file` | `Union[str, Path, bytes]` |  |  |
| `mime_type` | `Optional[str]` | `None` |  |
| `overwrite` | `bool` | `True` |  |

Returns: `Dict[str, Any]`

### Method `Gemini4AgentsMixin.download_environment_file`

Download a file from a remote sandbox via ``client.aio.environments.files.download``.

`download_environment_file(environment_id: str, remote_path: str) -> bytes`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `environment_id` | `str` |  |  |
| `remote_path` | `str` |  |  |

Returns: `bytes`

### Method `Gemini4AgentsMixin.list_environment_files`

List every file in a remote sandbox, following ``client.aio.environments.files.list`` pages.

`list_environment_files(environment_id: str, *, strict: bool = False) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `environment_id` | `str` |  | The sandbox id. |
| `strict` | `bool` | `False` | Raise ``RuntimeError`` instead of returning a list that may be incomplete: the page cap is reached, a page token repeats, or a response carries no file list. |

Returns: `List[Dict[str, Any]]`

### Method `Gemini4AgentsMixin.delete_environment`

Delete a remote sandbox via ``client.aio.environments.delete``.

`delete_environment(environment_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `environment_id` | `str` |  |  |

## Alias `Gemini4Model`

Re-exported from [`parrot.clients.google.models.Gemini4Model`](API-Reference-parrot.clients.google.models).

## Alias `ManagedAgent`

Re-exported from [`parrot.clients.google.models.ManagedAgent`](API-Reference-parrot.clients.google.models).

## Alias `ManagedAgentConfig`

Re-exported from [`parrot.clients.google.gemini4_io.ManagedAgentConfig`](API-Reference-parrot.clients.google.gemini4_io).

## Alias `MediaInput`

Re-exported from [`parrot.clients.google.gemini4_io.MediaInput`](API-Reference-parrot.clients.google.gemini4_io).

## Alias `ToolCall`

Re-exported from [`parrot.models.ToolCall`](API-Reference-parrot.models).

## Alias `gemini4_io`

Re-exported from [`parrot.clients.google.gemini4_io`](API-Reference-parrot.clients.google).
