# parrot.skills.mixin

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/skills/mixin.py)

SkillRegistryMixin for AbstractBot integration.

Provides automatic skill management integration:
- Skill tools exposed to agent
- Context injection of relevant skills
- Auto-extraction of skills from conversations
- File-based skill registry with eager loading
- Skill trigger middleware for /trigger patterns
- Directory-based skill discovery (FEAT-188)
- Static <available_skills> prompt layer injection (FEAT-188)
- On-demand SkillFileToolkit registration (FEAT-188)

## Attribute `GLOBAL_SKILLS_LAYER`

Prompt layer name of the ``<available_skills>`` block (global view / non-tenant mode).

## Alias `RequestContext`

Re-exported from [`parrot.utils.helpers.RequestContext`](API-Reference-parrot.utils.helpers).

## Alias `Skill`

Re-exported from [`parrot.skills.models.Skill`](API-Reference-parrot.skills.models).

## Alias `SkillCategory`

Re-exported from [`parrot.skills.models.SkillCategory`](API-Reference-parrot.skills.models).

## Alias `SkillDefinition`

Re-exported from [`parrot.skills.models.SkillDefinition`](API-Reference-parrot.skills.models).

## Alias `SkillFileRegistry`

Re-exported from [`parrot.skills.file_registry.SkillFileRegistry`](API-Reference-parrot.skills.file_registry).

## Alias `SkillLoadReject`

Re-exported from [`parrot.skills.models.SkillLoadReject`](API-Reference-parrot.skills.models).

## Alias `SkillLoadReport`

Re-exported from [`parrot.skills.models.SkillLoadReport`](API-Reference-parrot.skills.models).

## Alias `SkillRegistry`

Re-exported from [`parrot.skills.store.SkillRegistry`](API-Reference-parrot.skills.store).

## Class `SkillRegistryHooks`

Hook functions for skill registry integration.

### Method `SkillRegistryHooks.pre_ask_hook`

Get relevant skills before ask().

`pre_ask_hook(agent: SkillRegistryMixin, query: str, **kwargs) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `SkillRegistryMixin` |  |  |
| `query` | `str` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `Dict[str, Any]`

### Method `SkillRegistryHooks.post_ask_hook`

Optionally extract skills after ask().

`post_ask_hook(agent: SkillRegistryMixin, query: str, response: Any, **kwargs) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `SkillRegistryMixin` |  |  |
| `query` | `str` |  |  |
| `response` | `Any` |  |  |
| `**kwargs` |  | `{}` |  |

## Class `SkillRegistryMixin`

Mixin to add skill registry capabilities to AbstractBot.

Features:

- Auto-configure skill registry
- Expose skill tools to agent
- Inject relevant skills into context
- Auto-extract skills from conversations
- File-based skill registry with eager loading
- Skill trigger middleware for /trigger patterns
- Directory discovery via :class:`~parrot.skills.loader.SkillsDirectoryLoader`
  when :attr:`skill_paths` is non-empty (FEAT-188).
- Static ``<available_skills>`` XML layer injected into system prompt via
  :func:`~parrot.skills.prompt.render_skills_prompt_layer` when
  :attr:`inject_skills_into_prompt` is ``True`` (FEAT-188).
- :class:`~parrot.skills.tools.SkillFileToolkit` registration exposing
  ``list_skill_commands`` / ``load_skill`` / ``read_skill_asset`` /
  ``save_learned_skill`` for skill discovery, on-demand body and asset
  retrieval (FEAT-188).

