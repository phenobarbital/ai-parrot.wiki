# parrot.a2a.mesh

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/a2a/mesh.py)

A2A Mesh Discovery - Centralized service for discovering remote A2A agents.

This module provides a centralized discovery service for remote A2A agents,
similar to how MCPServerConfig lists available MCP servers. It enables:
- Registration of remote A2A agents by URL
- Health checking with configurable intervals
- Agent lookup by name, skill, or tag
- Configuration from YAML files with environment variable substitution
- Event callbacks for agent status changes

## Alias `A2AClient`

Re-exported from [`parrot.a2a.client.A2AClient`](API-Reference-parrot.a2a.client).

## Class `A2AEndpoint`

Configuration for an A2A endpoint before discovery.

Represents a known endpoint that can be registered with the mesh.
The actual AgentCard is fetched during discovery.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |
| `name` | `Optional[str]` | `None` |  |
| `auth_token` | `Optional[str]` | `None` |  |
| `api_key` | `Optional[str]` | `None` |  |
| `headers` | `Optional[Dict[str, str]]` | `None` |  |
| `tags` | `Set[str]` | `set()` |  |
| `timeout` | `float` | `30.0` |  |
| `health_check_strategy` | `HealthCheckStrategy` | `HealthCheckStrategy.DISCOVERY` |  |
| `health_check_endpoint` | `Optional[str]` | `None` |  |
| `enabled` | `bool` | `True` |  |
| `priority` | `int` | `0` |  |
| `metadata` | `Dict[str, Any]` | `dict()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  | Base URL of the A2A agent |
| `name` | `Optional[str]` | `None` | Optional name hint (actual name comes from AgentCard) |
| `auth_token` | `Optional[str]` | `None` | Bearer token for authentication |
| `api_key` | `Optional[str]` | `None` | API key for X-API-Key header |
| `headers` | `Optional[Dict[str, str]]` | `None` | Additional HTTP headers |
| `tags` | `Set[str]` | `field(default_factory=set)` | Local tags for categorization (merged with agent's tags) |
| `timeout` | `float` | `30.0` | Request timeout for this endpoint |
| `health_check_strategy` | `HealthCheckStrategy` | `HealthCheckStrategy.DISCOVERY` | How to check health for this endpoint |
| `health_check_endpoint` | `Optional[str]` | `None` | Custom health check endpoint (if strategy is CUSTOM) |
| `enabled` | `bool` | `True` | Whether this endpoint is enabled |
| `priority` | `int` | `0` | Priority for load balancing (higher = preferred) |
| `metadata` | `Dict[str, Any]` | `field(default_factory=dict)` | Additional metadata |

## Class `A2AMeshDiscovery`

Centralized discovery service for remote A2A agents.

Provides a registry of remote A2A agents with automatic health checking,
multiple lookup methods, and event notifications.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `health_check_interval` | `float` | `30.0` | Seconds between health checks for healthy agents |
| `health_check_timeout` | `float` | `10.0` | Timeout for health check requests |
| `auto_discover_on_start` | `bool` | `True` | If True, discover all endpoints on start() |
| `max_concurrent_health_checks` | `int` | `10` | Max concurrent health check requests |
| `retry_unhealthy_interval` | `float` | `60.0` | Seconds between retries for unhealthy agents |
| `remove_after_failures` | `int` | `0` | Remove agent after N consecutive failures (0 = never) |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `stats` | `DiscoveryStats` | Get current discovery statistics. |

### Method `A2AMeshDiscovery.from_config`

Create mesh from YAML configuration file.

The YAML file supports environment variable substitution using ${VAR_NAME}.

`from_config(config_path: Union[str, Path], **kwargs) -> 'A2AMeshDiscovery'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config_path` | `Union[str, Path]` |  | Path to YAML configuration file |
| `**kwargs` |  | `{}` | Override settings from config |

Returns: `'A2AMeshDiscovery'` — Configured A2AMeshDiscovery instance

Raises:

- `FileNotFoundError` — If config file doesn't exist
- `ValueError` — If config format is invalid

### Method `A2AMeshDiscovery.start`

Start the mesh discovery service.

This will:
1. Initialize the concurrency semaphore
2. Discover all configured endpoints (if auto_discover_on_start is True)
3. Start the background health check loop

`start() -> None`

### Method `A2AMeshDiscovery.stop`

Stop the mesh discovery service.

Cancels the health check loop and cleans up resources.

`stop() -> None`

### Method `A2AMeshDiscovery.add_endpoint`

Add an endpoint configuration for later discovery.

The endpoint won't be discovered until start() is called or
register() is called explicitly.

`add_endpoint(url: str, *, name: Optional[str] = None, auth_token: Optional[str] = None, api_key: Optional[str] = None, headers: Optional[Dict[str, str]] = None, tags: Optional[Union[Set[str], List[str]]] = None, timeout: float = 30.0, health_check_strategy: Union[HealthCheckStrategy, str] = HealthCheckStrategy.DISCOVERY, health_check_endpoint: Optional[str] = None, enabled: bool = True, priority: int = 0, metadata: Optional[Dict[str, Any]] = None) -> 'A2AMeshDiscovery'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  | Base URL of the A2A agent |
| `name` | `Optional[str]` | `None` | Optional name hint |
| `auth_token` | `Optional[str]` | `None` | Bearer token for authentication |
| `api_key` | `Optional[str]` | `None` | API key for X-API-Key header |
| `headers` | `Optional[Dict[str, str]]` | `None` | Additional HTTP headers |
| `tags` | `Optional[Union[Set[str], List[str]]]` | `None` | Tags for categorization |
| `timeout` | `float` | `30.0` | Request timeout |
| `health_check_strategy` | `Union[HealthCheckStrategy, str]` | `HealthCheckStrategy.DISCOVERY` | Strategy for health checks |
| `health_check_endpoint` | `Optional[str]` | `None` | Custom health check endpoint |
| `enabled` | `bool` | `True` | Whether endpoint is enabled |
| `priority` | `int` | `0` | Priority for load balancing |
| `metadata` | `Optional[Dict[str, Any]]` | `None` | Additional metadata |

