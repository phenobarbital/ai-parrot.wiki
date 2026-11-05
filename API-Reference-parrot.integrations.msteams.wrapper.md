# parrot.integrations.msteams.wrapper

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-integrations/src/parrot/integrations/msteams/wrapper.py)

MS Teams Agent Wrapper.

Connects MS Teams messages to AI-Parrot agents.

## Alias `Adapter`

Re-exported from [`parrot.integrations.msteams.adapter.Adapter`](ref:parrot.integrations.msteams.adapter).

## Alias `AuthRequiredPayload`

Re-exported from [`parrot.auth.credentials.AuthRequiredPayload`](ref:parrot.auth.credentials).

## Alias `AutoCollapsePolicy`

Re-exported from [`parrot.outputs.cards.AutoCollapsePolicy`](ref:parrot.outputs.cards).

## Alias `CardSpec`

Re-exported from [`parrot.outputs.cards.CardSpec`](ref:parrot.outputs.cards).

## Alias `CodeSection`

Re-exported from [`parrot.outputs.cards.CodeSection`](ref:parrot.outputs.cards).

## Class `DebugMemoryStorage`

### Method `DebugMemoryStorage.write`

`write(changes)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `changes` |  |  |  |

## Alias `EnvelopeRejected`

Re-exported from [`parrot.integrations.msteams.formdesigner_submit.EnvelopeRejected`](ref:parrot.integrations.msteams.formdesigner_submit).

## Attribute `FORMDESIGNER_API_BASE_PATH`

Type: `str`

## Alias `FormCache`

Re-exported from [`parrot.forms.FormCache`](ref:parrot.forms).

## Alias `FormDialogFactory`

Re-exported from [`parrot.integrations.msteams.dialogs.factory.FormDialogFactory`](ref:parrot.integrations.msteams.dialogs.factory).

## Alias `FormOrchestrator`

Re-exported from [`parrot.integrations.msteams.dialogs.orchestrator.FormOrchestrator`](ref:parrot.integrations.msteams.dialogs.orchestrator).

## Alias `FormSchema`

Re-exported from [`parrot.forms.FormSchema`](ref:parrot.forms).

## Alias `ImageEntry`

Re-exported from [`parrot.outputs.cards.ImageEntry`](ref:parrot.outputs.cards).

## Alias `ImageSection`

Re-exported from [`parrot.outputs.cards.ImageSection`](ref:parrot.outputs.cards).

## Alias `JiraOAuthManager`

Re-exported from [`parrot.auth.jira_oauth.JiraOAuthManager`](ref:parrot.auth.jira_oauth).

## Alias `MSTeamsAgentConfig`

Re-exported from [`parrot.integrations.msteams.models.MSTeamsAgentConfig`](ref:parrot.integrations.msteams.models).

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

## Alias `MSTeamsAuthStrategy`

Re-exported from [`parrot.integrations.msteams.auth.MSTeamsAuthStrategy`](ref:parrot.integrations.msteams.auth).

## Alias `MSTeamsCommandRouter`

Re-exported from [`parrot.integrations.msteams.commands.MSTeamsCommandRouter`](ref:parrot.integrations.msteams.commands).

## Alias `MSTeamsConversationRefStore`

Re-exported from [`parrot.integrations.msteams.connections.MSTeamsConversationRefStore`](ref:parrot.integrations.msteams.connections).

## Alias `MSTeamsPrincipalSource`

Re-exported from [`parrot.integrations.msteams.connections.MSTeamsPrincipalSource`](ref:parrot.integrations.msteams.connections).

## Alias `MSTeamsSessionStore`

Re-exported from [`parrot.integrations.msteams.auth.MSTeamsSessionStore`](ref:parrot.integrations.msteams.auth).

## Alias `MessageHandler`

Re-exported from [`parrot.integrations.msteams.handler.MessageHandler`](ref:parrot.integrations.msteams.handler).

## Alias `OAuth2ProviderRegistry`

Re-exported from [`parrot.auth.oauth2.registry.OAuth2ProviderRegistry`](ref:parrot.auth.oauth2.registry).

## Alias `PICKER_ACTION_KEY`

Re-exported from [`parrot.integrations.msteams.formdesigner_cards.PICKER_ACTION_KEY`](ref:parrot.integrations.msteams.formdesigner_cards).

## Alias `ParsedResponse`

Re-exported from [`parrot.integrations.parser.ParsedResponse`](ref:parrot.integrations.parser).

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](ref:parrot.auth.permission).

## Alias `RecentActivityCache`

Re-exported from [`parrot.integrations.msteams.formdesigner_submit.RecentActivityCache`](ref:parrot.integrations.msteams.formdesigner_submit).

## Alias `SessionFileStore`

Re-exported from [`parrot.interfaces.file.session.SessionFileStore`](ref:parrot.interfaces.file.session).

## Alias `TableSection`

Re-exported from [`parrot.outputs.cards.TableSection`](ref:parrot.outputs.cards).

## Alias `TeamsConnector`

Re-exported from [`parrot.integrations.msteams.commands.connect_commands.TeamsConnector`](ref:parrot.integrations.msteams.commands.connect_commands).

## Alias `TextSection`

Re-exported from [`parrot.outputs.cards.TextSection`](ref:parrot.outputs.cards).

## Alias `TokenExchangeClient`

Re-exported from [`parrot.auth.token_exchange.TokenExchangeClient`](ref:parrot.auth.token_exchange).

## Alias `UserContext`

Re-exported from [`parrot.auth.context.UserContext`](ref:parrot.auth.context).

## Alias `VoiceTranscriber`

Re-exported from [`parrot.integrations.msteams.voice.VoiceTranscriber`](ref:parrot.integrations.msteams.voice).

## Alias `VoiceTranscriberConfig`

Re-exported from [`parrot.integrations.msteams.voice.VoiceTranscriberConfig`](ref:parrot.integrations.msteams.voice).

## Alias `build_msteams_permission_context`

Re-exported from [`parrot.integrations.msteams.connections.build_msteams_permission_context`](ref:parrot.integrations.msteams.connections).

## Alias `build_reply_card`

Re-exported from [`parrot.integrations.msteams.formdesigner_submit.build_reply_card`](ref:parrot.integrations.msteams.formdesigner_submit).

## Alias `collect_auth_requirements`

Re-exported from [`parrot.auth.pending.collect_auth_requirements`](ref:parrot.auth.pending).

## Alias `device_code_card`

Re-exported from [`parrot.integrations.msteams.connections.device_code_card`](ref:parrot.integrations.msteams.connections).

## Alias `extract_answers`

Re-exported from [`parrot.integrations.msteams.formdesigner_submit.extract_answers`](ref:parrot.integrations.msteams.formdesigner_submit).

## Alias `get_or_create_connection_notifier`

Re-exported from [`parrot.integrations.msteams.connections.get_or_create_connection_notifier`](ref:parrot.integrations.msteams.connections).

## Alias `markdown_to_sections`

Re-exported from [`parrot.outputs.cards.markdown_to_sections`](ref:parrot.outputs.cards).

## Alias `parse_envelope`

Re-exported from [`parrot.integrations.msteams.formdesigner_submit.parse_envelope`](ref:parrot.integrations.msteams.formdesigner_submit).

## Alias `parse_response`

Re-exported from [`parrot.integrations.parser.parse_response`](ref:parrot.integrations.parser).

## Alias `post_submission`

Re-exported from [`parrot.integrations.msteams.formdesigner_submit.post_submission`](ref:parrot.integrations.msteams.formdesigner_submit).

## Alias `register_auth_commands`

Re-exported from [`parrot.integrations.msteams.commands.auth_commands.register_auth_commands`](ref:parrot.integrations.msteams.commands.auth_commands).

## Alias `register_connection_commands`

Re-exported from [`parrot.integrations.msteams.commands.connect_commands.register_connection_commands`](ref:parrot.integrations.msteams.commands.connect_commands).

## Alias `render`

Re-exported from [`parrot.outputs.cards.render`](ref:parrot.outputs.cards).

## Alias `resolve_submit_tenant`

Re-exported from [`parrot.integrations.msteams.formdesigner_submit.resolve_submit_tenant`](ref:parrot.integrations.msteams.formdesigner_submit).

## Alias `send_adaptive_card`

Re-exported from [`parrot.integrations.msteams.connections.send_adaptive_card`](ref:parrot.integrations.msteams.connections).

## Alias `verify_envelope`

Re-exported from [`parrot.integrations.msteams.formdesigner_submit.verify_envelope`](ref:parrot.integrations.msteams.formdesigner_submit).
