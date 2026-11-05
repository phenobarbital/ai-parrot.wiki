# parrot.integrations.agentd.config

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-integrations/src/parrot/integrations/agentd/config.py)

Agent Service configuration — YAML config + agent target resolution.

Implements the daemon-side configuration surface described in
``sdd/specs/agent-cli-daemon.spec.md`` §2 ("Data Models") and Module 2:
Pydantic v2 models for ``AgentServiceConfig`` (loadable from YAML or built
directly from a Python-path target for CLI use), the default Unix-domain-
socket path computation, and ``resolve_agent()`` — turning a
``module:attr`` target into a live, configured agent instance.

## Class `AgentServiceConfig`

Full configuration for one `AgentDaemon` instance.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Service name — becomes the socket filename, unit name, and log identity. Must be non-empty and contain no path separators. |
| `agent` | `AgentTargetConfig` |  | The agent target to load. |
| `socket` | `Path \| None` | `None` | Explicit UDS path. `None` means `default_socket_path(name)` is used at daemon start time. |
| `scheduler` | `SchedulerConfig` |  | Headless scheduler bootstrap options. |
| `exposed_methods` | `list[str]` |  | Allowlist of agent method names exposed via the `agent.invoke` RPC method; when non-empty it is also a hard requirement for the MCP `invoke_method` tool to be registered at all. Empty means every public method (sync or async; the handler awaits the result when it is awaitable) is exposed over RPC, still subject to the underscore-prefix rejection. |
| `expose_as_tools` | `list[str] \| None` | `None` | Which allowlisted methods also become LLM tools, so the agent can call them mid-conversation instead of only answering RPC. `None` (the default) derives a tool for every name in `exposed_methods`; an explicit list narrows it (use it to keep slow or destructive methods RPC-only); `[]` disables derivation entirely. A tool the agent already registers itself always wins over a derived one. Composes with FEAT-434: the derived tools land in the agent's `ToolManager`, so a `claude-agent` LLM reaches them through the bridge as `mcp__parrot__<method>` like any other registered tool. |
| `log_level` | `str` | `'INFO'` | Logging level name (e.g. `"INFO"`, `"DEBUG"`). |
| `max_line_bytes` | `int` | `_DEFAULT_MAX_LINE_BYTES` | NDJSON line-size limit for the UDS server. |
| `shutdown_grace` | `float` | `30.0` | Seconds to wait for graceful shutdown before the daemon forces an exit. |

### Method `AgentServiceConfig.from_yaml`

Load an `AgentServiceConfig` from a YAML file.

String values support environment-variable expansion:

- ``${VAR}`` — replaced by ``os.environ["VAR"]``; left as-is
  when unset (Pydantic validation will surface the error).
- ``${VAR:-default}`` — replaced by the env value, falling back
  to *default* when unset.
- Partial interpolation: ``"https://${HOST}:${PORT}/api"``
- Bare-name shorthand: a value like ``OBSIDIAN_VAULT_PATH``
  (all-caps, no ``${}``) is replaced when a matching env var
  exists.

`from_yaml(path: str | Path) -> AgentServiceConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str \| Path` |  | Path to the YAML config file. |

Returns: `AgentServiceConfig` — The parsed and validated config.

### Method `AgentServiceConfig.from_target`

Build a config directly from a `module:attr` target (no YAML).

`from_target(target: str, name: str, **overrides: Any) -> AgentServiceConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `str` |  | `"module.path:attr"` agent target. |
| `name` | `str` |  | Service name. |
| `**overrides` | `Any` | `{}` | Any other `AgentServiceConfig` fields to override (e.g. `socket=...`, `log_level=...`). |

Returns: `AgentServiceConfig` — The constructed config.

## Class `AgentTargetConfig`

Identifies the agent to load via a Python path.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `str` |  | `"module.path:attr"` — a class, an already-constructed instance, or a sync/async factory callable. |
| `kwargs` | `dict[str, Any]` |  | Keyword arguments passed when `target` resolves to a class or a factory callable. |

## Class `AgentTargetError`

Raised when an `AgentTargetConfig.target` cannot be resolved.

## Class `SchedulerConfig`

Headless scheduler bootstrap options for the daemon.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` | `True` | Whether to boot `AgentSchedulerManager` at all. The daemon's single agent is registered as a scheduler target of kind ``agent`` under the service name. |
| `dsn` | `str \| None` | `None` | Postgres DSN for schedule persistence. `None` means no Postgres pool is created (decorator-registered schedules only). |
| `redis` | `bool` | `False` | Whether to attach a Redis-backed jobstore. |