Returns: `'A2AMeshDiscovery'` — Self for method chaining

### Method `A2AMeshDiscovery.remove_endpoint`

Remove an endpoint configuration.

Also removes the discovered agent if present.

`remove_endpoint(url: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  | URL of the endpoint to remove |

Returns: `bool` — True if endpoint was removed, False if not found

### Method `A2AMeshDiscovery.get_endpoint`

Get endpoint configuration by URL.

`get_endpoint(url: str) -> Optional[A2AEndpoint]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |

Returns: `Optional[A2AEndpoint]`

### Method `A2AMeshDiscovery.list_endpoints`

List all configured endpoints.

`list_endpoints() -> List[A2AEndpoint]`

Returns: `List[A2AEndpoint]`

### Method `A2AMeshDiscovery.register`

Register and discover an agent immediately.

Connects to the agent, fetches its AgentCard, and adds it to the registry.
This method both configures the endpoint and performs discovery.

`register(url: str, *, auth_token: Optional[str] = None, api_key: Optional[str] = None, headers: Optional[Dict[str, str]] = None, tags: Optional[Union[Set[str], List[str]]] = None, timeout: float = 30.0, **kwargs) -> RegisteredAgent`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  | Base URL of the A2A agent |
| `auth_token` | `Optional[str]` | `None` | Bearer token for authentication |
| `api_key` | `Optional[str]` | `None` | API key for X-API-Key header |
| `headers` | `Optional[Dict[str, str]]` | `None` | Additional HTTP headers |
| `tags` | `Optional[Union[Set[str], List[str]]]` | `None` | Additional tags to merge with agent's tags |
| `timeout` | `float` | `30.0` | Request timeout |
| `**kwargs` |  | `{}` | Additional endpoint configuration |

Returns: `RegisteredAgent` — RegisteredAgent with discovered card

Raises:

- `ConnectionError` — If agent is unreachable
- `ValueError` — If agent card is invalid

### Method `A2AMeshDiscovery.unregister`

Unregister an agent by name.

Removes the agent from the registry but keeps the endpoint configuration.

`unregister(name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Name of the agent to unregister |

Returns: `bool` — True if agent was unregistered, False if not found

### Method `A2AMeshDiscovery.get`

Get a registered agent by name.

`get(name: str) -> Optional[RegisteredAgent]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Exact name of the agent |

Returns: `Optional[RegisteredAgent]` — RegisteredAgent if found, None otherwise

### Method `A2AMeshDiscovery.get_by_url`

Get a registered agent by URL.

`get_by_url(url: str) -> Optional[RegisteredAgent]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  | URL of the agent |

Returns: `Optional[RegisteredAgent]` — RegisteredAgent if found, None otherwise

### Method `A2AMeshDiscovery.get_by_skill`

Find agents that have a specific skill.

Searches by skill ID and optionally by skill name.

`get_by_skill(skill_id: str, *, include_unhealthy: bool = False, match_name: bool = True) -> List[RegisteredAgent]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skill_id` | `str` |  | Skill ID or name to search for |
| `include_unhealthy` | `bool` | `False` | If True, include unhealthy agents |
| `match_name` | `bool` | `True` | If True, also match against skill name |

Returns: `List[RegisteredAgent]` — List of matching RegisteredAgent instances

### Method `A2AMeshDiscovery.get_by_tag`

Find agents that have a specific tag.

Searches agent-level tags and optionally skill-level tags.

`get_by_tag(tag: str, *, include_unhealthy: bool = False, check_skill_tags: bool = True) -> List[RegisteredAgent]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tag` | `str` |  | Tag to search for (case-insensitive) |
| `include_unhealthy` | `bool` | `False` | If True, include unhealthy agents |
| `check_skill_tags` | `bool` | `True` | If True, also check tags on individual skills |

Returns: `List[RegisteredAgent]` — List of matching RegisteredAgent instances

### Method `A2AMeshDiscovery.search`

Full-text search across agent metadata.

Searches agent name, description, skill names, and skill descriptions.

`search(query: str, *, include_unhealthy: bool = False, search_fields: Optional[List[str]] = None) -> List[RegisteredAgent]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Search query (case-insensitive) |
| `include_unhealthy` | `bool` | `False` | If True, include unhealthy agents |
| `search_fields` | `Optional[List[str]]` | `None` | Fields to search (default: name, description, skills) |

