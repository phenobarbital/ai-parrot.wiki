# parrot.registry.registry

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/registry/registry.py)

Agent Auto-Registration System for AI-Parrot.

This module provides multiple approaches for automatically discovering
and registering agents from the agents/ directory.

## Alias `AGENTS_DIR`

Re-exported from [`parrot.conf.AGENTS_DIR`](API-Reference-parrot.conf).

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Alias `AgentAccessDenied`

Re-exported from [`parrot.auth.agent_guard.AgentAccessDenied`](API-Reference-parrot.auth.agent_guard).

## Class `AgentFactory`

Protocol for agent factory callable.

## Class `AgentKind`

Where an agent runs: in-process, behind the A2A client, or behind a Squawk endpoint (FEAT-746 U2).

## Alias `AgentMCPServerSpec`

Re-exported from [`parrot.tools.spec.AgentMCPServerSpec`](API-Reference-parrot.tools.spec).

## Class `AgentRegistry`

Central registry for managing Bo/Agent discovery and registration.

This class maintains a registry of all discovered agents and provides
methods for discovering, validating, and instantiating them.

- register(): programmatic registration
- register_agent decorator: declarative registration on class definition

We can use several strategies for discovery:
- decorators to mark classes for auto-registration.
- Configuration-Based Discovery, use a YAML config to define agents.

# Programmatic registration
    agent_registry.register("CustomAgent", CustomAgentClass)

Configuration agents.yaml:
agents:
  - name: "ReportGenerator"
    class_name: "ReportGeneratorAgent"
    module: "agents.reporting"
    enabled: true
    config:
      templates_dir: "./templates"
  - name: "DataAnalyzer"
    class_name: "DataAnalyzerAgent"
    module: "agents.analysis"
    enabled: true

# Get instances
    agent = await agent_registry.get_instance("MyAgent")

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agents_dir` | `Optional[Path]` | `None` |  |
| `extra_agent_dirs` | `Optional[Iterable[Path]]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `evaluator` | `Any` | Return the PBAC evaluator, or None if not configured.  Use this property instead of accessing ``_evaluator`` directly so that callers (e.g. ``BotManager``) are insulated from any future rename of the private attribute. |
| `capability_registry` | `'CapabilityRegistry'` | Lazily created FEAT-070 registry used as the Roost directory index (FEAT-747). |

### Method `AgentRegistry.setup`

Store aiohttp Application reference for PDP policy registration.

Must be called AFTER ``setup_pbac(app)`` so that ``app['abac']`` is
already populated. Typically called from ``BotManager.load_bots(app)``
at the beginning of the startup sequence.

