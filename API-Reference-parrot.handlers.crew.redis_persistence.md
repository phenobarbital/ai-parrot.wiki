# parrot.handlers.crew.redis_persistence

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/handlers/crew/redis_persistence.py)

Redis Persistence for AgentsCrew Definitions.

Provides async-based persistence layer for storing and retrieving
Crew definitions from Redis using JSON serialization.

## Alias `CrewDefinition`

Re-exported from [`parrot.handlers.crew.models.CrewDefinition`](API-Reference-parrot.handlers.crew.models).

## Class `CrewRedis`

Redis-based persistence for AgentsCrew definitions.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis_url` | `str` | `None` | Redis connection URL (default from config) |
| `key_prefix` | `str` | `'crew'` | Prefix for Redis keys (default: 'crew') |
| `db` | `int` | `2` | Redis database number (default: 2) |

### Method `CrewRedis.snapshot_crew`

Read both raw key states while preserving Redis and parse failures.

`snapshot_crew(name: str, tenant: Optional[str] = None) -> Optional[CrewRedisSnapshot]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Crew name to snapshot. |
| `tenant` | `Optional[str]` | `None` | Tenant identifier, defaulting to ``"global"``. |

Returns: `Optional[CrewRedisSnapshot]` — A complete source snapshot, or ``None`` when neither source key exists.

Raises:

- `ValueError` — If global namespaced and legacy sources disagree.

### Method `CrewRedis.delete_snapshot`

Atomically remove unchanged snapshot sources and owned index entries.

`delete_snapshot(snapshot: CrewRedisSnapshot) -> CrewRedisCleanupResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `snapshot` | `CrewRedisSnapshot` |  | Exact Redis state captured by :meth:`snapshot_crew`. |

Returns: `CrewRedisCleanupResult` — The outcome of the conditional cleanup.

Raises:

- `RuntimeError` — If the configured client targets Redis Cluster.

### Method `CrewRedis.list_all_crews_strict`

List all crew identities while propagating every Redis failure.

`list_all_crews_strict() -> List[Dict[str, str]]`

Returns: `List[Dict[str, str]]` — Tenant/name entries from namespaced and legacy inventory sets.

### Method `CrewRedis.save_crew`

Save crew definition to Redis.

Stores the crew definition with key format 'crew:{name}'.
Also maintains a set of all crew names and a crew_id to name mapping.

`save_crew(crew: CrewDefinition) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `crew` | `CrewDefinition` |  | CrewDefinition instance to save |

Returns: `bool` — True if saved successfully, False otherwise

### Method `CrewRedis.load_crew`

Load crew definition from Redis by name.

`load_crew(name: str, tenant: Optional[str] = None) -> Optional[CrewDefinition]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Name of the crew to load |
| `tenant` | `Optional[str]` | `None` | Tenant identifier |

Returns: `Optional[CrewDefinition]` — CrewDefinition instance if found, None otherwise

### Method `CrewRedis.load_crew_by_id`

Load crew definition from Redis by crew_id.

`load_crew_by_id(crew_id: str, tenant: Optional[str] = None) -> Optional[CrewDefinition]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `crew_id` | `str` |  | UUID of the crew to load |
| `tenant` | `Optional[str]` | `None` | Tenant identifier |

Returns: `Optional[CrewDefinition]` — CrewDefinition instance if found, None otherwise

### Method `CrewRedis.delete_crew`

Delete crew definition from Redis.

`delete_crew(name: str, tenant: Optional[str] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Name of the crew to delete |
| `tenant` | `Optional[str]` | `None` | Tenant identifier |

Returns: `bool` — True if deleted successfully, False otherwise

### Method `CrewRedis.list_crews`

List all crew names in Redis.

`list_crews(tenant: Optional[str] = None) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `Optional[str]` | `None` | Tenant identifier |

Returns: `List[str]` — List of crew names

### Method `CrewRedis.list_all_crews`

List all crew names across tenants.

`list_all_crews() -> List[Dict[str, str]]`

Returns: `List[Dict[str, str]]` — List of dictionaries with tenant and name.

### Method `CrewRedis.crew_exists`

Check if a crew exists in Redis.

`crew_exists(name: str, tenant: Optional[str] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Name of the crew |
| `tenant` | `Optional[str]` | `None` | Tenant identifier |

Returns: `bool` — True if crew exists, False otherwise

### Method `CrewRedis.get_all_crews`

Get all crew definitions from Redis.

`get_all_crews(tenant: Optional[str] = None) -> List[CrewDefinition]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `Optional[str]` | `None` | Tenant identifier (optional). If None, returns crews across tenants. |

Returns: `List[CrewDefinition]` — List of CrewDefinition instances

### Method `CrewRedis.get_crew_metadata`

Get crew metadata without loading the full definition.

`get_crew_metadata(name: str, tenant: Optional[str] = None) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Name of the crew |
| `tenant` | `Optional[str]` | `None` | Tenant identifier |

Returns: `Optional[Dict[str, Any]]` — Dictionary with crew metadata (name, crew_id, description, etc.)

### Method `CrewRedis.update_crew_metadata`

Update crew metadata without modifying agents or configuration.

`update_crew_metadata(name: str, metadata: Dict[str, Any], tenant: Optional[str] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Name of the crew |
| `metadata` | `Dict[str, Any]` |  | Metadata dictionary to update |
| `tenant` | `Optional[str]` | `None` | Tenant identifier |

Returns: `bool` — True if updated successfully, False otherwise

### Method `CrewRedis.ping`

Test Redis connection.

`ping() -> bool`

Returns: `bool` — True if connection is healthy, False otherwise

### Method `CrewRedis.close`

Close the Redis connection.

`close()`

### Method `CrewRedis.clear_all_crews`

Delete all crews from Redis (use with caution).

`clear_all_crews() -> int`

Returns: `int` — Number of crews deleted

## Class `CrewRedisCleanupResult`

Outcome of an atomic source cleanup attempt.

## Class `CrewRedisSnapshot`

Exact source states and parsed definition captured for one tenant/name.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str` |  |  |
| `name` | `str` |  |  |
| `namespaced_raw` | `str \| None` |  |  |
| `legacy_raw` | `str \| None` |  |  |
| `definition` | `CrewDefinition` |  |  |
| `mapping_ids` | `list[str]` |  |  |

## Alias `crew_definition_from_dict`

Re-exported from [`parrot.handlers.crew.definition_codec.crew_definition_from_dict`](API-Reference-parrot.handlers.crew.definition_codec).

## Alias `strip_unknown_keys`

Re-exported from [`parrot.handlers.crew.definition_codec.strip_unknown_keys`](API-Reference-parrot.handlers.crew.definition_codec).

## Function `test_crew_redis`

Test the CrewRedis persistence layer.

`test_crew_redis()`
