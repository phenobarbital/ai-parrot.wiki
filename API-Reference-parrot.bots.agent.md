# parrot.bots.agent

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/agent.py)

## Alias `AGENTS_DIR`

Re-exported from [`parrot.conf.AGENTS_DIR`](API-Reference-parrot.conf).

## Alias `AGENT_PROMPT`

Re-exported from [`parrot.bots.prompts.AGENT_PROMPT`](API-Reference-parrot.bots.prompts).

## Alias `AIMessage`

Re-exported from [`parrot.models.responses.AIMessage`](API-Reference-parrot.models.responses).

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](API-Reference-parrot.tools.abstract).

## Class `Agent`

A general-purpose agent with no additional tools.

### Method `Agent.agent_tools`

Return the agent-specific tools.

`agent_tools() -> List[AbstractTool]`

Returns: `List[AbstractTool]`

## Alias `AgentContext`

Re-exported from [`parrot.tools.agent.AgentContext`](API-Reference-parrot.tools.agent).

## Alias `AgentMemoryMixin`

Re-exported from [`parrot.memory.agent_memory.AgentMemoryMixin`](API-Reference-parrot.memory.agent_memory).

## Alias `AgentResponse`

Re-exported from [`parrot.models.responses.AgentResponse`](API-Reference-parrot.models.responses).

## Alias `AgentTool`

Re-exported from [`parrot.tools.agent.AgentTool`](API-Reference-parrot.tools.agent).

## Alias `AnswerMemory`

Re-exported from [`parrot.memory.AnswerMemory`](API-Reference-parrot.memory).

## Class `BasicAgent`

Represents an Agent in Navigator.

Agents are chatbots that can access to Tools and execute commands.
Each Agent has a name, a role, a goal, a backstory,
and an optional language model (llm).

These agents are designed to interact with structured and unstructured data sources.

