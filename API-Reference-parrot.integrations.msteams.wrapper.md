# parrot.integrations.msteams.wrapper

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-integrations/src/parrot/integrations/msteams/wrapper.py)

MS Teams Agent Wrapper.

Connects MS Teams messages to AI-Parrot agents.

## Alias `Adapter`

Re-exported from [`parrot.integrations.msteams.adapter.Adapter`](API-Reference-parrot.integrations.msteams.adapter).

## Alias `AuthRequiredPayload`

Re-exported from [`parrot.auth.credentials.AuthRequiredPayload`](API-Reference-parrot.auth.credentials).

## Alias `AutoCollapsePolicy`

Re-exported from [`parrot.outputs.cards.AutoCollapsePolicy`](API-Reference-parrot.outputs.cards).

## Alias `CardRenderError`

Re-exported from [`parrot.outputs.cards.CardRenderError`](API-Reference-parrot.outputs.cards).

## Alias `CardSpec`

Re-exported from [`parrot.outputs.cards.CardSpec`](API-Reference-parrot.outputs.cards).

## Alias `CodeSection`

Re-exported from [`parrot.outputs.cards.CodeSection`](API-Reference-parrot.outputs.cards).

## Class `DebugMemoryStorage`

### Method `DebugMemoryStorage.write`

