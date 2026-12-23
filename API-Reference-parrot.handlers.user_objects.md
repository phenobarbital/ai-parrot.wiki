# parrot.handlers.user_objects

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/handlers/user_objects.py)

UserObjectsHandler - Session-Scoped User Object Management
===========================================================
Manages session-scoped ToolManager and DatasetManager instances for users.

Extracted from AgentTalk to reduce complexity and centralize user object
configuration logic.

## Alias `CallerScope`

Re-exported from [`parrot.datacatalog.caller.CallerScope`](API-Reference-parrot.datacatalog.caller).

## Alias `CatalogGrant`

Re-exported from [`parrot.datacatalog.models.CatalogGrant`](API-Reference-parrot.datacatalog.models).

## Alias `CatalogView`

Re-exported from [`parrot.datacatalog.catalog.CatalogView`](API-Reference-parrot.datacatalog.catalog).

## Alias `DataCatalog`

Re-exported from [`parrot.datacatalog.catalog.DataCatalog`](API-Reference-parrot.datacatalog.catalog).

## Alias `DatasetCachePolicy`

Re-exported from [`parrot.tools.dataset_manager.catalog_snapshots.DatasetCachePolicy`](API-Reference-parrot.tools.dataset_manager.catalog_snapshots).

## Alias `DatasetEntry`

Re-exported from [`parrot.tools.dataset_manager.DatasetEntry`](API-Reference-parrot.tools.dataset_manager).

## Alias `DatasetManager`

Re-exported from [`parrot.tools.dataset_manager.DatasetManager`](API-Reference-parrot.tools.dataset_manager).

## Alias `DatasourceSpec`

Re-exported from [`parrot.tools.dataset_manager.config.DatasourceSpec`](API-Reference-parrot.tools.dataset_manager.config).

## Alias `EMPTY_SCOPE`

Re-exported from [`parrot.handlers.scope.EMPTY_SCOPE`](API-Reference-parrot.handlers.scope).

## Alias `ExtraQuerySlug`

Re-exported from [`parrot.models.datasets.ExtraQuerySlug`](API-Reference-parrot.models.datasets).

## Alias `MCPServerConfig`

Re-exported from [`parrot.mcp.integration.MCPServerConfig`](API-Reference-parrot.mcp.integration).

## Alias `OAuth2ProviderRegistry`

Re-exported from [`parrot.auth.oauth2.registry.OAuth2ProviderRegistry`](API-Reference-parrot.auth.oauth2.registry).

## Alias `OAuthCredentialResolver`

Re-exported from [`parrot.auth.credentials.OAuthCredentialResolver`](API-Reference-parrot.auth.credentials).

## Alias `PandasAgent`

Re-exported from [`parrot.bots.data.PandasAgent`](API-Reference-parrot.bots.data).

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Alias `RequestScope`

Re-exported from [`parrot.handlers.scope.RequestScope`](API-Reference-parrot.handlers.scope).

## Alias `ToolConfig`

Re-exported from [`parrot.models.ToolConfig`](API-Reference-parrot.models).

## Alias `ToolManager`

Re-exported from [`parrot.tools.manager.ToolManager`](API-Reference-parrot.tools.manager).

## Class `UnknownDatasetContextError`

The agent declares no dataset context with the requested name (FEAT-949).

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

### Method `UserObjectsHandler.get_dataset_session_key`

Return the default DatasetManager key, suffixed for a dataset context when given.

