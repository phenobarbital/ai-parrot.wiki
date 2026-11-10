# parrot.integrations.telegram.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-integrations/src/parrot/integrations/telegram/models.py)

Data models for Telegram bot configuration.

## Alias `KnowledgeUploadConfig`

Re-exported from [`parrot.integrations.knowledge_upload.models.KnowledgeUploadConfig`](API-Reference-parrot.integrations.knowledge_upload.models).

## Class `PostAuthAction`

Configuration for a secondary authentication action to chain after
primary authentication (e.g., Jira OAuth2 3LO after BasicAuth).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` |  |  |
| `required` | `bool` | `False` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` |  | Name of the secondary auth provider (e.g., "jira",       "confluence", "github"). Must match a registered       ``PostAuthProvider`` at runtime. |
| `required` | `bool` | `False` | If True, failure of this secondary auth rolls back the       primary authentication session. If False (default), the       primary session remains authenticated even on failure. |

## Class `TelegramAgentConfig`

Configuration for a single agent exposed via Telegram.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `chatbot_id` | `str` |  |  |
| `bot_token` | `Optional[str]` | `None` |  |
| `allowed_chat_ids` | `Optional[List[int]]` | `None` |  |
| `welcome_message` | `Optional[str]` | `None` |  |
| `system_prompt_override` | `Optional[str]` | `None` |  |
| `tenant` | `Optional[str]` | `None` |  |
| `kind` | `str` | `'telegram'` |  |
| `commands` | `Dict[str, str]` | `dict()` |  |
| `enable_group_mentions` | `bool` | `True` |  |
| `enable_group_commands` | `bool` | `True` |  |
| `reply_in_thread` | `bool` | `True` |  |
| `enable_channel_posts` | `bool` | `False` |  |
| `register_menu` | `bool` | `True` |  |
| `enable_attachments` | `bool` | `True` |  |
| `auth_url` | `Optional[str]` | `None` |  |
| `login_page_url` | `Optional[str]` | `None` |  |
| `enable_login` | `bool` | `True` |  |
| `use_html` | `bool` | `False` |  |
| `force_authentication` | `bool` | `False` |  |
| `auth_method` | `str` | `'basic'` |  |
| `auth_methods` | `List[str]` | `list()` |  |
| `auth_open_mode` | `str` | `'webview'` |  |
| `public_base_url` | `Optional[str]` | `None` |  |
| `oauth2_provider` | `str` | `'google'` |  |
| `oauth2_client_id` | `Optional[str]` | `None` |  |
| `oauth2_client_secret` | `Optional[str]` | `None` |  |
| `oauth2_scopes` | `Optional[List[str]]` | `None` |  |
| `oauth2_redirect_uri` | `Optional[str]` | `None` |  |
| `azure_auth_url` | `Optional[str]` | `None` |  |
| `google_auth_url` | `Optional[str]` | `None` |  |
| `voice_config` | `Optional[VoiceTranscriberConfig]` | `None` |  |
| `post_auth_actions` | `List[PostAuthAction]` | `list()` |  |
| `connection_providers` | `Optional[List[str]]` | `None` |  |
| `singleton_agent` | `bool` | `True` |  |
| `agent_timeout` | `float` | `120.0` |  |
| `max_document_size_mb` | `int` | `20` |  |
| `knowledge_upload` | `KnowledgeUploadConfig` | `KnowledgeUploadConfig()` |  |
| `enable_reply_context` | `bool` | `True` |  |
| `suggestion_buttons` | `bool` | `False` |  |
| `suggestion_button_ttl_s` | `int` | `86400` |  |
| `operator_chat_ids` | `Optional[List[int]]` | `None` |  |
| `enable_operator_commands` | `bool` | `True` |  |
| `tts_enabled` | `bool` | `False` |  |
| `tts_backend` | `str` | `'google'` |  |
| `tts_voice` | `Optional[str]` | `None` |  |
| `reply_in_kind` | `bool` | `True` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Agent name (used as key in YAML and for env var fallback). |
| `chatbot_id` | `str` |  | ID/name of the bot in BotManager (used with get_bot()). |
| `bot_token` | `Optional[str]` | `None` | Telegram bot token. If not provided, reads from        {NAME}_TELEGRAM_TOKEN environment variable. |
| `allowed_chat_ids` | `Optional[List[int]]` | `None` | Optional list of chat IDs that can use this bot.               If None, the bot is accessible to all chats. |
| `welcome_message` | `Optional[str]` | `None` | Custom message sent when user issues /start command. |
| `system_prompt_override` | `Optional[str]` | `None` | Override the agent's default system prompt. |
| `tenant` | `Optional[str]` | `None` | Static per-bot tenant used for per-tenant skills. |
| `kind` | `str` | `'telegram'` |  |
| `commands` | `Dict[str, str]` | `field(default_factory=dict)` | Custom commands that map to agent methods.       Format: {"command_name": "agent_method_name"}       E.g.:   {"report": "generate_report"} |
| `enable_group_mentions` | `bool` | `True` | Allow bot to respond to @mentions in groups. |
| `enable_group_commands` | `bool` | `True` | Allow bot to respond to /ask command in groups. |
| `reply_in_thread` | `bool` | `True` | Reply as thread to original message in groups. |
| `enable_channel_posts` | `bool` | `False` | Allow bot to process channel posts with @mentions. |
| `register_menu` | `bool` | `True` |  |
| `enable_attachments` | `bool` | `True` |  |
| `auth_url` | `Optional[str]` | `None` |  |
| `login_page_url` | `Optional[str]` | `None` |  |
| `enable_login` | `bool` | `True` |  |
| `use_html` | `bool` | `False` |  |
| `force_authentication` | `bool` | `False` |  |
| `auth_method` | `str` | `'basic'` |  |
| `auth_methods` | `List[str]` | `field(default_factory=list)` |  |
| `auth_open_mode` | `str` | `'webview'` |  |
| `public_base_url` | `Optional[str]` | `None` |  |
| `oauth2_provider` | `str` | `'google'` |  |
| `oauth2_client_id` | `Optional[str]` | `None` |  |
| `oauth2_client_secret` | `Optional[str]` | `None` |  |
| `oauth2_scopes` | `Optional[List[str]]` | `None` |  |
| `oauth2_redirect_uri` | `Optional[str]` | `None` |  |
| `azure_auth_url` | `Optional[str]` | `None` |  |
| `google_auth_url` | `Optional[str]` | `None` |  |
| `voice_config` | `Optional[VoiceTranscriberConfig]` | `None` |  |
| `post_auth_actions` | `List[PostAuthAction]` | `field(default_factory=list)` |  |
| `connection_providers` | `Optional[List[str]]` | `None` |  |
| `singleton_agent` | `bool` | `True` |  |
| `agent_timeout` | `float` | `120.0` |  |
| `max_document_size_mb` | `int` | `20` |  |
| `knowledge_upload` | `KnowledgeUploadConfig` | `field(default_factory=KnowledgeUploadConfig)` |  |
| `enable_reply_context` | `bool` | `True` |  |
| `suggestion_buttons` | `bool` | `False` |  |
| `suggestion_button_ttl_s` | `int` | `86400` |  |
| `operator_chat_ids` | `Optional[List[int]]` | `None` | Allowlist of chat IDs permitted to run operator commands. Fail-closed: ``None`` (or empty) means NO chat is an operator. YAML values are coerced to ``int`` so quoted IDs work correctly. |
| `enable_operator_commands` | `bool` | `True` | Feature toggle — set ``False`` to skip registering all operator command handlers entirely. |
| `tts_enabled` | `bool` | `False` |  |
| `tts_backend` | `str` | `'google'` |  |
| `tts_voice` | `Optional[str]` | `None` |  |
| `reply_in_kind` | `bool` | `True` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `voice_enabled` | `bool` | Return True if voice transcription is configured and enabled. |

