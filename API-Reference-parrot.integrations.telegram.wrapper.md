# parrot.integrations.telegram.wrapper

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-integrations/src/parrot/integrations/telegram/wrapper.py)

Telegram Agent Wrapper.

Connects Telegram messages to AI-Parrot agents with per-chat conversation memory.
Supports:
- Direct messages (private chats)
- Group messages with @mentions
- Group commands (/ask)
- Channel posts (optional)

## Alias `AbstractAuthStrategy`

Re-exported from [`parrot.integrations.telegram.auth.AbstractAuthStrategy`](API-Reference-parrot.integrations.telegram.auth).

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Alias `AuthRequiredPayload`

Re-exported from [`parrot.auth.credentials.AuthRequiredPayload`](API-Reference-parrot.auth.credentials).

## Alias `AzureAuthStrategy`

Re-exported from [`parrot.integrations.telegram.auth.AzureAuthStrategy`](API-Reference-parrot.integrations.telegram.auth).

## Alias `BasicAuthStrategy`

Re-exported from [`parrot.integrations.telegram.auth.BasicAuthStrategy`](API-Reference-parrot.integrations.telegram.auth).

## Alias `BotMentionedFilter`

Re-exported from [`parrot.integrations.telegram.filters.BotMentionedFilter`](API-Reference-parrot.integrations.telegram.filters).

## Alias `BrowserLoginEntry`

Re-exported from [`parrot.integrations.telegram.browser_login.BrowserLoginEntry`](API-Reference-parrot.integrations.telegram.browser_login).

## Alias `BrowserVerificationError`

Re-exported from [`parrot.integrations.telegram.browser_login.BrowserVerificationError`](API-Reference-parrot.integrations.telegram.browser_login).

## Alias `BrowserVerifierUnavailableError`

Re-exported from [`parrot.integrations.telegram.browser_login.BrowserVerifierUnavailableError`](API-Reference-parrot.integrations.telegram.browser_login).

## Alias `CallbackContext`

Re-exported from [`parrot.integrations.telegram.callbacks.CallbackContext`](API-Reference-parrot.integrations.telegram.callbacks).

## Alias `CallbackRegistry`

Re-exported from [`parrot.integrations.telegram.callbacks.CallbackRegistry`](API-Reference-parrot.integrations.telegram.callbacks).

## Alias `CallbackResult`

Re-exported from [`parrot.integrations.telegram.callbacks.CallbackResult`](API-Reference-parrot.integrations.telegram.callbacks).

## Alias `CompositeAuthStrategy`

Re-exported from [`parrot.integrations.telegram.auth.CompositeAuthStrategy`](API-Reference-parrot.integrations.telegram.auth).

## Alias `ConversationMemory`

Re-exported from [`parrot.memory.ConversationMemory`](API-Reference-parrot.memory).

## Alias `GoogleAuthStrategy`

Re-exported from [`parrot.integrations.telegram.auth.GoogleAuthStrategy`](API-Reference-parrot.integrations.telegram.auth).

## Alias `IntegrationStateManager`

Re-exported from [`parrot.integrations.core.state.IntegrationStateManager`](API-Reference-parrot.integrations.core.state).

## Alias `MediaDownloadRefused`

Re-exported from [`parrot.integrations.media_download.MediaDownloadRefused`](API-Reference-parrot.integrations.media_download).

## Alias `OAuth2AuthStrategy`

Re-exported from [`parrot.integrations.telegram.auth.OAuth2AuthStrategy`](API-Reference-parrot.integrations.telegram.auth).

## Alias `OperatorCommandsMixin`

Re-exported from [`parrot.integrations.telegram.operator_commands.OperatorCommandsMixin`](API-Reference-parrot.integrations.telegram.operator_commands).

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Alias `PAGE_AUTH_METHODS`

Re-exported from [`parrot.integrations.telegram.browser_login.PAGE_AUTH_METHODS`](API-Reference-parrot.integrations.telegram.browser_login).

## Alias `ParsedResponse`

