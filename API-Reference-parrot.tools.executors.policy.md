# parrot.tools.executors.policy

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/tools/executors/policy.py)

Agent-level execution policy: declarative tool → executor routing.

Instead of wiring an ``executor=`` kwarg into every tool constructor,
an :class:`ExecutionPolicy` lets an agent (or a bot config file)
declare *which* tools/toolkits run remotely and *through which*
executor::

    agent = Agent(
        tools=[PythonREPLTool(), weather_toolkit],
        execution_policy={
            "rules": {
                "python_repl": {"name": "docker",
                                "options": {"network_mode": "none"}},
                "WeatherToolkit": "local",
                "shell_*": {"name": "docker",
                            "options": {"mode": "ephemeral"}},
            }
        },
    )

Rule keys match, in precedence order:

1. Exact tool name (``"python_repl"``).
2. Exact toolkit class name or ``tool_prefix`` (``"WeatherToolkit"``) —
   applies to every tool the toolkit generates.
3. ``fnmatch`` wildcard against the tool name (``"shell_*"``), in rule
   declaration order.
4. Wildcard against the toolkit class name / prefix.
5. The catch-all ``"*"`` rule, when present.

Rule values are :class:`ExecutorSpec`s — a registry name plus
constructor options — or, for code-only use, a live
:class:`AbstractToolExecutor` instance. Specs are instantiated at most
once per rule, so every tool sharing a rule shares one executor (one
warm container, not N).

The policy never overrides a tool that already carries an explicit
``executor=`` from its constructor.

## Alias `AbstractToolExecutor`

Re-exported from [`parrot.tools.executors.abstract.AbstractToolExecutor`](API-Reference-parrot.tools.executors.abstract).

## Attribute `EXECUTOR_REGISTRY`

Type: `Dict[str, str]`

## Class `ExecutionPolicy`

Declarative mapping of tool/toolkit names to executors.

See the module docstring for rule syntax and precedence. Apply with
:meth:`apply_to_tool` (done automatically by ``ToolManager`` at
registration time) and release pooled resources with :meth:`close`
when the owning bot shuts down.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `rules` | `Dict[str, ExecutorSpec]` |  |  |

### Method `ExecutionPolicy.match`

Return the ``(rule_key, spec)`` that governs *tool*, if any.

`match(tool: Any) -> Optional[Tuple[str, ExecutorSpec]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool` | `Any` |  |  |

Returns: `Optional[Tuple[str, ExecutorSpec]]`

### Method `ExecutionPolicy.resolve`

Return the executor for *tool*, instantiating (and caching)
the matched spec on first use so all tools sharing a rule share
one executor instance.

`resolve(tool: Any) -> Optional[AbstractToolExecutor]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool` | `Any` |  |  |

Returns: `Optional[AbstractToolExecutor]`

### Method `ExecutionPolicy.apply_to_tool`

Assign an executor to *tool* if a rule matches.

Explicit per-tool configuration always wins: a tool whose
constructor already received ``executor=`` is left untouched.

`apply_to_tool(tool: Any) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool` | `Any` |  |  |

Returns: `bool` — True when the policy attached an executor to the tool.

### Method `ExecutionPolicy.close`

Close every executor this policy instantiated.

Idempotent. Executors passed in as live ``instance`` values are
NOT closed — their lifecycle belongs to whoever created them.

`close() -> None`

## Class `ExecutorSpec`

One executor target: a registry name + constructor options.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `''` | Key in :data:`EXECUTOR_REGISTRY` (``"local"``, ``"docker"``, ``"k8s"``, ``"qworker"``). |
| `options` | `Dict[str, Any]` |  | Constructor kwargs for the executor class. |
| `remote_timeout_seconds` | `Optional[int]` | `None` | When set, overrides the matched tool's ``remote_timeout_seconds``. |
| `webhook_callback_url` | `Optional[str]` | `None` | When set, overrides the matched tool's ``webhook_callback_url``. |
| `instance` | `Optional[AbstractToolExecutor]` | `None` | A pre-built executor (code-only shorthand). When set, ``name``/``options`` are ignored and the instance is used as-is; its lifecycle belongs to whoever created it. |

## Function `build_executor`

Instantiate an executor from *spec* using :data:`EXECUTOR_REGISTRY`.

`build_executor(spec: 'ExecutorSpec | str') -> AbstractToolExecutor`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `'ExecutorSpec \| str'` |  |  |

Returns: `AbstractToolExecutor`

Raises:

- `KeyError` — Unknown executor name.
- `NotImplementedError` — Reserved-but-unimplemented name
(``"docker-sandbox"``).

## Attribute `logger`
