# parrot.bots.flows.authoring.catalog

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/bots/flows/authoring/catalog.py)

The component manifest an authoring model is allowed to reference.

Three registries decide what a workflow can be built from, and each is
enumerated differently:

* node types — ``NODE_REGISTRY`` plus the ``NODE_CONFIG_MODELS`` map that
  says which ones accept a typed ``config`` block;
* agents — ``AgentRegistry.list_agents()``, whose ``BotConfig`` is already a
  JSON-serialisable manifest;
* tools — the declarative ``TOOL_REGISTRY`` maps read by
  ``get_toolkit_resolver().registry_paths()`` (no imports), enriched from a live
  ``ToolManager`` when one is available.

This module merges them into one bounded, JSON-safe object. Two properties
matter more than completeness:

**It is built from the live registries, never hand-written.** The two
existing catalogs (``handlers/crew/tool_catalog.py``,
``handlers/crew/special_nodes.py``) are curated by hand and have already
drifted from the 117-entry registry. A catalog that drifts is worse than no
catalog: it teaches a model to reference things that do not exist.

**It is bounded.** Descriptions are truncated and ``render_for`` emits only
the slice relevant to one node kind, because the whole point of authoring a
workflow node-by-node is that no single prompt carries the entire component
surface. Same discipline, and the same limits, as
``parrot.tools.execution_plan.catalog``.

Building one is not free — three registry walks plus a JSON Schema per node
type — so the plain form is cached per process and invalidated when any
registry gains an entry. See :func:`build_catalog`.

## Class `AgentEntry`

One registered agent a blueprint may reference by ``agent_ref``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `class_name` | `Optional[str]` | `None` |  |
| `module` | `Optional[str]` | `None` |  |
| `description` | `str` | `''` |  |
| `tags` | `List[str]` |  |  |
| `toolkits` | `List[str]` |  |  |
| `has_vector_store` | `bool` | `False` |  |

## Class `ArgSummary`

Compact rendering of one tool argument — never the full JSON schema.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `type` | `str` |  |  |
| `required` | `bool` |  |  |
| `description` | `str` | `''` |  |

## Class `ComponentCatalog`

Everything an authoring model is allowed to reference.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `node_types` | `List[NodeTypeEntry]` |  |  |
| `agents` | `List[AgentEntry]` |  |  |
| `tools` | `List[ToolEntry]` |  |  |

### Method `ComponentCatalog.tool_names`

Names a blueprint may put in ``tools`` / ``tool``.

`tool_names() -> set[str]`

Returns: `set[str]`

### Method `ComponentCatalog.agent_names`

Names a blueprint may put in ``agent_ref``.

`agent_names() -> set[str]`

Returns: `set[str]`

### Method `ComponentCatalog.node_type_names`

Registered node types, sentinels included.

`node_type_names() -> set[str]`

Returns: `set[str]`

### Method `ComponentCatalog.node_type`

Return one node-type entry, or ``None`` when unregistered.

`node_type(type_name: str) -> Optional[NodeTypeEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `type_name` | `str` |  |  |

Returns: `Optional[NodeTypeEntry]`

### Method `ComponentCatalog.kinds_for`

Declarable node types for ``engine``, sentinels excluded.

`kinds_for(engine: str) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `engine` | `str` |  | ``"crew"`` or ``"flow"``. |

Returns: `List[str]` — Sorted type names a blueprint may declare for that engine.

### Method `ComponentCatalog.render_tools`

Render the tool catalog as one line per tool.

`render_tools(limit: Optional[int] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `Optional[int]` | `None` | Maximum entries to render. ``None`` renders all; the count of anything dropped is stated in the output, because a silently truncated catalog reads as "these are all the tools there are". |

Returns: `str` — A newline-joined listing, or a clear placeholder when empty.

### Method `ComponentCatalog.render_agents`

Render the registered-agent catalog, one line per agent.

`render_agents() -> str`

Returns: `str`

### Method `ComponentCatalog.render_for`

Render only the catalog slice a node of ``kind`` needs.

This is the mechanism that keeps per-node authoring calls bounded: an
``agent`` node needs the tool and agent catalogs, a ``tool`` node
needs only the tools, and a ``decision`` node needs neither — just
its own config schema.

`render_for(kind: str, *, engine: str = 'flow') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  | The blueprint node kind being authored. |
| `engine` | `str` | `'flow'` | Compile target, which decides whether ``agent_ref`` candidates are relevant at all. |

Returns: `str` — The prompt-ready slice for that node kind.

## Class `NodeTypeEntry`

One node type a blueprint may declare.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `str` |  | The ``NODE_REGISTRY`` key. |
| `class_name` | `str` |  | Implementing ``Node`` subclass. |
| `module` | `str` |  | Where that class lives. |
| `summary` | `str` | `''` | First docstring line of the class. |
| `config_schema` | `Optional[Dict[str, Any]]` | `None` | JSON Schema of the type's ``config`` block, or ``None`` when the type declares no config model. |
| `requires_agent_ref` | `bool` | `False` | Whether ``NodeDefinition.agent_ref`` is mandatory for this type. |
| `engines` | `List[Literal['crew', 'flow']]` |  | Which compile targets accept this type. |

## Class `ToolEntry`

One tool or toolkit a blueprint may name.

``description`` and ``args_summary`` are populated only when a live
``ToolManager`` supplied them; resolving them for the whole registry
would mean importing every tool in the catalog.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `kind` | `Literal['tool', 'toolkit']` | `'tool'` |  |
| `dotted_path` | `str` | `''` |  |
| `description` | `str` | `''` |  |
| `args_summary` | `List[ArgSummary]` |  |  |

## Function `build_catalog`

Build the component catalog from the live registries.

`build_catalog(*, tool_manager: Any = None, allowed_tools: Optional[Sequence[str]] = None, include_agents: bool = True, use_cache: bool = True) -> ComponentCatalog`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_manager` | `Any` | `None` | Optional live ``ToolManager``; supplies descriptions and argument summaries the declarative registry cannot. |
| `allowed_tools` | `Optional[Sequence[str]]` | `None` | Optional allowlist restricting the tool catalog. A model can only reference what the catalog lists, so this is the authoring layer's security boundary — same role ``allowed_tools`` plays for ``ExecutionPlan``. |
| `include_agents` | `bool` | `True` | Set ``False`` to skip agent enumeration when only the node/tool surface is needed. |
| `use_cache` | `bool` | `True` | Reuse a cached catalog when the registries have not grown. Only the plain form (no ``tool_manager``, no ``allowed_tools``, agents included) is ever cached. |

Returns: `ComponentCatalog` — A fully populated :class:`ComponentCatalog`.