`get_dataset_session_key(agent_name: str, context: Optional[str] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |
| `context` | `Optional[str]` | `None` |  |

Returns: `str`

### Method `UserObjectsHandler.get_active_dataset_context`

Return the session's last activated dataset context for an agent, if present.

`get_active_dataset_context(request_session: Any, agent_name: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request_session` | `Any` |  |  |
| `agent_name` | `str` |  |  |

Returns: `Optional[str]`

### Method `UserObjectsHandler.set_active_dataset_context`

Set an agent's active dataset context, removing the pointer when context is None.

`set_active_dataset_context(request_session: Any, agent_name: str, context: Optional[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request_session` | `Any` |  |  |
| `agent_name` | `str` |  |  |
| `context` | `Optional[str]` |  |  |

### Method `UserObjectsHandler.new_session_dataset_manager`

Build an empty session DatasetManager that keeps the agent manager's settings and guards.

Dataset tool calls of a request are served by the session manager (FEAT-949), so it must enforce the
same policy, data-plane guards, catalog configuration, and query slug loader as the agent's manager.

`new_session_dataset_manager(agent_dm: Any) -> DatasetManager`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_dm` | `Any` |  | The agent's DatasetManager, or ``None``. |

Returns: `DatasetManager` — A new DatasetManager with an empty dataset registry.

### Method `UserObjectsHandler.remember_query_slug`

Record a user-added query slug as plain session data.

Session DatasetManagers are in-memory objects the session storage does not persist; this record is
what lets a rebuilt catalog get the slug back on a later request.

`remember_query_slug(request_session: Any, agent_name: str, context: Optional[str], name: str, slug: str, description: str = '', metadata: Optional[Dict[str, Any]] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request_session` | `Any` |  |  |
| `agent_name` | `str` |  |  |
| `context` | `Optional[str]` |  |  |
| `name` | `str` |  |  |
| `slug` | `str` |  |  |
| `description` | `str` | `''` |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |

### Method `UserObjectsHandler.forget_query_slug`

Drop the record of a user-added query slug, if any.

`forget_query_slug(request_session: Any, agent_name: str, context: Optional[str], name: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request_session` | `Any` |  |  |
| `agent_name` | `str` |  |  |
| `context` | `Optional[str]` |  |  |
| `name` | `str` |  |  |

### Method `UserObjectsHandler.restore_query_slugs`

Re-register the recorded user-added query slugs on a freshly built catalog.

`restore_query_slugs(dataset_manager: DatasetManager, request_session: Any, agent_name: str, context: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dataset_manager` | `DatasetManager` |  |  |
| `request_session` | `Any` |  |  |
| `agent_name` | `str` |  |  |
| `context` | `Optional[str]` | `None` |  |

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

When the agent's DatasetManager configures ``data_catalog``, this resolves the trusted
server :class:`RequestScope` (via ``scope``, ``get_scope_resolver(request.app)``; anonymous
without either), builds a per-caller :class:`CallerScope`, and hydrates a
session-owned DatasetManager from ``view.datasources()`` via
``_register_context_datasources`` before any context-profile rejection. The shared
agent manager is never mutated.

Otherwise, this method handles:
1. Delegating declared dataset contexts to ``_configure_context_dataset_manager``
2. Checking for an existing DatasetManager in session
3. Creating a new DatasetManager and copying agent entries if not found
4. Persisting the DatasetManager to session

`configure_dataset_manager(request_session: Any, agent: 'PandasAgent', agent_name: str = None, context: Optional[str] = None, *, request: Optional[Any] = None, scope: Optional[RequestScope] = None, permission_context: Optional[Any] = None) -> DatasetManager`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request_session` | `Any` |  | Session object for storing/retrieving DatasetManager |
| `agent` | `'PandasAgent'` |  | PandasAgent instance that may have a DatasetManager with datasets |
| `agent_name` | `str` | `None` | Agent name used to namespace the session key.         If not provided, uses agent.name |
| `context` | `Optional[str]` | `None` | Optional dataset context name. Builds or returns that context's DatasetManager when supplied (or partitions a catalog-hydrated session key). |
| `request` | `Optional[Any]` | `None` | Optional aiohttp request used to resolve ``RequestScope`` via ``get_scope_resolver(request.app)``. |
| `scope` | `Optional[RequestScope]` | `None` | Optional already-resolved trusted server ``RequestScope``. |
| `permission_context` | `Optional[Any]` | `None` | Optional ``PermissionContext`` forwarded to ``CallerScope.from_request_scope`` for PBAC clearance resolution. |

Returns: `DatasetManager` — DatasetManager instance (either existing from session or newly created)

Raises:

- `UnknownDatasetContextError` — If the agent has no ``data_catalog`` and does not
declare the requested context.

### Method `UserObjectsHandler.inherit_agent_state`

Give a default session catalog the agent's datasets, filter definitions and files.

Context catalogs never call this: they hold only what their profile and the user add.

`inherit_agent_state(dataset_manager: DatasetManager, agent_dm: Optional[DatasetManager], copy_entry: Callable[[str, DatasetEntry], DatasetEntry]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dataset_manager` | `DatasetManager` |  | The default session catalog. |
| `agent_dm` | `Optional[DatasetManager]` |  | The agent's DatasetManager, if any. |
| `copy_entry` | `Callable[[str, DatasetEntry], DatasetEntry]` |  | Builds the session entry for one agent dataset. |

### Method `UserObjectsHandler.add_query_slugs`

Add query slugs without replacing existing dataset entries.

`add_query_slugs(dataset_manager: DatasetManager, query_slugs: Sequence['ExtraQuerySlug'], request_session: Any = None, agent_name: str = '', context: Optional[str] = None) -> tuple[List[str], List[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dataset_manager` | `DatasetManager` |  | The catalog receiving the slugs. |
| `query_slugs` | `Sequence['ExtraQuerySlug']` |  | Validated slugs to add. |
| `request_session` | `Any` | `None` | When supplied, added slugs are recorded so a rebuilt catalog keeps them. |
| `agent_name` | `str` | `''` | Agent that owns the catalog. |
| `context` | `Optional[str]` | `None` | Dataset context of the catalog, ``None`` for the default one. |

Returns: `tuple[List[str], List[str]]` — A pair of the added and skipped dataset names, respectively.

## Alias `UserSession`

Re-exported from [`parrot.auth.permission.UserSession`](API-Reference-parrot.auth.permission).

## Alias `find_composite`

Re-exported from [`parrot.tools.dataset_manager.sources.composite.find_composite`](API-Reference-parrot.tools.dataset_manager.sources.composite).

## Alias `get_scope_resolver`

Re-exported from [`parrot.handlers.scope.get_scope_resolver`](API-Reference-parrot.handlers.scope).

## Alias `list_users_integrations`

Re-exported from [`parrot.auth.oauth2.persistence.list_users_integrations`](API-Reference-parrot.auth.oauth2.persistence).

## Alias `request_scoped_copy`

Re-exported from [`parrot.tools.dataset_manager.sources.request_scoped_copy`](API-Reference-parrot.tools.dataset_manager.sources).
