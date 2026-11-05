# parrot.bots.studio.agent

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/bots/studio/agent.py)

AgentStudioAgent — the AgentStudio meta-agent (FEAT-467 TASK-2521).

Lets users build agents, skills, and knowledge-base files through natural
language conversation. Absorbs the ``AgentFactory`` YAML-agent flow (its
``create_yaml_agent`` tool reuses ``parrot.bots.factory.tools.finalize.
finalize_agent_registration`` directly) and ships three authored composite
skills (``agent-builder``, ``skill-writer``, ``kb-writer``) alongside its
HITL-gated tools.

## Alias `Agent`

Re-exported from [`parrot.bots.agent.Agent`](API-Reference-parrot.bots.agent).

## Class `AgentStudioAgent`

Meta-agent for AgentStudio (spec §3 Module 13).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `'agent_studio'` | Bot instance name. |
| `api_key` | `str \| None` | `None` | Optional Anthropic API key override — the caller (``StudioAssistantHandler``) resolves the session's BYOK key (TASK-2516) BEFORE construction and passes it here; ``None`` falls back to the server's configured ``ANTHROPIC_API_KEY`` (``AnthropicClient``'s own default). |
| `model` | `str \| None` | `None` | Optional model id override. Falls back to ``parrot.conf.STUDIO_AGENT_MODEL``. |
| `system_prompt` | `str \| None` | `None` | Optional system prompt override. Falls back to this module's default AgentStudio prompt. |
| `declarative_only` | `bool` | `False` | Tenant partitions (FEAT-621 X11): offer ``save_agent_bundle`` instead of ``save_agent_draft``. |
| `**kwargs` | `Any` | `{}` | Forwarded to :class:`~parrot.bots.agent.Agent`. An explicit ``llm=`` kwarg (instance/class/string) takes precedence over the ``api_key``/``model`` construction path below. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `skill_paths` | `list[Path]` | The package's bundled ``skills/`` directory — discovered by :class:`~parrot.skills.mixin.SkillRegistryMixin` at ``configure()`` time (FEAT-188). |

### Method `AgentStudioAgent.agent_tools`

Return the AgentStudio-specific tool set (FEAT-467 TASK-2521).

`agent_tools() -> list`

Returns: `list`

## Alias `STUDIO_AGENT_MODEL`

Re-exported from [`parrot.conf.STUDIO_AGENT_MODEL`](API-Reference-parrot.conf).

## Alias `SkillRegistryMixin`

Re-exported from [`parrot.skills.mixin.SkillRegistryMixin`](API-Reference-parrot.skills.mixin).

## Alias `build_studio_tools`

Re-exported from [`parrot.bots.studio.tools.build_studio_tools`](API-Reference-parrot.bots.studio.tools).
