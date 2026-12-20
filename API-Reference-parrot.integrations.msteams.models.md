# parrot.integrations.msteams.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-integrations/src/parrot/integrations/msteams/models.py)

Data models for MS Teams bot configuration.

## Alias `DEFAULT_ADAPTIVE_CARD_VERSION`

Re-exported from [`parrot.outputs.cards.spec.DEFAULT_ADAPTIVE_CARD_VERSION`](API-Reference-parrot.outputs.cards.spec).

## Alias `KnowledgeUploadConfig`

Re-exported from [`parrot.integrations.knowledge_upload.models.KnowledgeUploadConfig`](API-Reference-parrot.integrations.knowledge_upload.models).

## Class `MSTeamsAgentConfig`

Configuration for a single agent exposed via MS Teams.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `chatbot_id` | `str` |  |  |
| `client_id` | `Optional[str]` | `None` |  |
| `client_secret` | `Optional[str]` | `None` |  |
| `app_type` | `str` | `'MultiTenant'` |  |
| `app_tenantid` | `Optional[str]` | `None` |  |
| `kind` | `str` | `'msteams'` |  |
| `welcome_message` | `Optional[str]` | `None` |  |
| `commands` | `Dict[str, str]` | `dict()` |  |
| `dialog` | `Optional[Any]` | `None` |  |
| `forms_directory` | `Optional[str]` | `None` |  |
| `enable_group_mentions` | `bool` | `True` |  |
| `enable_group_commands` | `bool` | `True` |  |
| `allowed_conversation_ids` | `Optional[List[str]]` | `None` |  |
| `allowed_user_ids` | `Optional[List[str]]` | `None` |  |
| `knowledge_upload` | `KnowledgeUploadConfig` | `KnowledgeUploadConfig()` |  |
| `voice_config` | `Optional[VoiceTranscriberConfig]` | `None` |  |
| `adaptive_card_version` | `str` | `DEFAULT_ADAPTIVE_CARD_VERSION` |  |
| `jira_client_id` | `Optional[str]` | `None` |  |
| `jira_client_secret` | `Optional[str]` | `None` |  |
| `jira_redirect_uri` | `Optional[str]` | `None` |  |
| `formdesigner_allowed_hosts` | `Optional[List[str]]` | `None` |  |
| `formdesigner_submit_token` | `Optional[str]` | `None` |  |
| `formdesigner_submit_secret` | `Optional[str]` | `None` |  |
| `formdesigner_submit_timeout` | `float` | `15.0` |  |
| `formdesigner_api_base_path` | `str` | `'/api/v1'` |  |
| `formdesigner_allow_unsigned_submissions` | `bool` | `False` |  |
| `formdesigner_tenant_map` | `Optional[Dict[str, str]]` | `None` |  |
| `oauth_connection_name` | `Optional[str]` | `None` |  |
| `auth_required` | `bool` | `False` |  |
| `navigator_auth_url` | `Optional[str]` | `None` |  |
| `prefer_id_token` | `bool` | `True` |  |
| `formdesigner_mode` | `str` | `'remote'` |  |
| `formdesigner_base_url` | `Optional[str]` | `None` |  |
| `formdesigner_tenant` | `Optional[str]` | `None` |  |
| `formdesigner_public_url` | `Optional[str]` | `None` |  |
| `formdesigner_render_timeout` | `float` | `15.0` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Agent name. |
| `chatbot_id` | `str` |  | ID/name of the bot in BotManager. |
| `client_id` | `Optional[str]` | `None` | Microsoft App ID. |
| `client_secret` | `Optional[str]` | `None` | Microsoft App Password. |
| `app_type` | `str` | `'MultiTenant'` |  |
| `app_tenantid` | `Optional[str]` | `None` |  |
| `kind` | `str` | `'msteams'` | Integration type (msteams). |
| `welcome_message` | `Optional[str]` | `None` | Custom welcome message. |
| `commands` | `Dict[str, str]` | `field(default_factory=dict)` | Custom commands map. |
| `dialog` | `Optional[Any]` | `None` | Optional dialog configuration. |
| `forms_directory` | `Optional[str]` | `None` |  |
| `enable_group_mentions` | `bool` | `True` |  |
| `enable_group_commands` | `bool` | `True` |  |
| `allowed_conversation_ids` | `Optional[List[str]]` | `None` |  |
| `allowed_user_ids` | `Optional[List[str]]` | `None` |  |
| `knowledge_upload` | `KnowledgeUploadConfig` | `field(default_factory=KnowledgeUploadConfig)` |  |
| `voice_config` | `Optional[VoiceTranscriberConfig]` | `None` | Optional voice transcription configuration. |
| `adaptive_card_version` | `str` | `DEFAULT_ADAPTIVE_CARD_VERSION` |  |
| `jira_client_id` | `Optional[str]` | `None` |  |
| `jira_client_secret` | `Optional[str]` | `None` |  |
| `jira_redirect_uri` | `Optional[str]` | `None` |  |
| `formdesigner_allowed_hosts` | `Optional[List[str]]` | `None` |  |
| `formdesigner_submit_token` | `Optional[str]` | `None` |  |
| `formdesigner_submit_secret` | `Optional[str]` | `None` |  |
| `formdesigner_submit_timeout` | `float` | `15.0` |  |
| `formdesigner_api_base_path` | `str` | `'/api/v1'` |  |
| `formdesigner_allow_unsigned_submissions` | `bool` | `False` | Accept unsigned submit envelopes. DEVELOPMENT ONLY — logs a WARNING on every startup.  When False (the default) a bearer token without a signing secret is refused at construction: tenant/form_uid are client-supplied, so an unsigned envelope is unauthenticated routing forwarded under the bot's own credentials. |
| `formdesigner_tenant_map` | `Optional[Dict[str, str]]` | `None` | Azure AD tenant GUID -> FormDesigner tenant slug. A mapped GUID overrides the envelope's claim. |
| `oauth_connection_name` | `Optional[str]` | `None` |  |
| `auth_required` | `bool` | `False` |  |
| `navigator_auth_url` | `Optional[str]` | `None` |  |
| `prefer_id_token` | `bool` | `True` |  |
| `formdesigner_mode` | `str` | `'remote'` |  |
| `formdesigner_base_url` | `Optional[str]` | `None` |  |
| `formdesigner_tenant` | `Optional[str]` | `None` |  |
| `formdesigner_public_url` | `Optional[str]` | `None` |  |
| `formdesigner_render_timeout` | `float` | `15.0` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `APP_ID` | `str` |  |
| `APP_PASSWORD` | `str` |  |
| `APP_TYPE` | `str` |  |
| `APP_TENANTID` | `Optional[str]` |  |
| `voice_enabled` | `bool` | Check if voice transcription is enabled. |

### Method `MSTeamsAgentConfig.from_dict`

Create config from dictionary.

`from_dict(name: str, data: Dict[str, Any]) -> MSTeamsAgentConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `data` | `Dict[str, Any]` |  |  |

Returns: `MSTeamsAgentConfig`

## Class `UnsignedSubmitConfigError`

The FormDesigner Teams branch has a bearer token but no signing secret.

## Alias `VoiceTranscriberConfig`

Re-exported from [`parrot.integrations.msteams.voice.models.VoiceTranscriberConfig`](API-Reference-parrot.integrations.msteams.voice.models).

## Attribute `logger`
