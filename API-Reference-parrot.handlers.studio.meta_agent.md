# parrot.handlers.studio.meta_agent

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/handlers/studio/meta_agent.py)

Studio assistant — conversational surface for the AgentStudio meta-agent
(FEAT-467 TASK-2521).

    POST   /api/v1/astudio/assistant  — session-scoped conversation
    DELETE /api/v1/astudio/assistant  — end the session instance

Session-scoped instance discipline mirrors the TASK-2517 testing surface
(``BotConfigTestHandler`` pattern): the ``AgentStudioAgent`` instance is
created once per caller session and reused across calls, keyed via the
session (not the ``BotManager`` — this agent is never registered into the
``AgentRegistry``, so instances live in a small per-app cache instead).

FEAT-605 W3.6 (C30): the session entry, the instance cache, the toolset, the
conversational identity (``chatbot_id``) and the ``user_id`` / ``session_id``
handed to ``ask`` are all partitioned by ``(tenant, user)``; a caller switching
tenants inside one login never reaches the other tenant's instance or history.

## Alias `AgentStudioAgent`

Re-exported from [`parrot.bots.studio.AgentStudioAgent`](API-Reference-parrot.bots.studio).

## Class `AssistantAskRequest`

``POST /astudio/assistant`` payload.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `use_byok` | `bool` | `True` |  |
| `key_source` | `Literal['server', 'byok'] \| None` | `None` |  |

## Alias `KeySourceRefusal`

Re-exported from [`parrot.handlers.studio.key_source.KeySourceRefusal`](API-Reference-parrot.handlers.studio.key_source).

## Class `Partition`

The assistant partition: compared as a tuple, never as a joined string (no ``:`` / ``-`` collisions).

``tenant`` is ``None`` only on a host with no scope resolver (a real tenant may be called ``"-"``).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `tenant` | `str \| None` |  |
| `user_id` | `str` |  |
| `key` | `str` | The session-mapping key: an unambiguous JSON encoding of the pair. |
| `chatbot_id` | `str` | Tenant-qualified conversational identity of the instance (``agent_studio:<tenant\|->``). |

## Attribute `SESSION_KEY`

## Class `StudioAssistantHandler`

``/api/v1/astudio/assistant`` — converse with the AgentStudio meta-agent.

### Method `StudioAssistantHandler.post`

`post()`

### Method `StudioAssistantHandler.delete`

Reset ONLY the caller's partition: pop its entry and retire that instance (cleaned once, after any ask).

`delete()`

## Alias `StudioBaseView`

Re-exported from [`parrot.handlers.studio._base.StudioBaseView`](API-Reference-parrot.handlers.studio._base).

## Alias `StudioError`

Re-exported from [`parrot.handlers.studio.models.StudioError`](API-Reference-parrot.handlers.studio.models).

## Alias `StudioTenantRequired`

Re-exported from [`parrot.handlers.studio.access.StudioTenantRequired`](API-Reference-parrot.handlers.studio.access).

## Alias `build_studio_client`

Re-exported from [`parrot.bots.studio.agent.build_studio_client`](API-Reference-parrot.bots.studio.agent).

## Alias `build_tool_scope`

Re-exported from [`parrot.handlers.studio.access.build_tool_scope`](API-Reference-parrot.handlers.studio.access).

## Alias `choose_key_source`

Re-exported from [`parrot.handlers.studio.key_source.choose_key_source`](API-Reference-parrot.handlers.studio.key_source).

## Function `cleanup_studio_assistants`

``on_cleanup`` hook: clean every cached assistant instance exactly once (every host mode).

`cleanup_studio_assistants(app: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  |  |

## Alias `key_source_choice_enabled`

Re-exported from [`parrot.handlers.studio.key_source.key_source_choice_enabled`](API-Reference-parrot.handlers.studio.key_source).

## Alias `resolve_user_api_key`

Re-exported from [`parrot.handlers.studio.byok.resolve_user_api_key`](API-Reference-parrot.handlers.studio.byok).

## Alias `studio_agent_provider`

Re-exported from [`parrot.bots.studio.agent.studio_agent_provider`](API-Reference-parrot.bots.studio.agent).

## Alias `studio_conversation_kwargs`

Re-exported from [`parrot.handlers.studio.conversation.studio_conversation_kwargs`](API-Reference-parrot.handlers.studio.conversation).

## Alias `with_request_caller`

Re-exported from [`parrot.handlers.caller_context.with_request_caller`](API-Reference-parrot.handlers.caller_context).