Usage::

    class MyAgent(SkillRegistryMixin, AbstractBot):
        enable_skill_registry = True
        skill_paths = [Path(".agent/skills/")]
        inject_skills_into_prompt = True

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `enable_skill_registry` | `bool` |  |
| `skill_registry_expose_tools` | `bool` |  |
| `skill_max_tokens` | `Optional[int]` |  |
| `skill_trigger_cacheable` | `bool` |  |
| `skill_registry_inject_context` | `bool` |  |
| `skill_routing_threshold` | `float` |  |
| `skill_embedding_model` | `Optional[Any]` |  |
| `share_embedding_model` | `bool` | Share compatible encoder weights across live agents through the process-wide embedding registry (FEAT-1035).  Default ``True``; set to ``False`` to give every store its own privately loaded encoder.  An explicitly injected ``skill_embedding_model`` object always stays caller-owned and never enters the shared cache. |
| `skill_registry_auto_extract` | `bool` |  |
| `skill_registry_max_context_skills` | `int` |  |
| `skill_registry_max_context_tokens` | `int` |  |
| `skill_paths` | `List[Path]` | Filesystem paths to scan for skills at configure() time. Default is empty (opt-in). Recommended: ``[Path(".agent/skills/")]``. |
| `inject_skills_into_prompt` | `bool` | Inject an ``<available_skills>`` XML layer into the system prompt when ``skill_paths`` is non-empty and skills are discovered. Default ``True``. |
| `skill_prompt_max_entries` | `Optional[int]` | Truncation limit for the ``<available_skills>`` layer. ``None`` means include all discovered skills. Default ``None``. |
| `tenant_based` | `bool` | Opt-in per-tenant skill trees under ``AGENTS_DIR/{agent_id}/tenants/{tenant}/skills/`` (FEAT-707). |
| `tenant_id` | `Optional[str]` | Instance-level default tenant (lowest precedence). Class attribute or ``tenant_id=`` kwarg. |

### Method `SkillRegistryMixin.known_tenants`

Tenants with a loaded skill tree.

`known_tenants() -> frozenset[str]`

Returns: `frozenset[str]`

### Method `SkillRegistryMixin.current_skill_view`

View for ``tenant`` (resolved when ``None``); global view for unresolved/unknown tenants.

`current_skill_view(tenant: Optional[str] = None) -> Optional[SkillView]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `Optional[str]` | `None` |  |

Returns: `Optional[SkillView]`

### Method `SkillRegistryMixin.skill_load_report`

Return loaded skills and all rejects relevant to the selected view.

`skill_load_report(tenant: Optional[str] = None) -> SkillLoadReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `Optional[str]` | `None` |  |

Returns: `SkillLoadReport`

### Method `SkillRegistryMixin.reload_tenant_skills`

Rescan one (``tenant``) or all tenant trees and rebuild their views; then ``_after_tenant_reload``.

`reload_tenant_skills(tenant: Optional[str] = None) -> Dict[str, TenantTreeReport]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `Optional[str]` | `None` |  |

Returns: `Dict[str, TenantTreeReport]`

### Method `SkillRegistryMixin.save_learned_skill`

Save a learned skill as a .md file and hot-add to the registry.

Writes a markdown file with YAML frontmatter to the learned skills
directory and makes it immediately available in the current session.

`save_learned_skill(name: str, content: str, description: str, triggers: List[str], category: str = 'general') -> Optional[SkillDefinition]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Skill name (used as filename). |
| `content` | `str` |  | Skill instruction body (markdown). |
| `description` | `str` |  | Short description of the skill. |
| `triggers` | `List[str]` |  | Trigger commands, e.g. ['/resumen']. |
| `category` | `str` | `'general'` | Skill category. |

Returns: `Optional[SkillDefinition]` — The created SkillDefinition, or None if the save failed.

### Method `SkillRegistryMixin.get_skill_context`

Get relevant skills for context injection.

Returns formatted Markdown for system prompt.

`get_skill_context(query: str, max_skills: Optional[int] = None, max_tokens: Optional[int] = None, tenant: Optional[str] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `max_skills` | `Optional[int]` | `None` |  |
| `max_tokens` | `Optional[int]` | `None` |  |
| `tenant` | `Optional[str]` | `None` |  |

Returns: `str`

### Method `SkillRegistryMixin.document_skill`

Programmatically document a skill.

Returns created Skill or None.

`document_skill(name: str, content: str, description: str = '', category: str = 'general', tags: Optional[List[str]] = None, triggers: Optional[List[str]] = None, tenant: Optional[str] = None) -> Optional[Skill]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `content` | `str` |  |  |
| `description` | `str` | `''` |  |
| `category` | `str` | `'general'` |  |
| `tags` | `Optional[List[str]]` | `None` |  |
| `triggers` | `Optional[List[str]]` | `None` |  |
| `tenant` | `Optional[str]` | `None` |  |