## Class `ServiceIdentityConfig`

Fallback caller identity for UDS connections whose peer credentials
cannot be resolved (FEAT-434 — Claude Agent Tool Bridge, spec §3 Module 4).

Provisioning (environment variables):
    ``AGENTD_SERVICE_IDENTITY_DISPLAY_NAME`` — human-readable label
        (default ``"parrot agent server"``).
    ``AGENTD_SERVICE_IDENTITY_USER_ID``      — principal id used for
        confirmation-window keying and PBAC (default ``"1001"``).
    ``AGENTD_SERVICE_IDENTITY_TENANT_ID``    — tenant/org id (default
        ``"default"``).
    ``AGENTD_SERVICE_IDENTITY_ROLES``        — optional comma-separated
        role claims (default: none).
    ``AGENTD_LOGIN_FILE_LOOKUP``             — ``0``/``false`` disables the
        peer login-file step (FEAT-774).
    ``AGENTD_LOGIN_FILE_SERVER_URL``         — the only Navigator server a
        peer login file may name; the step is off while unset.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `display_name` | `str` | `'parrot agent server'` | Human-readable label for logs/audit trails. |
| `user_id` | `str` | `'1001'` | Principal identifier for the resolved `PermissionContext`. |
| `tenant_id` | `str` | `'default'` | Tenant/org identifier. |
| `roles` | `frozenset[str]` |  | Role claims for policy evaluation. |
| `login_file_lookup` | `bool` | `True` |  |
| `login_file_server_url` | `Optional[str]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `login_file_enabled` | `bool` | Whether the login-file step runs: enabled AND a trusted server is configured. |
| `window_seconds` | `int` | Always `0` — this identity never holds a confirmation window.  Decoupled from `ConfirmationConfig.window_seconds` on purpose: a deployment may raise the guard's *default* window for regular callers, but that must never apply to the shared service identity. |

### Method `ServiceIdentityConfig.from_env`

Build the service identity from environment config, with defaults.

`from_env() -> ServiceIdentityConfig`

Returns: `ServiceIdentityConfig` — class:`ServiceIdentityConfig`. Always succeeds — every field has a default, so a deployment need not provision anything to get a usable (if generic) fallback identity.

### Method `ServiceIdentityConfig.to_permission_context`

Resolve this identity into a `PermissionContext`.

The returned context's `extra["window_seconds"]` is always `0`,
regardless of any deployment-configured `ConfirmationConfig`
default — the anchor downstream HITL wiring (bridged confirming
tools) must consult to pin this identity's confirmation window.

`to_permission_context(channel: str = 'agentd') -> PermissionContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` | `'agentd'` | Originating channel propagated to the context. |

Returns: `PermissionContext` — A `PermissionContext` wrapping a `UserSession` for this identity.

## Function `default_socket_path`

Compute the default Unix-domain-socket path for a service name.

Uses `$XDG_RUNTIME_DIR/parrot/<name>.sock`, falling back to
`/tmp/parrot-<uid>/<name>.sock` when `XDG_RUNTIME_DIR` is unset.

`default_socket_path(name: str) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Service name. |

Returns: `Path` — The socket path. The parent directory is NOT created by this function — callers are responsible for `mkdir(mode=0o700)`.

## Function `expand_env_vars`

Recursively expand environment variables in a parsed YAML tree.

Walks dicts, lists, and string leaves.  Non-string scalars (int, float,
bool, None) are returned unchanged.

`expand_env_vars(obj: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `obj` | `Any` |  | The parsed YAML data (typically a ``dict``). |

Returns: `Any` — A new structure with environment variables expanded.

## Function `resolve_agent`

Resolve an `AgentTargetConfig` into a live, configured agent instance.

`cfg.target` is imported as `module.path:attr`:

- A class → instantiated with `cfg.kwargs`.
- A callable (factory) → called with `cfg.kwargs`; the result is
  awaited when it is a coroutine (async factory support).
- Anything else (an already-constructed instance) → used as-is.

If the resolved object exposes an async `configure()` method, it is
awaited before returning (mirrors `AbstractBot.configure()`).

`resolve_agent(cfg: AgentTargetConfig) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cfg` | `AgentTargetConfig` |  | The target configuration to resolve. |

Returns: `Any` — The resolved (and configured, if applicable) agent instance.

Raises:

- `AgentTargetError` — If the module/attribute cannot be found, or
resolution otherwise fails.
