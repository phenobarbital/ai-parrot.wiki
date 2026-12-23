# navrules.registry

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/navrules/src/navrules/registry.py)

Registry of computed-value functions addressable by string path.

Port of nav-rewards ``AchievementRegistry`` with the ``register()`` bug fixed
(the original wrote to a ``self._functions`` attribute that was never
initialized) and an optional import-path allowlist for safety.

## Class `FunctionRegistry`

Dynamically loads and caches async functions from string paths.

Registered/loaded functions must be ``async`` and accept at least
``(subject, env, conn, **kwargs)``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `allowed_prefixes` | `tuple[str, ...]` | `()` | If non-empty, only function paths starting with one of these prefixes may be imported (defense against arbitrary imports from untrusted rule definitions). |

### Method `FunctionRegistry.register`

Register a computed-value function under an explicit name.

`register(name: str, func: Callable) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `func` | `Callable` |  |  |

### Method `FunctionRegistry.load_function`

Load a function from a dotted path, caching the result.

Returns None (and logs) when the path cannot be resolved.

`load_function(function_path: str) -> Optional[Callable]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `function_path` | `str` |  |  |

Returns: `Optional[Callable]`

### Method `FunctionRegistry.get_function`

Get a function by path or registered name, loading if necessary.

`get_function(function_path: str) -> Optional[Callable]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `function_path` | `str` |  |  |

Returns: `Optional[Callable]`

### Method `FunctionRegistry.clear_cache`

Clear the loaded-function cache (registered names persist).

`clear_cache() -> None`

### Method `FunctionRegistry.list_functions`

List all cached function paths/names.

`list_functions() -> list[str]`

Returns: `list[str]`

## Attribute `default_registry`

## Function `register_function`

Decorator: register an async function in the default registry.

`register_function(name: str) -> Callable`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `Callable`