Returns: `Optional[Skill]`

### Method `SkillRegistryMixin.extract_skills_from_conversation`

Use LLM to extract skills from conversation.

Should be called selectively (expensive).

`extract_skills_from_conversation(conversation: str, context: Optional[str] = None) -> Optional[Skill]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conversation` | `str` |  |  |
| `context` | `Optional[str]` | `None` |  |

Returns: `Optional[Skill]`

### Method `SkillRegistryMixin.search_skills`

Search for relevant skills.

`search_skills(query: str, category: Optional[str] = None, max_results: int = 5, tenant: Optional[str] = None) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `category` | `Optional[str]` | `None` |  |
| `max_results` | `int` | `5` |  |
| `tenant` | `Optional[str]` | `None` |  |

Returns: `List[Dict[str, Any]]`

## Alias `SkillRouter`

Re-exported from [`parrot.skills.routing.SkillRouter`](API-Reference-parrot.skills.routing).

## Alias `SkillRoutingIndex`

Re-exported from [`parrot.skills.routing.SkillRoutingIndex`](API-Reference-parrot.skills.routing).

## Alias `SkillTriggerConflict`

Re-exported from [`parrot.skills.models.SkillTriggerConflict`](API-Reference-parrot.skills.models).

## Alias `SkillTurn`

Re-exported from [`parrot.skills.resolver.SkillTurn`](API-Reference-parrot.skills.resolver).

## Alias `SkillTurnResolver`

Re-exported from [`parrot.skills.resolver.SkillTurnResolver`](API-Reference-parrot.skills.resolver).

## Alias `SkillView`

Re-exported from [`parrot.skills.tenancy.SkillView`](API-Reference-parrot.skills.tenancy).

## Attribute `TENANT_SKILLS_LAYER_PREFIX`

Prompt layer name prefix of the per-tenant ``<available_skills>`` blocks (FEAT-707).

## Alias `TenantTreeReport`

Re-exported from [`parrot.skills.tenancy.TenantTreeReport`](API-Reference-parrot.skills.tenancy).

## Alias `bind_skill_tenant`

Re-exported from [`parrot.skills.tenancy.bind_skill_tenant`](API-Reference-parrot.skills.tenancy).

## Alias `create_skill_registry`

Re-exported from [`parrot.skills.store.create_skill_registry`](API-Reference-parrot.skills.store).

## Alias `create_skill_tools`

Re-exported from [`parrot.skills.tools.create_skill_tools`](API-Reference-parrot.skills.tools).

## Alias `current_active_skill`

Re-exported from [`parrot.skills.tenancy.current_active_skill`](API-Reference-parrot.skills.tenancy).

## Alias `current_skill_tenant`

Re-exported from [`parrot.skills.tenancy.current_skill_tenant`](API-Reference-parrot.skills.tenancy).

## Alias `discover_tenant_dirs`

Re-exported from [`parrot.skills.tenancy.discover_tenant_dirs`](API-Reference-parrot.skills.tenancy).

## Alias `reset_skill_tenant`

Re-exported from [`parrot.skills.tenancy.reset_skill_tenant`](API-Reference-parrot.skills.tenancy).

## Alias `resolve_skill_max_tokens`

Re-exported from [`parrot.skills.parsers.resolve_skill_max_tokens`](API-Reference-parrot.skills.parsers).

## Alias `select_request_tenant`

Re-exported from [`parrot.utils.tenancy.select_request_tenant`](API-Reference-parrot.utils.tenancy).

## Alias `set_active_skill`

Re-exported from [`parrot.skills.tenancy.set_active_skill`](API-Reference-parrot.skills.tenancy).

## Alias `tenant_skills_dir`

Re-exported from [`parrot.skills.tenancy.tenant_skills_dir`](API-Reference-parrot.skills.tenancy).

## Alias `validate_tenant_id`

Re-exported from [`parrot.skills.tenancy.validate_tenant_id`](API-Reference-parrot.skills.tenancy).