Re-exported from [`parrot.integrations.parser.ParsedResponse`](API-Reference-parrot.integrations.parser).

## Alias `PendingLoginAttempt`

Re-exported from [`parrot.integrations.telegram.post_auth_connection.PendingLoginAttempt`](API-Reference-parrot.integrations.telegram.post_auth_connection).

## Alias `PendingLoginCoordinator`

Re-exported from [`parrot.integrations.telegram.post_auth_connection.PendingLoginCoordinator`](API-Reference-parrot.integrations.telegram.post_auth_connection).

## Alias `PostAuthRegistry`

Re-exported from [`parrot.integrations.core.auth.post_auth.PostAuthRegistry`](API-Reference-parrot.integrations.core.auth.post_auth).

## Alias `Principal`

Re-exported from [`parrot.auth.principal.Principal`](API-Reference-parrot.auth.principal).

## Alias `SUGGESTION_PREFIX`

Re-exported from [`parrot.integrations.telegram.suggestion_buttons.SUGGESTION_PREFIX`](API-Reference-parrot.integrations.telegram.suggestion_buttons).

## Alias `SuggestionButtonStore`

Re-exported from [`parrot.integrations.telegram.suggestion_buttons.SuggestionButtonStore`](API-Reference-parrot.integrations.telegram.suggestion_buttons).

## Alias `TELEGRAM_WRAPPERS_APP_KEY`

Re-exported from [`parrot.integrations.telegram.browser_login.TELEGRAM_WRAPPERS_APP_KEY`](API-Reference-parrot.integrations.telegram.browser_login).

## Alias `TelegramAgentConfig`

Re-exported from [`parrot.integrations.telegram.models.TelegramAgentConfig`](API-Reference-parrot.integrations.telegram.models).

## Class `TelegramAgentWrapper`

Wraps an Agent/AgentCrew/AgentFlow for Telegram integration.