Returns: `List[RegisteredAgent]` — List of matching RegisteredAgent instances

### Method `A2AMeshDiscovery.list_healthy`

Get all healthy agents.

`list_healthy() -> List[RegisteredAgent]`

Returns: `List[RegisteredAgent]` — List of healthy RegisteredAgent instances

### Method `A2AMeshDiscovery.list_unhealthy`

Get all unhealthy agents.

`list_unhealthy() -> List[RegisteredAgent]`

Returns: `List[RegisteredAgent]` — List of unhealthy RegisteredAgent instances

### Method `A2AMeshDiscovery.list_all`

Get all registered agents regardless of health status.

`list_all() -> List[RegisteredAgent]`

Returns: `List[RegisteredAgent]` — List of all RegisteredAgent instances

### Method `A2AMeshDiscovery.list_by_priority`

Get agents sorted by priority.

Priority comes from the endpoint configuration.

`list_by_priority(descending: bool = True) -> List[RegisteredAgent]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `descending` | `bool` | `True` | If True, highest priority first |

Returns: `List[RegisteredAgent]` — List of RegisteredAgent instances sorted by priority

### Method `A2AMeshDiscovery.check_health_now`

Trigger immediate health check.

`check_health_now(name: Optional[str] = None) -> Dict[str, bool]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `Optional[str]` | `None` | If provided, only check this agent. Otherwise check all. |

Returns: `Dict[str, bool]` — Dict mapping agent name to health status

### Method `A2AMeshDiscovery.on_agent_healthy`

Register callback for when an agent becomes healthy.

`on_agent_healthy(callback: AgentEventCallback) -> 'A2AMeshDiscovery'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `callback` | `AgentEventCallback` |  | Async callback(agent, event_type) |

Returns: `'A2AMeshDiscovery'` — Self for method chaining

### Method `A2AMeshDiscovery.on_agent_unhealthy`

Register callback for when an agent becomes unhealthy.

`on_agent_unhealthy(callback: AgentEventCallback) -> 'A2AMeshDiscovery'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `callback` | `AgentEventCallback` |  | Async callback(agent, event_type) |

Returns: `'A2AMeshDiscovery'` — Self for method chaining

### Method `A2AMeshDiscovery.on_agent_registered`

Register callback for when a new agent is registered.

`on_agent_registered(callback: AgentEventCallback) -> 'A2AMeshDiscovery'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `callback` | `AgentEventCallback` |  | Async callback(agent, event_type) |

Returns: `'A2AMeshDiscovery'` — Self for method chaining

### Method `A2AMeshDiscovery.on_agent_removed`

Register callback for when an agent is removed.

`on_agent_removed(callback: AgentEventCallback) -> 'A2AMeshDiscovery'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `callback` | `AgentEventCallback` |  | Async callback(agent, event_type) |

Returns: `'A2AMeshDiscovery'` — Self for method chaining

### Method `A2AMeshDiscovery.get_info`

Get detailed information about the mesh state.

`get_info() -> Dict[str, Any]`

Returns: `Dict[str, Any]` — Dictionary with mesh status information

## Attribute `AgentEventCallback`

## Class `AgentStatus`

Status of an agent in the mesh.

## Class `DiscoveryStats`

Statistics about mesh discovery operations.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `total_registered` | `int` | `0` |  |
| `total_healthy` | `int` | `0` |  |
| `total_unhealthy` | `int` | `0` |  |
| `last_health_check` | `Optional[datetime]` | `None` |  |
| `health_checks_performed` | `int` | `0` |  |
| `discovery_errors` | `int` | `0` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `total_registered` | `int` | `0` |  |
| `total_healthy` | `int` | `0` |  |
| `total_unhealthy` | `int` | `0` |  |
| `last_health_check` | `Optional[datetime]` | `None` |  |
| `health_checks_performed` | `int` | `0` |  |
| `discovery_errors` | `int` | `0` |  |

### Method `DiscoveryStats.to_dict`

Convert stats to dictionary.

`to_dict() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

## Class `HealthCheckStrategy`

Strategy for health checking agents.

## Alias `RegisteredAgent`

Re-exported from [`parrot.a2a.models.RegisteredAgent`](API-Reference-parrot.a2a.models).
