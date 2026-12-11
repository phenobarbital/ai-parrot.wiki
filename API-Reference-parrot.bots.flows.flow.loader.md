# parrot.bots.flows.flow.loader

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/bots/flows/flow/loader.py)

FlowLoader — Load, save, and materialize FlowDefinition instances.

Handles persistence (file I/O, Redis) and materialization (JSON → runnable
AgentsFlow). Combines FlowDefinition, CELPredicateEvaluator, ACTION_REGISTRY,
and AgentsFlow into a cohesive API.

Example::

    >>> definition = FlowLoader.load_from_file("my_flow.json")
    >>> flow = FlowLoader.to_agents_flow(definition, extra_agents={"worker": my_agent})
    >>> result = await flow.run_flow("Hello")

## Alias `CELPredicateEvaluator`

Re-exported from [`parrot.bots.flows.flow.cel_evaluator.CELPredicateEvaluator`](API-Reference-parrot.bots.flows.flow.cel_evaluator).

## Alias `FlowDefinition`

Re-exported from [`parrot.bots.flows.flow.definition.FlowDefinition`](API-Reference-parrot.bots.flows.flow.definition).

## Class `FlowLoader`

Load, save, and materialize FlowDefinition instances.

### Method `FlowLoader.from_dict`

Parse a dict into a validated FlowDefinition.

`from_dict(data: Dict[str, Any]) -> FlowDefinition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `FlowDefinition`

### Method `FlowLoader.from_json`

Parse a JSON string into a validated FlowDefinition.

`from_json(json_str: str) -> FlowDefinition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `json_str` | `str` |  |  |

Returns: `FlowDefinition`

### Method `FlowLoader.load_from_file`

Load from file path or AGENTS_DIR/flows/{name}.json.

`load_from_file(path: Union[str, Path]) -> FlowDefinition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Union[str, Path]` |  |  |

Returns: `FlowDefinition`

### Method `FlowLoader.save_to_file`

Persist FlowDefinition as JSON with optional timestamp update.

`save_to_file(definition: FlowDefinition, path: Union[str, Path], *, indent: int = 2, update_timestamp: bool = True) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definition` | `FlowDefinition` |  |  |
| `path` | `Union[str, Path]` |  |  |
| `indent` | `int` | `2` |  |
| `update_timestamp` | `bool` | `True` |  |

### Method `FlowLoader.load_from_redis`

Load a FlowDefinition from Redis.

`load_from_redis(redis: Any, flow_name: str) -> FlowDefinition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis` | `Any` |  | An async Redis client (redis.asyncio.Redis). |
| `flow_name` | `str` |  | Name of the flow (used as key suffix). |

Returns: `FlowDefinition`

Raises:

- `KeyError` — If flow not found in Redis.

### Method `FlowLoader.save_to_redis`

Save a FlowDefinition to Redis.

`save_to_redis(redis: Any, definition: FlowDefinition, *, ttl: Optional[int] = None, update_timestamp: bool = True) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis` | `Any` |  | An async Redis client (redis.asyncio.Redis). |
| `definition` | `FlowDefinition` |  | The flow definition to persist. |
| `ttl` | `Optional[int]` | `None` | Optional time-to-live in seconds. |
| `update_timestamp` | `bool` | `True` | Whether to set updated_at to now. |

### Method `FlowLoader.list_flows_in_redis`

List all flow names stored in Redis.

Scans for keys matching the ``parrot:flow:*`` pattern and returns
the flow names (key suffix after the prefix).

`list_flows_in_redis(redis: Any) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis` | `Any` |  |  |

Returns: `List[str]`

### Method `FlowLoader.delete_from_redis`

Delete a flow from Redis.

`delete_from_redis(redis: Any, flow_name: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis` | `Any` |  |  |
| `flow_name` | `str` |  |  |

### Method `FlowLoader.to_agents_flow`

Materialize a FlowDefinition into a runnable AgentsFlow.

Migrated from legacy API (FEAT-196 TASK-1314) to use the new
``AgentsFlow.add_node()`` API and ``parrot.bots.flows.core`` node
primitives (``StartNode``, ``EndNode``, ``AgentNode``).

`to_agents_flow(definition: FlowDefinition, agent_registry: Optional[Any] = None, extra_agents: Optional[Dict[str, Any]] = None) -> 'AgentsFlow'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definition` | `FlowDefinition` |  | Parsed flow definition. |
| `agent_registry` | `Optional[Any]` | `None` | Optional registry mapping names → agent instances. Supports dict-like access (``registry[name]`` or ``registry.get(name)``). |
| `extra_agents` | `Optional[Dict[str, Any]]` | `None` | Dict of name → agent instance overrides. Takes priority over agent_registry. |

Returns: `'AgentsFlow'` — A fully wired AgentsFlow ready for ``run_flow()``.

Raises:

- `LookupError` — If an agent_ref cannot be resolved.
- `ValueError` — If an invalid CEL predicate is provided, if a node
type is unknown, or if the definition contains a ``tool``
node (which needs live dependencies this loader cannot
inject — use ``AgentsFlow.from_definition`` with a
``node_factories`` entry instead).

## Attribute `REDIS_KEY_PREFIX`

## Alias `create_action`

Re-exported from [`parrot.bots.flows.flow.actions.create_action`](API-Reference-parrot.bots.flows.flow.actions).

## Attribute `logger`
