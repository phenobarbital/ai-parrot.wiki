# parrot.bots.studio.agent

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/studio/agent.py)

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
| `api_key` | `str \| None` | `None` | Optional API key override for the configured provider (``STUDIO_AGENT_LLM``) — the caller (``StudioAssistantHandler``) resolves the session's BYOK key (TASK-2516) BEFORE construction and passes it here; ``None`` falls back to the provider client's own server-key default (e.g. ``ANTHROPIC_API_KEY``, ``GOOGLE_API_KEY``). |
| `model` | `str \| None` | `None` | Optional model id override. Falls back to ``parrot.conf.STUDIO_AGENT_MODEL`` and, when that is unset, to the configured provider's own default model. |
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

## Alias `STUDIO_AGENT_LLM`

Re-exported from [`parrot.conf.STUDIO_AGENT_LLM`](API-Reference-parrot.conf).

## Alias `STUDIO_AGENT_MODEL`

Re-exported from [`parrot.conf.STUDIO_AGENT_MODEL`](API-Reference-parrot.conf).

## Alias `SkillRegistryMixin`

Re-exported from [`parrot.skills.mixin.SkillRegistryMixin`](API-Reference-parrot.skills.mixin).

## Function `build_studio_client`

Build the Studio Assistant LLM client for ``provider`` through ``LLMFactory``.

The single construction path for BOTH the agent's default client and the
handler's per-ask BYOK client, so provider-specific wiring
(``PROVIDER_BACKEND``: bedrock / anthropic-aws) always matches.

`build_studio_client(provider: str, model: str | None = None, api_key: str | None = None, tool_manager: Any = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` |  | Registered provider key (validated; unknown → ``ValueError``). |
| `model` | `str \| None` | `None` | Model id; a provider model enum is reduced to its value. Only a real, non-empty string is then used; anything else is ignored and the client's own constructor default applies. |
| `api_key` | `str \| None` | `None` | Credential to use; forwarded only when not ``None`` (an explicit ``None`` would disable the client's own navconfig key fallback). |
| `tool_manager` | `Any` | `None` | Optional ToolManager to attach. |

Returns: `Any` — The initialised client.

Raises:

- `ValueError` — ``provider`` is not a registered client provider.

## Alias `build_studio_tools`

Re-exported from [`parrot.bots.studio.tools.build_studio_tools`](API-Reference-parrot.bots.studio.tools).

## Function `studio_agent_provider`

Return the configured Studio Assistant provider key (``STUDIO_AGENT_LLM``), normalised.

This is the single source of the provider name: the agent builds its client
from it and the HTTP handler resolves BYOK keys / key-source choice with it.

`studio_agent_provider() -> str`

Returns: `str` — The lower-cased provider key (``"anthropic"`` by default).