`setup(app: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  | The aiohttp ``web.Application`` instance. |

### Method `AgentRegistry.has_agent_policy`

Whether policy rules were loaded into the PDP for agent ``name`` by this registry.

Recorded by ``_collect_and_register_policies`` and ``register_db_bot_policies`` after
``load_policies`` succeeds. Policies loaded from policy files are not recorded (spec §7).

This is a declaration record only: ``False`` is not evidence that the shared evaluator
holds no file-loaded policy covering ``agent:<name>``. Callers gating access on this
result (``find_capability``, ``make_serve_guard``) rely on
``parrot.auth.agent_guard.agent_access_allowed`` to perform that additional
resource-policy lookup before treating the agent as public.

`has_agent_policy(name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | The agent/bot name. |

Returns: `bool` — ``True`` when this registry loaded policy rules for ``name`` into the PDP.

### Method `AgentRegistry.agent_policy_ready`

Whether every declared policy source for this agent loaded successfully.

An agent with no declarations is ready. A successful load clears only its own
source, so a failed class/config declaration cannot be masked by a DB load.

`agent_policy_ready(name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | The agent/bot name. |

Returns: `bool` — ``True`` when no declared policy source for ``name`` is outstanding.

### Method `AgentRegistry.register_db_bot_policies`

Register policies for a DB-loaded bot into the shared ``PolicyEvaluator``.

Mirrors :meth:`_collect_and_register_policies` for the DB path.
Takes the raw value of ``navigator.ai_bots.permissions``, parses it via
:func:`parrot.auth.agent_guard.parse_bot_permissions`, converts each rule
to a policy dict via :meth:`parrot.auth.models.PolicyRuleConfig.to_resource_policy`,
converts the dicts to ``ResourcePolicy`` objects via ``PolicyLoader``,
and loads the result into ``self._evaluator`` via ``load_policies()``.

`register_db_bot_policies(name: str, permissions: 'dict | list | None') -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | The bot name (used as resource identifier — matches the same convention as the YAML/code path, producing ``agent:<name>``). |
| `permissions` | `'dict \| list \| None'` |  | Raw value of ``BotModel.permissions``.  Accepted shapes are documented in :func:`parrot.auth.agent_guard.parse_bot_permissions`. |

Returns: `int` — Number of policies loaded into the evaluator. ``0`` means the bot is public (no rules), PBAC is disabled, or registration failed.

Raises:

- `ValueError` — When ``permissions`` has a malformed shape.  The caller
(``BotManager._load_database_bots``) is responsible for catching
this, logging a WARNING, and skipping that bot.

### Method `AgentRegistry.get_bot_instance`

Get a cached bot instance by name (sync, returns None if not yet instantiated).

`get_bot_instance(name: str) -> Optional[AbstractBot]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `Optional[AbstractBot]`

### Method `AgentRegistry.register`

Register a bot class with the registry.

`register(name: str, factory: Type[AbstractBot], *, singleton: bool = False, tags: Optional[Iterable[str]] = None, priority: int = 0, dependencies: Optional[List[str]] = None, replace: bool = False, at_startup: bool = False, startup_config: Optional[Dict[str, Any]] = None, bot_config: Optional['BotConfig'] = None, roost: Optional[RoostAgentConfig] = None, **kwargs: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `factory` | `Type[AbstractBot]` |  |  |
| `singleton` | `bool` | `False` |  |
| `tags` | `Optional[Iterable[str]]` | `None` |  |
| `priority` | `int` | `0` |  |
| `dependencies` | `Optional[List[str]]` | `None` |  |
| `replace` | `bool` | `False` |  |
| `at_startup` | `bool` | `False` |  |
| `startup_config` | `Optional[Dict[str, Any]]` | `None` |  |
| `bot_config` | `Optional['BotConfig']` | `None` |  |
| `roost` | `Optional[RoostAgentConfig]` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

### Method `AgentRegistry.register_instance`

Register a pre-built agent instance.

`register_instance(name: str, instance: AbstractBot, *, tags: Optional[Iterable[str]] = None, priority: int = 0, replace: bool = False) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `instance` | `AbstractBot` |  |  |
| `tags` | `Optional[Iterable[str]]` | `None` |  |
| `priority` | `int` | `0` |  |
| `replace` | `bool` | `False` |  |

### Method `AgentRegistry.has`

`has(name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `bool`

### Method `AgentRegistry.unregister`

Remove a single agent from the registry.

Drops both the :class:`BotMetadata` entry and its cached
``_instance`` for ``name``. Works for agents registered via either
:meth:`register` or :meth:`register_instance`. This is the
per-agent counterpart to :meth:`clear_registry` (which wipes
everything and is test-only) and to :meth:`delete_factory_agent`
(which additionally deletes the on-disk YAML and is origin-gated).

`unregister(name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Registered agent name. |

Returns: `bool` — ``True`` if an entry was removed, ``False`` if ``name`` was not registered. Never raises for an unknown name.

### Method `AgentRegistry.get_metadata`

Return the :class:`BotMetadata` for ``name`` or ``None`` if absent.

Public read-only accessor — prefer this over reaching into
``_registered_agents`` directly. Useful for callers that need to
inspect non-instance attributes (``bot_config``, ``file_path``,
``tags``, …) without paying the lazy-instantiation cost of
:meth:`get_instance`.

`get_metadata(name: str) -> Optional[BotMetadata]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `Optional[BotMetadata]`

### Method `AgentRegistry.get_instance`

Get an instance of a registered bot.

This method handles lazy instantiation — bots are only created when
needed.  When *request* is provided the PBAC evaluator is consulted
to decide whether the caller is allowed to resolve the bot.

`get_instance(name: str, request: Optional[web.Request] = None, **kwargs) -> Optional[AbstractBot]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Name of the bot to instantiate. |
| `request` | `Optional[web.Request]` | `None` | Optional aiohttp request.  When ``None`` (programmatic invocation) the PBAC check is skipped unconditionally. |
| `**kwargs` |  | `{}` | Additional arguments to pass to the bot constructor. |

Returns: `Optional[AbstractBot]` — Bot instance or ``None`` if not found / failed to instantiate.

Raises:

- `AgentAccessDenied` — When *request* is provided and the caller's
subject does not match the bot's PBAC policies.

### Method `AgentRegistry.load_config`

Load bot configuration from YAML file.

`load_config() -> List[BotConfig]`

Returns: `List[BotConfig]`

### Method `AgentRegistry.discover_config_agents`

Register agents from configuration file.

This method loads the config file and registers all enabled agents.

`discover_config_agents() -> List[BotMetadata]`

Returns: `List[BotMetadata]` — Number of agents successfully registered from config

### Method `AgentRegistry.create_agent_factory`

Create a factory function that instantiates an agent from BotConfig.
Handles the translation from declarative config to AbstractBot arguments.

`create_agent_factory(config: BotConfig) -> AgentFactory`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `BotConfig` |  |  |

Returns: `AgentFactory`

### Method `AgentRegistry.load_agent_definitions`

Scan directory for YAML agent definitions and register them.

`load_agent_definitions(definitions_dir: Optional[Path] = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definitions_dir` | `Optional[Path]` | `None` |  |

Returns: `int`

### Method `AgentRegistry.load_agent_definition_file`

Load and register ONE YAML agent definition file.

Extracted from :meth:`load_agent_definitions`'s per-file body
(adversarial-review fix) so single-agent callers — the Studio
persist-then-re-register flow and ``BotManager.reload_agent`` —
can refresh exactly ONE definition without rescanning (and
re-registering fresh ``BotMetadata`` for) every sibling YAML in
the same category directory.

`load_agent_definition_file(yaml_file: Path) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `yaml_file` | `Path` |  | Path to a single ``agent:``-keyed YAML file. |

Returns: `bool` — ``True`` when an enabled agent was registered from the file; ``False`` when the file is empty, has no ``agent:`` section, or the agent is ``enabled: false``.

Raises:

- `Exception` — Any parse/validation/factory error — the directory
scanner catches-and-logs these per file; direct callers
(reload) want the error so they can surface it.

### Method `AgentRegistry.create_agent_definition`

Save a BotConfig as a lossless YAML agent definition file.

Serializes the FULL ``BotConfig`` (including ``toolkits``,
``prompt``, ``vector_store``, ``tags``, ``policies``,
``mcp_servers``, ``priority``, ``at_startup``, ``config``,
``singleton`` and ``startup_config``) into the ``agent:``-keyed
YAML format consumed by :meth:`load_agent_definitions`, so the
round-trip ``BotConfig -> create_agent_definition ->
load_agent_definitions`` is lossless (FEAT-467 TASK-2509). Fields
that were never populated are simply omitted, so previously
written YAML remains readable by both the old and new reader.

`create_agent_definition(config: BotConfig, category: str = 'general') -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `BotConfig` |  | Fully- or partially-populated agent configuration to persist. |
| `category` | `str` | `'general'` | Sub-directory under this registry's ``agents/`` directory to write into. |

Returns: `Path` — Path to the written YAML file.

Raises:

- `ValueError` — ``category`` (or the config's name) would resolve
the write target outside this registry's ``agents/`` directory — path
traversal guard (defense in depth; HTTP callers validate
the slug shape upstream too).

### Method `AgentRegistry.update_agent_tooling`

Rewrite ``agent.toolkits`` / ``agent.mcp_servers`` of the agent's own YAML in place (FEAT-593).

Unlike :meth:`create_agent_definition` (which derives the target path from
``category``/``name`` and could fork or move the definition), this method always
rewrites the exact file the agent was loaded from (``metadata.file_path``), leaving
every other YAML key untouched.

`update_agent_tooling(name: str, *, toolkits: list[ToolkitSpec] | None = None, mcp_servers: list[AgentMCPServerSpec] | None = None) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Registered agent name. |
| `toolkits` | `list[ToolkitSpec] \| None` | `None` | New value for ``agent.toolkits``, or ``None`` to leave it unchanged. |
| `mcp_servers` | `list[AgentMCPServerSpec] \| None` | `None` | New value for ``agent.mcp_servers``, or ``None`` to leave it unchanged. |

Returns: `Path` — Path to the rewritten YAML file.

Raises:

- `KeyError` — unknown agent.
- `PermissionError` — not an editable YAML definition under ``AGENTS_DIR`` named ``{name}.yaml``.

### Method `AgentRegistry.delete_factory_agent`

Delete a factory-created agent: remove its YAML file and unregister.

Refuses to delete agents whose ``origin`` is not ``"factory"`` so that
repo-committed YAMLs cannot be wiped via HTTP. The on-disk YAML path
is read from the agent's ``BotMetadata.file_path`` to avoid guessing
the category subdirectory.

`delete_factory_agent(name: str) -> tuple[bool, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Registered agent name. |

Returns: `tuple[bool, str]` — A ``(deleted, reason)`` tuple. ``deleted`` is True only when both the YAML file was removed and the agent was popped from ``_registered_agents``.

### Method `AgentRegistry.load_modules_sync`

Import every ``*.py`` in every discovery directory (sync).

This triggers any ``@register_agent`` decorators in those modules.

`load_modules_sync() -> int`

Returns: `int` — Number of modules imported.

### Method `AgentRegistry.load_modules`

Dynamically import all Python modules from every discovery directory.

This triggers any decorators in those modules to register agents.

`load_modules() -> int`

Returns: `int`

### Method `AgentRegistry.register_bot_decorator`

Decorator to register an AbstractBot subclass.

This decorator immediately calls self.register() to register the agent,
rather than storing it separately for later processing.

`register_bot_decorator(*, name: Optional[str] = None, priority: int = 0, dependencies: Optional[List[str]] = None, singleton: bool = False, at_startup: bool = False, startup_config: Optional[Dict[str, Any]] = None, tags: Optional[Iterable[str]] = None, roost: Optional[RoostAgentConfig] = None, mcp_local: Union[bool, Dict[str, Any], MCPLocalExposure, None] = None, **kwargs)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `Optional[str]` | `None` | Agent name (defaults to class name) |
| `priority` | `int` | `0` | Registration priority (higher = earlier) |
| `dependencies` | `Optional[List[str]]` | `None` | List of required dependencies |
| `singleton` | `bool` | `False` | Whether to enforce singleton instance |
| `at_startup` | `bool` | `False` |  |
| `startup_config` | `Optional[Dict[str, Any]]` | `None` |  |
| `tags` | `Optional[Iterable[str]]` | `None` | Optional tags for categorization |
| `roost` | `Optional[RoostAgentConfig]` | `None` |  |
| `mcp_local` | `Union[bool, Dict[str, Any], MCPLocalExposure, None]` | `None` | FEAT-877 opt-in to local stdio MCP exposure (True, a mapping with ``enabled``/``allow``, or an MCPLocalExposure). |
| `**kwargs` |  | `{}` | Additional registration parameters |

### Method `AgentRegistry.list_agents`

Return every registered agent's metadata, sorted by name.

The public enumerator. Until this existed, callers that needed the
whole registry reached into the private ``_registered_agents`` dict
(``handlers/config_handler.py``, ``handlers/bots.py``,
``cli/loaders.py``, ``bots/factory/tools/introspection.py``), which
coupled them to the storage layout and bypassed the read-only
contract ``get_metadata`` documents.

`list_agents() -> List[BotMetadata]`

Returns: `List[BotMetadata]` — A new list of :class:`BotMetadata`, name-sorted so callers get a stable order. Mutating the list does not affect the registry; the ``BotMetadata`` objects themselves are shared.

### Method `AgentRegistry.find_by_kind`

Registered entries of one kind, sorted by name.

`find_by_kind(kind: AgentKind) -> List[BotMetadata]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `AgentKind` |  |  |

Returns: `List[BotMetadata]`

### Method `AgentRegistry.find_serving`

Remote entries advertising `category` in contract_categories (exact match).

`find_serving(category: str) -> List[BotMetadata]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `category` | `str` |  |  |

Returns: `List[BotMetadata]`

### Method `AgentRegistry.register_remote`

Register a kind != local entry (no factory); never instantiates anything.

`register_remote(config: BotConfig) -> BotMetadata`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `BotConfig` |  | A validated remote ``BotConfig`` (kind ``a2a`` or ``squawk``). |

Returns: `BotMetadata` — The stored :class:`BotMetadata`.

### Method `AgentRegistry.list_agent_names`

Return the names of every registered agent, sorted.

`list_agent_names() -> List[str]`

Returns: `List[str]` — Sorted agent names.

### Method `AgentRegistry.list_bots_by_priority`

Get all registered bots sorted by priority (highest first).

`list_bots_by_priority() -> List[BotMetadata]`

Returns: `List[BotMetadata]`

### Method `AgentRegistry.get_bots_by_tag`

Get all bots that have a specific tag.

`get_bots_by_tag(tag: str) -> List[BotMetadata]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tag` | `str` |  |  |

Returns: `List[BotMetadata]`

### Method `AgentRegistry.find_capability`

Perform deterministic capability lookup with optional caller grant filtering.

Never calls an LLM or an embedding function. When ``caller`` is given,
a missing or empty grant fails closed.

`find_capability(query: str, *, caller: Optional[str] = None, limit: int = 5, include_remote: bool = True, viewer: 'PermissionContext | None' = None, enforce_agent_policy: bool = False) -> List[CapabilityMatch]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Exact capability id, glob, category, or keyword. |
| `caller` | `Optional[str]` | `None` | Optional registered caller whose grant scopes constrain matches. |
| `limit` | `int` | `5` | Maximum number of ranked matches to return. |
| `include_remote` | `bool` | `True` | Whether entries with remote locality are eligible. |
| `viewer` | `'PermissionContext \| None'` | `None` | Identity of the user the lookup acts for, evaluated against each matched agent's PBAC policy when ``enforce_agent_policy`` is true. |
| `enforce_agent_policy` | `bool` | `False` | When true, drop matches whose agent fails ``agent_access_allowed`` before ranking and the limit, so a denied agent never consumes a result slot. Defaults to false, preserving the previous behaviour exactly. |

Returns: `List[CapabilityMatch]` — Ranked capability matches permitted for the caller.

### Method `AgentRegistry.clear_registry`

Clear all registered bots. Useful for testing.

`clear_registry() -> None`

### Method `AgentRegistry.get_registration_info`

Get detailed information about the registry state.

`get_registration_info() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

### Method `AgentRegistry.instantiate_startup_agents`

Create instances for agents marked at_startup=True (implies singleton).

`instantiate_startup_agents(app: Optional[Any] = None, **kwargs: Any) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Optional[Any]` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `Dict[str, Any]`

## Class `BotConfig`

Configuration for the bot in config-based discovery.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `class_name` | `Optional[str]` | `None` |  |
| `module` | `Optional[str]` | `None` |  |
| `enabled` | `bool` | `True` |  |
| `origin` | `Literal['repo', 'factory']` | `'repo'` |  |
| `config` | `Dict[str, Any]` |  |  |
| `tools` | `Optional[ToolConfig]` | `None` |  |
| `toolkits` | `List[Union[str, ToolkitSpec]]` |  |  |
| `mcp_servers` | `List[Dict[str, Any]]` |  |  |
| `model` | `Optional[ModelConfig]` | `None` |  |
| `system_prompt` | `Optional[Union[str, Dict[str, Any]]]` | `None` |  |
| `prompt` | `Optional[PromptConfig]` | `None` |  |
| `mcp_local` | `Optional[MCPLocalExposure]` | `None` |  |
| `vector_store` | `Optional[StoreConfig]` | `None` |  |
| `tags` | `Optional[Set[str]]` |  |  |
| `singleton` | `bool` | `False` |  |
| `at_startup` | `bool` | `False` |  |
| `startup_config` | `Dict[str, Any]` |  |  |
| `priority` | `int` | `0` |  |
| `policies` | `Optional[List['PolicyRuleConfig']]` | `None` |  |
| `kind` | `AgentKind` | `AgentKind.LOCAL` |  |
| `endpoint` | `Optional[str]` | `None` |  |
| `contract_categories` | `List[str]` |  |  |
| `roost` | `Optional[RoostAgentConfig]` | `None` |  |

## Class `BotMetadata`

Metadata about a discovered Bot or Agent.

This class holds information about agents found during discovery,
making it easier to manage and validate them before registration.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `factory` | `Union[Type[AbstractBot], AgentFactory, None]` |  |  |
| `module_path` | `str` |  |  |
| `file_path` | `Path` |  |  |
| `singleton` | `bool` | `False` |  |
| `tags` | `Optional[Set[str]]` | `set()` |  |
| `priority` | `int` | `0` |  |
| `at_startup` | `bool` | `False` |  |
| `dependencies` | `List[str]` | `list()` |  |
| `startup_config` | `Dict[str, Any]` | `dict()` |  |
| `bot_config` | `Optional[Any]` | `None` |  |
| `events_block` | `Optional[Dict[str, Any]]` | `None` |  |
| `kind` | `AgentKind` | `AgentKind.LOCAL` |  |
| `endpoint` | `Optional[str]` | `None` |  |
| `contract_categories` | `List[str]` | `list()` |  |
| `roost` | `Optional[RoostAgentConfig]` | `None` |  |
| `_instance` | `Optional[AbstractBot]` | `None` |  |
| `_lock` | `asyncio.Lock` | `asyncio.Lock()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `factory` | `Union[Type[AbstractBot], AgentFactory, None]` |  |  |
| `module_path` | `str` |  |  |
| `file_path` | `Path` |  |  |
| `singleton` | `bool` | `False` |  |
| `tags` | `Optional[Set[str]]` | `field(default_factory=set)` |  |
| `priority` | `int` | `0` |  |
| `at_startup` | `bool` | `False` |  |
| `dependencies` | `List[str]` | `field(default_factory=list)` |  |
| `startup_config` | `Dict[str, Any]` | `field(default_factory=dict)` |  |
| `bot_config` | `Optional[Any]` | `None` |  |
| `events_block` | `Optional[Dict[str, Any]]` | `None` |  |
| `kind` | `AgentKind` | `AgentKind.LOCAL` |  |
| `endpoint` | `Optional[str]` | `None` |  |
| `contract_categories` | `List[str]` | `field(default_factory=list)` |  |
| `roost` | `Optional[RoostAgentConfig]` | `None` |  |

### Method `BotMetadata.get_instance`

Get or create an instance of the bot.

With ``fresh=True`` the singleton shortcut is skipped and the built instance is NOT stored in
``self._instance``: the caller owns it. ``fresh`` is never forwarded to the factory. Every other
step (kwargs merge, MCP servers, vector store, ``configure()`` for non-startup agents, lifecycle
events) is identical. Raises ``RemoteAgentNotInstantiable`` for a non-LOCAL agent and
``ValueError`` when the factory fails, as today.

`get_instance(*args, fresh: bool = False, **kwargs) -> AbstractBot`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `fresh` | `bool` | `False` |  |
| `**kwargs` |  | `{}` |  |

Returns: `AbstractBot`

## Alias `CapabilityMatch`

Re-exported from [`parrot.roost.directory.CapabilityMatch`](API-Reference-parrot.roost.directory).

## Alias `CapabilityRegistry`

Re-exported from [`parrot.registry.capabilities.registry.CapabilityRegistry`](API-Reference-parrot.registry.capabilities.registry).

## Alias `Locality`

Re-exported from [`parrot.roost.directory.Locality`](API-Reference-parrot.roost.directory).

## Class `MCPLocalExposure`

Opt-in declaration that an agent may be served as a local stdio MCP server (FEAT-877).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` | `True` | When False the agent is treated as undeclared. |
| `allow` | `Optional[List[str]]` | `None` | Method names to expose. None exposes every own-class method; an entry that is not an own-class public async method is an error at install and at serve time (raised by parrot.mcp.agent_toolkit). |

## Alias `MCPServerConfig`

Re-exported from [`parrot.mcp.MCPServerConfig`](API-Reference-parrot.mcp).

## Alias `ModelConfig`

Re-exported from [`parrot.models.basic.ModelConfig`](API-Reference-parrot.models.basic).

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Alias `PolicyRuleConfig`

Re-exported from [`parrot.auth.models.PolicyRuleConfig`](API-Reference-parrot.auth.models).

## Class `PromptConfig`

Declarative prompt layer configuration from YAML.

Supports preset selection, layer removal, domain layer addition,
and layer template customization.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `preset` | `str` | `'default'` |  |
| `remove` | `List[str]` |  |  |
| `add` | `List[Union[str, Dict[str, Any]]]` |  |  |
| `customize` | `Dict[str, Dict[str, Any]]` |  |  |
| `userdata` | `Optional[Union[bool, Dict[str, Any]]]` | `None` |  |

## Class `RemoteAgentNotInstantiable`

get_instance() on a remote-kind registry entry; resolve it through the protocol client instead.

## Alias `RoostAgentConfig`

Re-exported from [`parrot.roost.directory.RoostAgentConfig`](API-Reference-parrot.roost.directory).

## Alias `StoreConfig`

Re-exported from [`parrot.models.stores.StoreConfig`](API-Reference-parrot.models.stores).

## Alias `ToolConfig`

Re-exported from [`parrot.models.basic.ToolConfig`](API-Reference-parrot.models.basic).

## Alias `ToolkitSpec`

Re-exported from [`parrot.tools.spec.ToolkitSpec`](API-Reference-parrot.tools.spec).

## Alias `UserdataConfig`

Re-exported from [`parrot.auth.session_profile.UserdataConfig`](API-Reference-parrot.auth.session_profile).

## Alias `enforce_agent_access`

Re-exported from [`parrot.auth.agent_guard.enforce_agent_access`](API-Reference-parrot.auth.agent_guard).

## Alias `locality_of`

Re-exported from [`parrot.roost.directory.locality_of`](API-Reference-parrot.roost.directory).

## Alias `normalize_tooling`

Re-exported from [`parrot.tools.spec.normalize_tooling`](API-Reference-parrot.tools.spec).

## Alias `rank`

Re-exported from [`parrot.roost.directory.rank`](API-Reference-parrot.roost.directory).

## Attribute `yaml`

## Alias `yaml_rs`

Re-exported from [`parrot.yaml_rs`](API-Reference-parrot).
