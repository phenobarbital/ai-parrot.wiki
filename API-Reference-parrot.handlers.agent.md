# parrot.handlers.agent

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/handlers/agent.py)

AgentTalk - HTTP Handler for Agent Conversations
=================================================
Provides a flexible HTTP interface for talking with agents/bots using the ask() method
with support for multiple output modes and MCP server integration.

## Alias `AIMessage`

Re-exported from [`parrot.models.responses.AIMessage`](API-Reference-parrot.models.responses).

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Alias `AfterToolCallEvent`

Re-exported from [`parrot.core.events.lifecycle.AfterToolCallEvent`](API-Reference-parrot.core.events.lifecycle).

## Alias `AgentResponse`

Re-exported from [`parrot.models.responses.AgentResponse`](API-Reference-parrot.models.responses).

## Class `AgentTalk`

AgentTalk Handler - Universal agent conversation interface.

Features:
- POST to /api/v1/agents/chat/{agent_id} to interact with agents
- PATCH to /api/v1/agents/chat/{agent_id} to configure tools/MCP servers
- Uses BotManager to retrieve the agent
- Supports multiple output formats (JSON, HTML, Markdown, Terminal)
- Session-scoped ToolManager: PATCH persists tools under '{agent_id}_tool_manager'
- POST temporarily swaps user's ToolManager onto the agent and restores it after
- Leverages OutputMode for consistent formatting
- Session-based conversation management

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `user_objects_handler` | `UserObjectsHandler` | Lazy-initialized UserObjectsHandler for session-scoped managers. |

### Method `AgentTalk.post_init`