### Method `TelegramAgentConfig.from_dict`

Create config from dictionary (YAML parsed data).

`from_dict(name: str, data: Dict[str, Any]) -> TelegramAgentConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `data` | `Dict[str, Any]` |  |  |

Returns: `TelegramAgentConfig`

## Class `TelegramBotsConfig`

Root configuration for all Telegram bots.

Loaded from {ENV_DIR}/telegram_bots.yaml.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agents` | `Dict[str, TelegramAgentConfig]` | `dict()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agents` | `Dict[str, TelegramAgentConfig]` | `field(default_factory=dict)` |  |

### Method `TelegramBotsConfig.from_dict`

Create config from dictionary (YAML parsed data).

`from_dict(data: Dict[str, Any]) -> TelegramBotsConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `TelegramBotsConfig`

### Method `TelegramBotsConfig.validate`

Validate configuration and return list of errors.

Iterates over every agent and checks:
- Required fields (chatbot_id, bot_token).
- Per-method requirements for every entry in auth_methods:
  - ``"oauth2"`` → oauth2_client_id + oauth2_client_secret required.
  - ``"azure"``  → azure_auth_url or auth_url required.
- Multi-auth constraint: when auth_methods has >= 2 entries,
  login_page_url must be set AND reference ``login_multi.html``.
- Soft warning for unknown post_auth_actions providers (unchanged).

`validate() -> List[str]`

Returns: `List[str]` — List of error message strings (empty when config is valid).

## Alias `VoiceTranscriberConfig`

Re-exported from [`parrot.voice.transcriber.VoiceTranscriberConfig`](API-Reference-parrot.voice.transcriber).

## Attribute `logger`