Manages:
- Per-chat conversation memory
- Message routing from Telegram to agent
- Response formatting for Telegram
- File/image handling

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `AbstractBot` |  |  |
| `bot` | `Bot` |  |  |
| `config` | `TelegramAgentConfig` |  |  |
| `agent_commands` | `list` | `None` |  |
| `app` | `Optional[web.Application]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `agent` |  | The AI-Parrot agent instance |
| `bot` |  | The aiogram Bot instance |
| `config` |  | Telegram configuration for this agent |
| `router` |  | aiogram Router with registered handlers |
| `conversations` | `Dict[int, ConversationMemory]` | Per-chat conversation memories |

### Method `TelegramAgentWrapper.get_bot_commands`

Build list of ``BotCommand`` for Telegram ``setMyCommands`` API.

Every entry is sanitized and duplicates are dropped so a single bad
definition (e.g. a docstring-derived description with newlines, or a
YAML command name with uppercase letters) cannot wipe out the entire
menu for this bot.

`get_bot_commands() -> list`

Returns: `list`

### Method `TelegramAgentWrapper.register_command_menu`

Publish this bot's command menu to Telegram (setMyCommands + chat menu button).

Idempotent and resilient: clears stale commands at the Default,
AllPrivateChats, and AllGroupChats scopes, then batch-registers the
full command list. Falls back to per-command registration when the
batch call returns a 400 (one malformed entry should not blank the
menu for everyone). Sets ``MenuButtonCommands`` so the menu button
appears in Telegram Desktop / mobile clients. All Telegram API errors
are caught, logged, and swallowed — a failure here must never abort
bot startup or polling.

`register_command_menu() -> None`

### Method `TelegramAgentWrapper.handle_start`

Handle /start command with welcome message.

`handle_start(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |

### Method `TelegramAgentWrapper.handle_clear`

Handle /clear command to reset conversation memory.

`handle_clear(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |

### Method `TelegramAgentWrapper.handle_help`

Handle /help command — briefing description with available options.

`handle_help(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |

### Method `TelegramAgentWrapper.handle_call`

Handle /call command to invoke an agent method.

`handle_call(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |

### Method `TelegramAgentWrapper.handle_whoami`

Handle /whoami — returns agent name and description.

`handle_whoami(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |

### Method `TelegramAgentWrapper.handle_commands`

Handle /commands — list all registered commands and functions.

`handle_commands(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |

### Method `TelegramAgentWrapper.handle_tool`

Handle /tool <name> [args] — invoke a tool by name.

`handle_tool(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |

### Method `TelegramAgentWrapper.handle_skill`

Handle /skill <name> [args] — invoke a skill by name.

Skills are behavioral instructions declared via ``SkillRegistryMixin``
(file-based and/or DB-backed). Invoking a skill loads its body and runs
the agent with that skill active so the instruction shapes the reply.

`handle_skill(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |

### Method `TelegramAgentWrapper.handle_function`

Handle /function <method> [key=val ...] — invoke agent method with kwargs.

`handle_function(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |

### Method `TelegramAgentWrapper.handle_question`

Handle /question <text> — pure LLM query without tools.

`handle_question(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |

### Method `TelegramAgentWrapper.handle_login`

Serialize browser authentication changes with confirmation publication.

`handle_login(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |

### Method `TelegramAgentWrapper.handle_logout`

Serialize browser authentication changes with confirmation publication.

`handle_logout(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |

### Method `TelegramAgentWrapper.handle_web_app_data`

Webview adapter that delegates primary authentication to the shared core.

`handle_web_app_data(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |

### Method `TelegramAgentWrapper.handle_message`

Process incoming text message and send agent response.

Steps:
1. Check authorization
2. Get/create conversation memory for this chat
3. Call agent.ask() with the message
4. Send response back to Telegram

`handle_message(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |

### Method `TelegramAgentWrapper.handle_group_ask`

Handle /ask command in group chats.

Strips the /ask command and processes the remaining query.

`handle_group_ask(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |

### Method `TelegramAgentWrapper.handle_group_mention`

Handle @mention in group chats.

Responds when the bot is explicitly mentioned.

`handle_group_mention(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |

### Method `TelegramAgentWrapper.handle_channel_mention`

Handle @mention in channel posts.

Note: Channel posts don't have a from_user by default.
The bot must be an admin of the channel.

`handle_channel_mention(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |

### Method `TelegramAgentWrapper.send_parsed_to_chat`

Deliver text and all attachments to a captured chat/topic/reply target.

Used when no aiogram ``Message`` is available (e.g. a background job
finishing after the command message was handled or deleted). Text is
sent in <=4096-character chunks with the same Markdown -> plain-text
fallback as ``_send_long_message``; every chunk, retry and attachment
carries the same forum topic and ``ReplyParameters``.

`send_parsed_to_chat(chat_id: int, parsed: ParsedResponse, *, message_thread_id: Optional[int] = None, reply_to_message_id: Optional[int] = None, prefix: str = '') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chat_id` | `int` |  | Target chat. |
| `parsed` | `ParsedResponse` |  | Parsed agent response. |
| `message_thread_id` | `Optional[int]` | `None` | Forum topic id, if the command came from a topic. |
| `reply_to_message_id` | `Optional[int]` | `None` | Original command message id to reply to. |
| `prefix` | `str` | `''` | Optional leading text. |

### Method `TelegramAgentWrapper.handle_photo`

Handle photo messages.

Downloads the image to a temp file and passes its path to the agent
via the ``attachments`` kwarg so downstream tools (e.g. JiraToolkit)
can reference the file.

`handle_photo(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |

### Method `TelegramAgentWrapper.handle_document`

Handle document messages — download and pass to agent.

Downloads the document to a temp file and passes its path to the agent
via the ``attachments`` kwarg (same pattern as ``handle_photo``).

`handle_document(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |

### Method `TelegramAgentWrapper.close`

Release resources held by the wrapper (call on shutdown).

`close() -> None`

### Method `TelegramAgentWrapper.handle_voice`

Handle voice note (ContentType.VOICE) and audio file (ContentType.AUDIO).

`handle_voice(message: Message) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |

### Method `TelegramAgentWrapper.send_interactive_message`

Send a proactive message with inline keyboard to a specific chat.

Used by agents for CRON-triggered notifications (not user-initiated).

`send_interactive_message(chat_id: int, text: str, keyboard: dict, parse_mode: str = 'Markdown') -> int | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chat_id` | `int` |  | Target Telegram chat ID. |
| `text` | `str` |  | Message text. |
| `keyboard` | `dict` |  | InlineKeyboardMarkup dict from build_inline_keyboard(). |
| `parse_mode` | `str` | `'Markdown'` | Parse mode for the text. |

Returns: `int | None` — Message ID of the sent message, or None on failure.

## Alias `TelegramUserSession`

Re-exported from [`parrot.integrations.telegram.auth.TelegramUserSession`](API-Reference-parrot.integrations.telegram.auth).

## Alias `UserContext`

Re-exported from [`parrot.auth.context.UserContext`](API-Reference-parrot.auth.context).

## Alias `VoiceSynthesizer`

Re-exported from [`parrot.voice.tts.synthesizer.VoiceSynthesizer`](API-Reference-parrot.voice.tts.synthesizer).

## Alias `VoiceTranscriber`

Re-exported from [`parrot.voice.transcriber.VoiceTranscriber`](API-Reference-parrot.voice.transcriber).

## Alias `allowed_media_hosts`

Re-exported from [`parrot.integrations.media_download.allowed_media_hosts`](API-Reference-parrot.integrations.media_download).

## Alias `build_suggestion_keyboard`

Re-exported from [`parrot.integrations.telegram.suggestion_buttons.build_suggestion_keyboard`](API-Reference-parrot.integrations.telegram.suggestion_buttons).

## Alias `ensure_navigator_browser_verifiers`

Re-exported from [`parrot.integrations.telegram.browser_verifiers.ensure_navigator_browser_verifiers`](API-Reference-parrot.integrations.telegram.browser_verifiers).

## Alias `extract_query_from_mention`

Re-exported from [`parrot.integrations.telegram.utils.extract_query_from_mention`](API-Reference-parrot.integrations.telegram.utils).

## Alias `get_browser_identity_verifier`

Re-exported from [`parrot.integrations.telegram.browser_login.get_browser_identity_verifier`](API-Reference-parrot.integrations.telegram.browser_login).

## Alias `get_or_create_browser_login_registry`

Re-exported from [`parrot.integrations.telegram.browser_login.get_or_create_browser_login_registry`](API-Reference-parrot.integrations.telegram.browser_login).

## Alias `local_attributes`

Re-exported from [`parrot.tools.context_bound.local_attributes`](API-Reference-parrot.tools.context_bound).

## Attribute `logger`

## Alias `new_browser_state`

Re-exported from [`parrot.integrations.telegram.browser_login.new_browser_state`](API-Reference-parrot.integrations.telegram.browser_login).

## Alias `parse_response`

Re-exported from [`parrot.integrations.parser.parse_response`](API-Reference-parrot.integrations.parser).

## Function `principal_for_session`

Return the Navigator principal for a finalized or persisted Telegram session.

`principal_for_session(session: TelegramUserSession, *, tenant_id: Optional[str] = None) -> Optional[Principal]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `TelegramUserSession` |  |  |
| `tenant_id` | `Optional[str]` | `None` |  |

Returns: `Optional[Principal]`

## Alias `set_active_skill`

Re-exported from [`parrot.skills.tenancy.set_active_skill`](API-Reference-parrot.skills.tenancy).

## Alias `telegram_chat_scope`

Re-exported from [`parrot.integrations.telegram.context.telegram_chat_scope`](API-Reference-parrot.integrations.telegram.context).

## Alias `temp_download`

Re-exported from [`parrot.integrations.media_download.temp_download`](API-Reference-parrot.integrations.media_download).

## Alias `tool_manager_targets`

Re-exported from [`parrot.tools.context_bound.tool_manager_targets`](API-Reference-parrot.tools.context_bound).