`write(changes)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `changes` |  |  |  |

## Alias `EnvelopeRejected`

Re-exported from [`parrot.integrations.msteams.formdesigner_submit.EnvelopeRejected`](API-Reference-parrot.integrations.msteams.formdesigner_submit).

## Attribute `FORMDESIGNER_API_BASE_PATH`

Type: `str`

## Alias `FormCache`

Re-exported from `parrot.forms.FormCache`.

## Alias `FormDialogFactory`

Re-exported from [`parrot.integrations.msteams.dialogs.factory.FormDialogFactory`](API-Reference-parrot.integrations.msteams.dialogs.factory).

## Alias `FormOrchestrator`

Re-exported from [`parrot.integrations.msteams.dialogs.orchestrator.FormOrchestrator`](API-Reference-parrot.integrations.msteams.dialogs.orchestrator).

## Alias `FormSchema`

Re-exported from `parrot.forms.FormSchema`.

## Alias `ImageEntry`

Re-exported from [`parrot.outputs.cards.ImageEntry`](API-Reference-parrot.outputs.cards).

## Alias `ImageSection`

Re-exported from [`parrot.outputs.cards.ImageSection`](API-Reference-parrot.outputs.cards).

## Alias `JiraOAuthManager`

Re-exported from [`parrot.auth.jira_oauth.JiraOAuthManager`](API-Reference-parrot.auth.jira_oauth).

## Alias `MSTeamsAgentConfig`

Re-exported from [`parrot.integrations.msteams.models.MSTeamsAgentConfig`](API-Reference-parrot.integrations.msteams.models).

## Class `MSTeamsAgentWrapper`

Wraps an Agent for MS Teams integration.

Features:
- Sends responses as Adaptive Cards with markdown support
- Handles images, documents, code blocks, and tables
- Supports rich formatting via ParsedResponse
- Automatic form detection when LLM calls request_form
- YAML-based form definitions
- Multi-step wizard dialogs
- Post-form tool execution

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `Any` |  |  |
| `config` | `MSTeamsAgentConfig` |  |  |
| `app` | `web.Application` |  |  |
| `forms_directory` | `Optional[str]` | `None` |  |
| `voice_config` | `Optional[VoiceTranscriberConfig]` | `None` |  |
| `oauth_manager` | `Optional[JiraOAuthManager]` | `None` |  |
| `connection_service_factory` | `Optional[Callable[[], Any]]` | `None` |  |

### Method `MSTeamsAgentWrapper.handle_request`

Handle incoming webhook requests.

`handle_request(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

### Method `MSTeamsAgentWrapper.on_turn`

Handle the turn. Application logic.

`on_turn(turn_context: TurnContext)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `TurnContext` |  |  |

### Method `MSTeamsAgentWrapper.on_message_activity`

Handle incoming messages including voice notes.

`on_message_activity(turn_context: TurnContext)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `TurnContext` |  |  |

### Method `MSTeamsAgentWrapper.on_members_added_activity`

Welcome new members.

`on_members_added_activity(members_added: list[ChannelAccount], turn_context: TurnContext)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `members_added` | `list[ChannelAccount]` |  |  |
| `turn_context` | `TurnContext` |  |  |

### Method `MSTeamsAgentWrapper.send_typing`

`send_typing(turn_context: TurnContext)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `TurnContext` |  |  |

### Method `MSTeamsAgentWrapper.close_formdesigner_client`

Close the shared outbound session (pattern: close_voice_transcriber).

`close_formdesigner_client() -> None`

### Method `MSTeamsAgentWrapper.close_voice_transcriber`

Close voice transcriber and release resources.

`close_voice_transcriber() -> None`

### Method `MSTeamsAgentWrapper.close_queued_commands`

Stop queued commands if this wrapper registered any.

`close_queued_commands() -> None`

## Alias `MSTeamsAuthStrategy`

Re-exported from [`parrot.integrations.msteams.auth.MSTeamsAuthStrategy`](API-Reference-parrot.integrations.msteams.auth).

## Alias `MSTeamsCommandRouter`

Re-exported from [`parrot.integrations.msteams.commands.MSTeamsCommandRouter`](API-Reference-parrot.integrations.msteams.commands).

## Alias `MSTeamsConversationRefStore`

Re-exported from [`parrot.integrations.msteams.connections.MSTeamsConversationRefStore`](API-Reference-parrot.integrations.msteams.connections).

## Alias `MSTeamsPrincipalSource`

Re-exported from [`parrot.integrations.msteams.connections.MSTeamsPrincipalSource`](API-Reference-parrot.integrations.msteams.connections).

## Alias `MSTeamsSessionStore`

Re-exported from [`parrot.integrations.msteams.auth.MSTeamsSessionStore`](API-Reference-parrot.integrations.msteams.auth).

## Alias `MessageHandler`

Re-exported from [`parrot.integrations.msteams.handler.MessageHandler`](API-Reference-parrot.integrations.msteams.handler).

## Alias `OAuth2ProviderRegistry`

Re-exported from [`parrot.auth.oauth2.registry.OAuth2ProviderRegistry`](API-Reference-parrot.auth.oauth2.registry).

## Alias `PICKER_ACTION_KEY`

Re-exported from [`parrot.integrations.msteams.formdesigner_cards.PICKER_ACTION_KEY`](API-Reference-parrot.integrations.msteams.formdesigner_cards).

## Alias `ParsedResponse`

Re-exported from [`parrot.integrations.parser.ParsedResponse`](API-Reference-parrot.integrations.parser).

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Alias `RecentActivityCache`

Re-exported from [`parrot.integrations.msteams.formdesigner_submit.RecentActivityCache`](API-Reference-parrot.integrations.msteams.formdesigner_submit).

## Alias `SessionFileStore`

Re-exported from [`parrot.interfaces.file.session.SessionFileStore`](API-Reference-parrot.interfaces.file.session).

## Attribute `TEAMS_MAX_CARD_BYTES`

Type: `int`

## Attribute `TEAMS_MAX_TEXT_BYTES`

Type: `int`

## Alias `TableSection`

Re-exported from [`parrot.outputs.cards.TableSection`](API-Reference-parrot.outputs.cards).

## Alias `TeamsConnector`

Re-exported from [`parrot.integrations.msteams.commands.connect_commands.TeamsConnector`](API-Reference-parrot.integrations.msteams.commands.connect_commands).

## Alias `TextSection`

Re-exported from [`parrot.outputs.cards.TextSection`](API-Reference-parrot.outputs.cards).

## Alias `TokenExchangeClient`

Re-exported from [`parrot.auth.token_exchange.TokenExchangeClient`](API-Reference-parrot.auth.token_exchange).

## Alias `UserContext`

Re-exported from [`parrot.auth.context.UserContext`](API-Reference-parrot.auth.context).

## Alias `VoiceTranscriber`

Re-exported from [`parrot.integrations.msteams.voice.VoiceTranscriber`](API-Reference-parrot.integrations.msteams.voice).

## Alias `VoiceTranscriberConfig`

Re-exported from [`parrot.integrations.msteams.voice.VoiceTranscriberConfig`](API-Reference-parrot.integrations.msteams.voice).

## Alias `build_msteams_permission_context`

Re-exported from [`parrot.integrations.msteams.connections.build_msteams_permission_context`](API-Reference-parrot.integrations.msteams.connections).

## Alias `build_reply_card`

Re-exported from [`parrot.integrations.msteams.formdesigner_submit.build_reply_card`](API-Reference-parrot.integrations.msteams.formdesigner_submit).

## Alias `collect_auth_requirements`

Re-exported from [`parrot.auth.pending.collect_auth_requirements`](API-Reference-parrot.auth.pending).

## Alias `device_code_card`

Re-exported from [`parrot.integrations.msteams.connections.device_code_card`](API-Reference-parrot.integrations.msteams.connections).

## Alias `extract_answers`

Re-exported from [`parrot.integrations.msteams.formdesigner_submit.extract_answers`](API-Reference-parrot.integrations.msteams.formdesigner_submit).

## Alias `get_or_create_connection_notifier`

Re-exported from [`parrot.integrations.msteams.connections.get_or_create_connection_notifier`](API-Reference-parrot.integrations.msteams.connections).

## Alias `markdown_to_sections`

Re-exported from [`parrot.outputs.cards.markdown_to_sections`](API-Reference-parrot.outputs.cards).

## Alias `parse_envelope`

Re-exported from [`parrot.integrations.msteams.formdesigner_submit.parse_envelope`](API-Reference-parrot.integrations.msteams.formdesigner_submit).

## Alias `parse_response`

Re-exported from [`parrot.integrations.parser.parse_response`](API-Reference-parrot.integrations.parser).

## Alias `post_submission`

Re-exported from [`parrot.integrations.msteams.formdesigner_submit.post_submission`](API-Reference-parrot.integrations.msteams.formdesigner_submit).

## Alias `register_auth_commands`

Re-exported from [`parrot.integrations.msteams.commands.auth_commands.register_auth_commands`](API-Reference-parrot.integrations.msteams.commands.auth_commands).

## Alias `register_connection_commands`

Re-exported from [`parrot.integrations.msteams.commands.connect_commands.register_connection_commands`](API-Reference-parrot.integrations.msteams.commands.connect_commands).

## Alias `render`

Re-exported from [`parrot.outputs.cards.render`](API-Reference-parrot.outputs.cards).

## Alias `render_text`

Re-exported from [`parrot.outputs.cards.render_text`](API-Reference-parrot.outputs.cards).

## Alias `resolve_submit_tenant`

Re-exported from [`parrot.integrations.msteams.formdesigner_submit.resolve_submit_tenant`](API-Reference-parrot.integrations.msteams.formdesigner_submit).

## Alias `send_adaptive_card`

Re-exported from [`parrot.integrations.msteams.connections.send_adaptive_card`](API-Reference-parrot.integrations.msteams.connections).

## Alias `verify_envelope`

Re-exported from [`parrot.integrations.msteams.formdesigner_submit.verify_envelope`](API-Reference-parrot.integrations.msteams.formdesigner_submit).
