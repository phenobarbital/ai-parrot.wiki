# parrot.handlers.user_objects

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-server/src/parrot/handlers/user_objects.py)

UserObjectsHandler - Session-Scoped User Object Management
===========================================================
Manages session-scoped ToolManager and DatasetManager instances for users.

Extracted from AgentTalk to reduce complexity and centralize user object
configuration logic.

## Alias `DatasetEntry`

Re-exported from [`parrot.tools.dataset_manager.DatasetEntry`](API-Reference-parrot.tools.dataset_manager).

## Alias `DatasetManager`

Re-exported from [`parrot.tools.dataset_manager.DatasetManager`](API-Reference-parrot.tools.dataset_manager).

## Alias `MCPServerConfig`

Re-exported from [`parrot.mcp.integration.MCPServerConfig`](API-Reference-parrot.mcp.integration).

## Alias `OAuth2ProviderRegistry`

Re-exported from [`parrot.auth.oauth2.registry.OAuth2ProviderRegistry`](API-Reference-parrot.auth.oauth2.registry).

## Alias `OAuthCredentialResolver`

Re-exported from [`parrot.auth.credentials.OAuthCredentialResolver`](API-Reference-parrot.auth.credentials).

## Alias `PandasAgent`

Re-exported from [`parrot.bots.data.PandasAgent`](API-Reference-parrot.bots.data).

## Alias `ToolConfig`

Re-exported from [`parrot.models.ToolConfig`](API-Reference-parrot.models).

## Alias `ToolManager`

Re-exported from [`parrot.tools.manager.ToolManager`](API-Reference-parrot.tools.manager).

## Class `UserObjectsHandler`

Manages session-scoped ToolManager and DatasetManager instances.

Provides centralized logic for:
- Creating and retrieving session-scoped ToolManager instances
- Creating and retrieving session-scoped DatasetManager instances
- Copying agent configurations to user-specific instances

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `logger` | `logging.Logger` | `None` | Optional logger instance. If not provided, creates one. |

### Method `UserObjectsHandler.get_session_key`

Generate session key for a manager type.

`get_session_key(agent_name: str, manager_type: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Name of the agent (can be None or empty) |
| `manager_type` | `str` |  | Type of manager (e.g., 'tool_manager', 'dataset_manager') |

Returns: `str` — Session key string like '{agent_name}_{manager_type}' or just '{manager_type}'

### Method `UserObjectsHandler.configure_tool_manager`

Configure a ToolManager from request payload or session.

This method handles:
1. Extracting tool configuration from request data
2. Creating or retrieving existing ToolManager from session
3. Registering tools and MCP servers
4. Persisting the ToolManager back to session
5. Cold-session hydration from DocumentDB when user_id and agent_id
   are provided and no ToolManager exists in the session.

`configure_tool_manager(data: Dict[str, Any], request_session: Any, agent_name: str = None, user_id: Optional[str] = None, agent_id: Optional[str] = None) -> tuple[Union[ToolManager, None], List[Dict[str, Any]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  | Request body data (will be mutated - tool_config, tools,   mcp_servers keys will be popped) |
| `request_session` | `Any` |  | Session object for storing/retrieving ToolManager |
| `agent_name` | `str` | `None` | Agent name used to namespace the session key |
| `user_id` | `Optional[str]` | `None` | Authenticated user identifier used for cold-session hydration (optional; hydration skipped when absent). |
| `agent_id` | `Optional[str]` | `None` | Agent identifier retained for caller compatibility (optional; hydration skipped when absent). |

Returns: `tuple[Union[ToolManager, None], List[Dict[str, Any]]]` — Tuple of (ToolManager or None, remaining mcp_servers list)

Raises:

- `ValueError` — If tool_config is not a valid object or configuration is invalid

### Method `UserObjectsHandler.configure_dataset_manager`

Get or create a session-scoped DatasetManager for the user.

This method handles:
1. Checking for existing DatasetManager in session
2. Creating a new DatasetManager if not found
3. Copying datasets from agent's DatasetManager to user's instance
4. Persisting the DatasetManager to session

`configure_dataset_manager(request_session: Any, agent: 'PandasAgent', agent_name: str = None) -> DatasetManager`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request_session` | `Any` |  | Session object for storing/retrieving DatasetManager |
| `agent` | `'PandasAgent'` |  | PandasAgent instance that may have a DatasetManager with datasets |
| `agent_name` | `str` | `None` | Agent name used to namespace the session key.         If not provided, uses agent.name |

Returns: `DatasetManager` — DatasetManager instance (either existing from session or newly created)

## Alias `list_users_integrations`

Re-exported from [`parrot.auth.oauth2.persistence.list_users_integrations`](API-Reference-parrot.auth.oauth2.persistence).

## Alias `request_scoped_copy`

Re-exported from [`parrot.tools.dataset_manager.sources.request_scoped_copy`](API-Reference-parrot.tools.dataset_manager.sources).