`post_init(*args, **kwargs)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

### Method `AgentTalk.post`

POST handler for agent interaction. PBAC-guarded via requires_permission.

Endpoint: POST /api/v1/agents/chat/{agent_id}

Access is checked against PBAC policies for ``agent:chat`` action.
If PBAC is not configured, access is allowed (backward compatible).

Request body::

    {
        "agent_name": "my_agent",
        "query": "What is the weather like?",
        "session_id": "optional-session-id",
        "user_id": "optional-user-id",
        "stream": false,
        "output_mode": "json|html|markdown|terminal|default",
        "search_type": "similarity",
        "use_vector_context": true,
        "format_kwargs": {
            "show_metadata": true,
            "show_sources": true
        }
    }

If the user's session contains a ToolManager (configured via PATCH),
it will temporarily replace the agent's built-in ToolManager for the
duration of this request and be restored afterwards.

.. deprecated::
    Passing ``tools``, ``mcp_servers``, or ``tool_config`` inline in
    POST is deprecated.  Use ``PATCH /api/v1/agents/chat/{agent_id}``
    to configure tools and MCP servers instead.

Returns:
- JSON response if output_mode is 'json' or Accept header is application/json
- HTML page if output_mode is 'html' or Accept header is text/html
- Markdown/plain text otherwise
- When ``stream=true``: HTTP chunked ``text/plain`` response.  Text
  chunks arrive progressively; the final chunk (after a ``\n\x00``
  separator) is a JSON object with the AIMessage metadata envelope.
- ``stream_format`` (``"chunked"`` default | ``"sse"``, case-insensitive) or
  ``Accept: text/event-stream`` selects Server-Sent Events (``X-Parrot-Stream: sse``) with the events
  chunk, tool_event, message, auth_required, suggestions, done / error; the body field wins; any other
  value → HTTP 400.

`post()`

### Method `AgentTalk.patch`

PATCH /api/v1/agents/chat/{agent_id} — configure dataset contexts and tools.

A body containing only dataset-context keys uses the ``agent:chat``
PBAC action. Tool configuration, mixed, and refresh requests use
``agent:configure``. If PBAC is not configured, access is allowed.

Tool configuration request body::

    {
        "tools": [...],
        "mcp_servers": [
            {
                "name": "weather_api",
                "url": "https://api.example.com/mcp",
                "auth_type": "api_key",
                "auth_config": {"api_key": "xxx"},
                "headers": {"User-Agent": "AI-Parrot/1.0"}
            }
        ]
    }

The resulting ``ToolManager`` is stored in the user's session under
the key ``{agent_id}_tool_manager`` and will be used by subsequent
POST requests for this agent.

Dataset-context keys are ``dataset_context`` and ``query_slugs``. If
no recognized configuration keys are present, the existing
``refresh_data`` logic runs.

`patch()`

### Method `AgentTalk.put`

PUT /api/v1/agents/chat/{agent_id}

Uploads data (Excel) or adds queries (slug) to the agent.

`put()`

### Method `AgentTalk.get`

GET /api/v1/agents/chat/

Returns information about the AgentTalk endpoint.

`get()`

### Method `AgentTalk.debug_agent`

`debug_agent(agent)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` |  |  |  |

## Alias `AgentTalkCorsMixin`

Re-exported from [`parrot.handlers.agenttalk_cors.AgentTalkCorsMixin`](API-Reference-parrot.handlers.agenttalk_cors).

## Alias `AuthRequiredEnvelope`

Re-exported from [`parrot.auth.oauth2.models.AuthRequiredEnvelope`](API-Reference-parrot.auth.oauth2.models).

## Alias `AuthRequiredPayload`

Re-exported from [`parrot.auth.credentials.AuthRequiredPayload`](API-Reference-parrot.auth.credentials).

## Alias `AuthorizationRequired`

Re-exported from [`parrot.auth.exceptions.AuthorizationRequired`](API-Reference-parrot.auth.exceptions).

## Alias `BeforeToolCallEvent`

Re-exported from [`parrot.core.events.lifecycle.BeforeToolCallEvent`](API-Reference-parrot.core.events.lifecycle).

## Alias `BotManager`

Re-exported from [`parrot.manager.BotManager`](API-Reference-parrot.manager).

## Alias `CONTEXT_NAME_PATTERN`

Re-exported from [`parrot.tools.dataset_manager.config.CONTEXT_NAME_PATTERN`](API-Reference-parrot.tools.dataset_manager.config).

## Alias `CredentialRequired`

Re-exported from [`parrot.auth.credentials.CredentialRequired`](API-Reference-parrot.auth.credentials).

## Alias `DatasetContextRequest`

Re-exported from [`parrot.models.datasets.DatasetContextRequest`](API-Reference-parrot.models.datasets).

## Alias `DatasetPolicyError`

Re-exported from [`parrot.handlers.dataset_policy.DatasetPolicyError`](API-Reference-parrot.handlers.dataset_policy).

## Alias `HitlAuditUnavailable`

Re-exported from [`parrot.human.journal.HitlAuditUnavailable`](API-Reference-parrot.human.journal).

## Alias `HitlMessageContext`

Re-exported from [`parrot.human.ingress.HitlMessageContext`](API-Reference-parrot.human.ingress).

## Alias `HumanInteractionInterrupt`

Re-exported from [`parrot.core.exceptions.HumanInteractionInterrupt`](API-Reference-parrot.core.exceptions).

## Alias `HydrationUnavailableError`

Re-exported from [`parrot.memory.hydration.HydrationUnavailableError`](API-Reference-parrot.memory.hydration).

## Alias `KEEPALIVE_SECONDS`

Re-exported from [`parrot.handlers.connection_events.KEEPALIVE_SECONDS`](API-Reference-parrot.handlers.connection_events).

## Alias `MCPServerConfig`

Re-exported from [`parrot.mcp.integration.MCPServerConfig`](API-Reference-parrot.mcp.integration).

## Alias `OutputFormatter`

Re-exported from [`parrot.outputs.OutputFormatter`](API-Reference-parrot.outputs).

## Alias `OutputMode`

Re-exported from [`parrot.outputs.OutputMode`](API-Reference-parrot.outputs).

## Alias `POLICY_ERROR_MESSAGE`

Re-exported from [`parrot.handlers.dataset_policy.POLICY_ERROR_MESSAGE`](API-Reference-parrot.handlers.dataset_policy).

## Class `PausedEnvelope`

HTTP-200 structured reply returned by AgentTalk when a SUSPEND tool raises
HumanInteractionInterrupt.

Modelled on AuthRequiredEnvelope — the frontend detects ``status == "paused"``
and renders the appropriate HITL widget for the interaction type.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `status` | `str` | `'paused'` | Discriminator literal — always ``"paused"``. |
| `turn_id` | `str` |  | Correlation ID wrapping interaction_id (shared with resume path). |
| `interaction_id` | `str` |  | UUID of the pending HumanInteraction in Redis. |
| `interaction_type` | `str` |  | Interaction type string (e.g. ``"single_choice"``). |
| `question` | `str` |  | The question posed to the human. |
| `context` | `Optional[str]` | `None` | Optional short background shown above the question. |
| `options` | `Optional[list]` | `None` | For choice-type interactions — list of option dicts. |
| `form_schema` | `Optional[Dict[str, Any]]` | `None` | For form-type interactions — JSON Schema dict. |
| `default_response` | `Any` | `None` | Default value if the human does not respond in time. |
| `deadline` | `Optional[str]` | `None` | ISO-8601 absolute expiry derived from the interaction TTL. |
| `source_agent` | `Optional[str]` | `None` | Name of the agent that raised the interrupt. |
| `delivery_id` | `str \| None` | `None` |  |

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Alias `SafeUploadMixin`

Re-exported from [`parrot.handlers.uploads.SafeUploadMixin`](API-Reference-parrot.handlers.uploads).

## Alias `ScopedBotEntry`

Re-exported from [`parrot.manager.scoped.ScopedBotEntry`](API-Reference-parrot.manager.scoped).

## Alias `SessionDeletedError`

Re-exported from [`parrot.memory.hydration.SessionDeletedError`](API-Reference-parrot.memory.hydration).

## Alias `ToolCallFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.ToolCallFailedEvent`](API-Reference-parrot.core.events.lifecycle).

## Alias `ToolManager`

Re-exported from [`parrot.tools.manager.ToolManager`](API-Reference-parrot.tools.manager).

## Alias `ToolkitConfigService`

Re-exported from [`parrot.handlers.toolkit_persistence.ToolkitConfigService`](API-Reference-parrot.handlers.toolkit_persistence).

## Alias `UnknownDatasetContextError`

Re-exported from [`parrot.handlers.user_objects.UnknownDatasetContextError`](API-Reference-parrot.handlers.user_objects).

## Alias `UserContext`

Re-exported from [`parrot.auth.context.UserContext`](API-Reference-parrot.auth.context).

## Alias `UserObjectsHandler`

Re-exported from [`parrot.handlers.user_objects.UserObjectsHandler`](API-Reference-parrot.handlers.user_objects).

## Alias `WebSearchAgent`

Re-exported from [`parrot.bots.search.WebSearchAgent`](API-Reference-parrot.bots.search).

## Alias `agent_tooling_ref`

Re-exported from [`parrot.tools.spec.agent_tooling_ref`](API-Reference-parrot.tools.spec).

## Alias `brain_admin_grant`

Re-exported from [`parrot.memory.dream.models.brain_admin_grant`](API-Reference-parrot.memory.dream.models).

## Alias `collect_auth_requirements`

Re-exported from [`parrot.auth.pending.collect_auth_requirements`](API-Reference-parrot.auth.pending).

## Alias `current_turn_recorder`

Re-exported from [`parrot.observability.turn.current_turn_recorder`](API-Reference-parrot.observability.turn).

## Alias `current_turn_tracker`

Re-exported from [`parrot.auth.retry_safety.current_turn_tracker`](API-Reference-parrot.auth.retry_safety).

## Alias `enforce_agent_talk_rate_limit`

Re-exported from [`parrot.handlers.agent_rate_limit.enforce_agent_talk_rate_limit`](API-Reference-parrot.handlers.agent_rate_limit).

## Alias `filter_datasets_for_request`

Re-exported from [`parrot.handlers.dataset_policy.filter_datasets_for_request`](API-Reference-parrot.handlers.dataset_policy).

## Alias `find_public_error`

Re-exported from [`parrot.exceptions.find_public_error`](API-Reference-parrot.exceptions).

## Alias `get_global_registry`

Re-exported from [`parrot.core.events.lifecycle.get_global_registry`](API-Reference-parrot.core.events.lifecycle).

## Alias `get_scope_resolver`

Re-exported from [`parrot.handlers.scope.get_scope_resolver`](API-Reference-parrot.handlers.scope).

## Alias `get_toolkit_owner`

Re-exported from [`parrot.tools.manager.get_toolkit_owner`](API-Reference-parrot.tools.manager).

## Alias `hitl_message_scope`

Re-exported from [`parrot.human.ingress.hitl_message_scope`](API-Reference-parrot.human.ingress).

## Alias `hydrate_params`

Re-exported from [`parrot.tools.spec.hydrate_params`](API-Reference-parrot.tools.spec).

## Alias `in_turn_scope`

Re-exported from [`parrot.core.events.lifecycle.turn_scope.in_turn_scope`](API-Reference-parrot.core.events.lifecycle.turn_scope).

## Alias `lifecycle_turn_scope`

Re-exported from [`parrot.core.events.lifecycle.turn_scope.turn_scope`](API-Reference-parrot.core.events.lifecycle.turn_scope).

## Alias `local_attributes`

Re-exported from [`parrot.tools.context_bound.local_attributes`](API-Reference-parrot.tools.context_bound).

## Alias `permission_context_for`

Re-exported from [`parrot.handlers.caller_context.permission_context_for`](API-Reference-parrot.handlers.caller_context).

## Alias `reset_current_web_session`

Re-exported from [`parrot.handlers.web_hitl.reset_current_web_session`](API-Reference-parrot.handlers.web_hitl).

## Alias `resolve_request_tenant`

Re-exported from [`parrot.handlers.scope.resolve_request_tenant`](API-Reference-parrot.handlers.scope).

## Alias `resolve_user_id`

Re-exported from [`parrot.auth.session_identity.resolve_user_id`](API-Reference-parrot.auth.session_identity).

## Alias `restrict_llm_override`

Re-exported from [`parrot.handlers.client_input.restrict_llm_override`](API-Reference-parrot.handlers.client_input).

## Alias `retrieve_vault_credential`

Re-exported from [`parrot.security.vault_utils.retrieve_vault_credential`](API-Reference-parrot.security.vault_utils).

## Alias `sanitize_search_params`

Re-exported from [`parrot.handlers.client_input.sanitize_search_params`](API-Reference-parrot.handlers.client_input).

## Alias `set_current_web_session`

Re-exported from [`parrot.handlers.web_hitl.set_current_web_session`](API-Reference-parrot.handlers.web_hitl).

## Alias `tool_manager_targets`

Re-exported from [`parrot.tools.context_bound.tool_manager_targets`](API-Reference-parrot.tools.context_bound).

## Alias `track_turn`

Re-exported from [`parrot.auth.retry_safety.track_turn`](API-Reference-parrot.auth.retry_safety).

## Alias `with_request_caller`

Re-exported from [`parrot.handlers.caller_context.with_request_caller`](API-Reference-parrot.handlers.caller_context).