Features:
- Built-in MCP server support (no separate mixin needed)
- Can connect to HTTP, OAuth, API-key authenticated, and local MCP servers
- Automatic tool registration from MCP servers
- Compatible with all existing agent functionality
- Notification capabilities through various channels (e.g., email, Slack, Teams)

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `'Agent'` |  |
| `agent_id` | `Optional[str]` | `None` |  |
| `use_llm` | `str` | `'google'` |  |
| `llm` | `str` | `None` |  |
| `tools` | `List[AbstractTool]` | `None` |  |
| `system_prompt` | `str` | `None` |  |
| `human_prompt` | `str` | `None` |  |
| `use_tools` | `bool` | `True` |  |
| `instructions` | `Optional[str]` | `None` |  |
| `dataframes` | `Optional[Dict[str, pd.DataFrame]]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `task_memory_runtime` | `Optional[Any]` |  |
| `speech_context` | `str` |  |
| `speech_system_prompt` | `str` |  |
| `podcast_system_instruction` | `str` |  |
| `speech_length` | `int` |  |
| `num_speakers` | `int` |  |
| `speech_backend` | `SpeechBackend` |  |
| `speech_mode` | `SpeechMode` |  |
| `speech_voice` | `Optional[str]` |  |
| `speech_language` | `Optional[str]` |  |
| `speech_format` | `Optional[str]` |  |
| `speakers` | `Dict[str, str]` |  |
| `max_tokens` | `int` |  |
| `report_template` | `str` |  |
| `system_prompt_template` | `str` |  |
| `speech_tts_options` | `Dict[str, Any]` |  |
| `agent_id` | `Optional[str]` |  |
| `agent_name` | `Optional[str]` |  |
| `a2ui_authoring` | `bool` |  |

### Method `BasicAgent.configure`

Async setup hook (overrides ``Chatbot.configure``).

FEAT-380 (TASK-1944): wiring REPL/pandas tool namespaces into any
registered ``WorkingMemoryToolkit`` needs an async round-trip to each
tool's worker process (``snapshot()``) and therefore cannot run in
the synchronous ``__init__`` anymore — it runs here instead, after
the base configuration completes.

FEAT-1002 (TASK-6305): the A2UI authoring toolkit and prompt bootstrap
install BEFORE ``super().configure(app)`` so both the normal and the
streaming prompt paths see the four ``a2ui_*`` tools and the bootstrap.

`configure(app=None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` |  | `None` |  |

### Method `BasicAgent.handle_files`

Persist every uploaded file and register the tabular ones as DataFrames.

HARD CUT (FEAT-639): previously returned List[str] of DataFrame names.

`handle_files(attachments: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attachments` | `Dict[str, Any]` |  | Mapping of filename to aiohttp FileField, file-like object, or raw bytes. |

Returns: `Dict[str, Any]` — {"dataframes": [str, ...],          # slugs registered via add_dataframe
"files": [dict, ...],             # SessionFileRecord dicts, attachable by file_id
"errors": [{"filename": str, "error": str}, ...]}

### Method `BasicAgent.agent_tools`

Return the agent-specific tools.

`agent_tools() -> List[AbstractTool]`

Returns: `List[AbstractTool]`

### Method `BasicAgent.set_response`

Set the response for the agent.

`set_response(response: AgentResponse)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `AgentResponse` |  |  |

### Method `BasicAgent.save_document`

Save the document to a file.

`save_document(content: str, prefix: str = 'report', extension: str = 'txt', directory: Optional[Path] = None, subdir: str = 'documents') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str` |  |  |
| `prefix` | `str` | `'report'` |  |
| `extension` | `str` | `'txt'` |  |
| `directory` | `Optional[Path]` | `None` |  |
| `subdir` | `str` | `'documents'` |  |

### Method `BasicAgent.open_prompt`

Opens a prompt file and returns its content.

`open_prompt(prompt_file: str = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt_file` | `str` | `None` |  |

Returns: `str`

### Method `BasicAgent.open_query`

Opens a query string and formats it with provided keyword arguments.

`open_query(query: str, directory: Optional[Path] = None, **kwargs) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `directory` | `Optional[Path]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `str`

### Method `BasicAgent.generate_report`

Generate a report based on the provided prompt.

`generate_report(prompt_file: str, save: bool = False, directory: Optional[Path] = None, **kwargs) -> Tuple[AIMessage, AgentResponse]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt_file` | `str` |  |  |
| `save` | `bool` | `False` |  |
| `directory` | `Optional[Path]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `Tuple[AIMessage, AgentResponse]`

### Method `BasicAgent.save_transcript`

Save the transcript to a file.

`save_transcript(transcript: str, filename: str = None, prefix: str = 'transcript', directory: Optional[str] = None, subdir='transcripts') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `transcript` | `str` |  |  |
| `filename` | `str` | `None` |  |
| `prefix` | `str` | `'transcript'` |  |
| `directory` | `Optional[str]` | `None` |  |
| `subdir` |  | `'transcripts'` |  |

Returns: `str`

### Method `BasicAgent.pdf_report`

Generate a report based on the provided prompt.

`pdf_report(content: str, filename_prefix: str = 'report', directory: Optional[Path] = None, title: str = None, **kwargs) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str` |  |  |
| `filename_prefix` | `str` | `'report'` |  |
| `directory` | `Optional[Path]` | `None` |  |
| `title` | `str` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `str`

### Method `BasicAgent.markdown_report`

Saving Markdown report based on provided file.

`markdown_report(content: str, filename: Optional[str] = None, filename_prefix: str = 'report', directory: Optional[Path] = None, subdir: str = 'documents', **kwargs) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str` |  |  |
| `filename` | `Optional[str]` | `None` |  |
| `filename_prefix` | `str` | `'report'` |  |
| `directory` | `Optional[Path]` | `None` |  |
| `subdir` | `str` | `'documents'` |  |
| `**kwargs` |  | `{}` |  |

Returns: `str`

### Method `BasicAgent.speech_report`

Generate a Transcript Report and a Podcast based on findings.

`speech_report(report: str, max_lines: int = 15, num_speakers: int = 2, podcast_instructions: Optional[str] = 'for_podcast.txt', directory: Optional[Path] = None, output_directory: Optional[Path] = None, script_model: Optional[str] = None, tts_model: Optional[str] = None, tts_backend: Optional[SpeechBackend] = None, speech_mode: Optional[SpeechMode] = None, **kwargs) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `report` | `str` |  |  |
| `max_lines` | `int` | `15` |  |
| `num_speakers` | `int` | `2` |  |
| `podcast_instructions` | `Optional[str]` | `'for_podcast.txt'` |  |
| `directory` | `Optional[Path]` | `None` |  |
| `output_directory` | `Optional[Path]` | `None` |  |
| `script_model` | `Optional[str]` | `None` |  |
| `tts_model` | `Optional[str]` | `None` |  |
| `tts_backend` | `Optional[SpeechBackend]` | `None` |  |
| `speech_mode` | `Optional[SpeechMode]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `Dict[str, Any]`

### Method `BasicAgent.report`

Generate a report based on the provided prompt.

`report(prompt_file: str, **kwargs) -> AgentResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt_file` | `str` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `AgentResponse`

### Method `BasicAgent.generate_presentation`

Generate a PowerPoint presentation using the provided tool.

`generate_presentation(content: str, filename_prefix: str = 'report', template_name: Optional[str] = None, pptx_template: str = 'corporate_template.pptx', output_dir: Optional[Path] = None, title: str = None, **kwargs)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str` |  |  |
| `filename_prefix` | `str` | `'report'` |  |
| `template_name` | `Optional[str]` | `None` |  |
| `pptx_template` | `str` | `'corporate_template.pptx'` |  |
| `output_dir` | `Optional[Path]` | `None` |  |
| `title` | `str` | `None` |  |
| `**kwargs` |  | `{}` |  |

### Method `BasicAgent.create_speech`

Generate a Transcript Report and a Podcast based on findings.

`create_speech(content: str, language: str = 'en-US', only_script: bool = False, **kwargs) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str` |  |  |
| `language` | `str` | `'en-US'` |  |
| `only_script` | `bool` | `False` |  |
| `**kwargs` |  | `{}` |  |

Returns: `Dict[str, Any]`

### Method `BasicAgent.add_mcp_server`

Add an MCP server and register its tools.

`add_mcp_server(config: MCPServerConfig) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `MCPServerConfig` |  | MCPServerConfig with connection details |

Returns: `List[str]` — List of registered tool names

### Method `BasicAgent.setup_mcp_servers`

Add several MCP servers at once.

Called by the agent registry with the ``mcp_servers`` section of an
agent definition. A server that fails to register is logged and
skipped; the remaining servers are still added.

`setup_mcp_servers(configurations: Optional[List[MCPServerConfig]] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `configurations` | `Optional[List[MCPServerConfig]]` | `None` | List of MCPServerConfig objects (``None`` is a no-op). |

### Method `BasicAgent.add_mcp_server_url`

Convenience method to add a public URL-based MCP server.

This is a simplified interface for adding HTTP MCP servers
without manually creating MCPServerConfig objects.

`add_mcp_server_url(name: str, url: str, auth_type: Optional[str] = None, auth_config: Optional[Dict[str, Any]] = None, headers: Optional[Dict[str, str]] = None, allowed_tools: Optional[List[str]] = None, blocked_tools: Optional[List[str]] = None, **kwargs) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Unique name for the MCP server |
| `url` | `str` |  | Base URL of the MCP server |
| `auth_type` | `Optional[str]` | `None` | Optional authentication type ('api_key', 'bearer', 'oauth', 'basic') |
| `auth_config` | `Optional[Dict[str, Any]]` | `None` | Authentication configuration dict |
| `headers` | `Optional[Dict[str, str]]` | `None` | Additional HTTP headers |
| `allowed_tools` | `Optional[List[str]]` | `None` | Whitelist of tool names to register |
| `blocked_tools` | `Optional[List[str]]` | `None` | Blacklist of tool names to skip |
| `**kwargs` |  | `{}` | Additional MCPServerConfig parameters |

Returns: `List[str]` — List of registered tool names

### Method `BasicAgent.add_local_mcp_server`

Add a local stdio MCP server.

`add_local_mcp_server(name: str, script_path: Union[str, Path], interpreter: str = 'python', **kwargs) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Unique name for the MCP server |
| `script_path` | `Union[str, Path]` |  | Path to the MCP server script |
| `interpreter` | `str` | `'python'` | Interpreter to use (default: "python") |
| `**kwargs` |  | `{}` | Additional MCPServerConfig parameters |

Returns: `List[str]` — List of registered tool names

### Method `BasicAgent.add_http_mcp_server`

Add an HTTP MCP server with optional authentication.

This is an alias for add_mcp_server_url for backward compatibility.

`add_http_mcp_server(name: str, url: str, auth_type: Optional[str] = None, auth_config: Optional[Dict[str, Any]] = None, headers: Optional[Dict[str, str]] = None, **kwargs) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Unique name for the MCP server |
| `url` | `str` |  | Base URL of the MCP server |
| `auth_type` | `Optional[str]` | `None` | Optional authentication type |
| `auth_config` | `Optional[Dict[str, Any]]` | `None` | Authentication configuration |
| `headers` | `Optional[Dict[str, str]]` | `None` | Additional HTTP headers |
| `**kwargs` |  | `{}` | Additional MCPServerConfig parameters |

Returns: `List[str]` — List of registered tool names

### Method `BasicAgent.add_api_key_mcp_server`

Add an API-key authenticated MCP server.

`add_api_key_mcp_server(name: str, url: str, api_key: str, header_name: str = 'X-API-Key', use_bearer_prefix: bool = False, **kwargs) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Unique name for the MCP server |
| `url` | `str` |  | Base URL of the MCP server |
| `api_key` | `str` |  | API key for authentication |
| `header_name` | `str` | `'X-API-Key'` | Header name for the API key (default: "X-API-Key") |
| `use_bearer_prefix` | `bool` | `False` | If True, prepend "Bearer " to the API key value (default: False) |
| `**kwargs` |  | `{}` | Additional MCPServerConfig parameters |

Returns: `List[str]` — List of registered tool names

### Method `BasicAgent.remove_mcp_server`

Remove an MCP server and unregister its tools.

`remove_mcp_server(server_name: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `server_name` | `str` |  | Name of the MCP server to remove |

### Method `BasicAgent.list_mcp_servers`

List all connected MCP servers.

`list_mcp_servers() -> List[str]`

Returns: `List[str]` — List of MCP server names

### Method `BasicAgent.get_mcp_client`

Get the MCP client for a specific server.

`get_mcp_client(server_name: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `server_name` | `str` |  | Name of the MCP server |

### Method `BasicAgent.shutdown`

Shutdown the agent and disconnect all MCP servers.

`shutdown(**kwargs)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

### Method `BasicAgent.as_tool`

Convert this agent into an AgentTool that can be used by other agents.

This allows agents to be composed and used as tools in orchestration scenarios.

`as_tool(tool_name: str = None, tool_description: str = None, use_conversation_method: bool = True, context_filter: Optional[Callable[[AgentContext], AgentContext]] = None) -> AgentTool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` | `None` | Custom name for the tool (defaults to agent name) |
| `tool_description` | `str` | `None` | Description of what this agent does |
| `use_conversation_method` | `bool` | `True` | Whether to use conversation() or invoke() |
| `context_filter` | `Optional[Callable[[AgentContext], AgentContext]]` | `None` | Optional function to filter context before execution |

Returns: `AgentTool` — Tool wrapper for this agent

### Method `BasicAgent.register_as_tool`

Register this agent as a tool in another agent's tool manager.

This is a convenience method that combines as_tool() and registration.

`register_as_tool(target_agent: BasicAgent, tool_name: str = None, tool_description: str = None, **kwargs) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target_agent` | `BasicAgent` |  | The agent to register this tool with |
| `tool_name` | `str` | `None` | Custom name for the tool |
| `tool_description` | `str` | `None` | Description of what this agent does |
| `**kwargs` |  | `{}` | Additional arguments for as_tool() |

### Method `BasicAgent.add_dataframe`

Add a dataframe to the agent and configure PythonPandasTool.

`add_dataframe(df, name: str = None)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `df` |  |  | pandas DataFrame to add |
| `name` | `str` | `None` | Optional name for the dataframe. If None, uses df{index} |

### Method `BasicAgent.create_system_prompt`

`create_system_prompt(**kwargs)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

### Method `BasicAgent.remove_dataframe`

Remove a dataframe by name.

`remove_dataframe(name: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

### Method `BasicAgent.followup`

Generate a follow-up question using a previous turn as context.

`followup(question: str, turn_id: str, data: Any, session_id: Optional[str] = None, user_id: Optional[str] = None, use_conversation_history: bool = True, memory: Optional[Any] = None, ctx: Optional[Any] = None, structured_output: Optional[Any] = None, output_mode: Any = None, format_kwargs: dict = None, return_structured: bool = True, **kwargs) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `turn_id` | `str` |  |  |
| `data` | `Any` |  |  |
| `session_id` | `Optional[str]` | `None` |  |
| `user_id` | `Optional[str]` | `None` |  |
| `use_conversation_history` | `bool` | `True` |  |
| `memory` | `Optional[Any]` | `None` |  |
| `ctx` | `Optional[Any]` | `None` |  |
| `structured_output` | `Optional[Any]` | `None` |  |
| `output_mode` | `Any` | `None` |  |
| `format_kwargs` | `dict` | `None` |  |
| `return_structured` | `bool` | `True` |  |
| `**kwargs` |  | `{}` |  |

Returns: `AIMessage`

## Alias `Chatbot`

Re-exported from [`parrot.bots.chatbot.Chatbot`](API-Reference-parrot.bots.chatbot).

## Alias `ConversationalScriptConfig`

Re-exported from [`parrot.models.google.ConversationalScriptConfig`](API-Reference-parrot.models.google).

## Alias `FictionalSpeaker`

Re-exported from [`parrot.models.google.FictionalSpeaker`](API-Reference-parrot.models.google).

## Alias `MCPServerConfig`

Re-exported from [`parrot.mcp.MCPServerConfig`](API-Reference-parrot.mcp).

## Alias `NotificationMixin`

Re-exported from [`parrot.notifications.NotificationMixin`](API-Reference-parrot.notifications).

## Alias `PromptBuilder`

Re-exported from [`parrot.bots.prompts.builder.PromptBuilder`](API-Reference-parrot.bots.prompts.builder).

## Alias `PythonPandasTool`

Re-exported from [`parrot.tools.pythonpandas.PythonPandasTool`](API-Reference-parrot.tools.pythonpandas).

## Alias `STATIC_DIR`

Re-exported from [`parrot.conf.STATIC_DIR`](API-Reference-parrot.conf).

## Alias `SessionFileStore`

Re-exported from [`parrot.interfaces.file.session.SessionFileStore`](API-Reference-parrot.interfaces.file.session).

## Alias `SpeakerConfig`

Re-exported from [`parrot.models.outputs.SpeakerConfig`](API-Reference-parrot.models.outputs).

## Attribute `SpeechBackend`

## Alias `SpeechGenerationPrompt`

Re-exported from [`parrot.models.outputs.SpeechGenerationPrompt`](API-Reference-parrot.models.outputs).

## Attribute `SpeechMode`

## Alias `ToJsonTool`

Re-exported from [`parrot.tools.json_tool.ToJsonTool`](API-Reference-parrot.tools.json_tool).

## Alias `create_api_key_mcp_server`

Re-exported from [`parrot.mcp.create_api_key_mcp_server`](API-Reference-parrot.mcp).

## Alias `create_http_mcp_server`

Re-exported from [`parrot.mcp.create_http_mcp_server`](API-Reference-parrot.mcp).

## Alias `create_local_mcp_server`

Re-exported from [`parrot.mcp.create_local_mcp_server`](API-Reference-parrot.mcp).

## Alias `current_context`

Re-exported from [`parrot.utils.helpers.current_context`](API-Reference-parrot.utils.helpers).

## Alias `markdown_to_plain`

Re-exported from [`parrot.outputs.formats.text.markdown_to_plain`](API-Reference-parrot.outputs.formats.text).
