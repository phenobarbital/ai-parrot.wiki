# parrot.integrations.telegram.crew.config

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-integrations/src/parrot/integrations/telegram/crew/config.py)

Configuration models for TelegramCrewTransport.

Pydantic v2 models for configuring a multi-agent crew
in a Telegram supergroup.

## Class `CrewAgentEntry`

Configuration for a single agent in the crew.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `chatbot_id` | `str` |  | ID used to retrieve agent from BotManager |
| `bot_token` | `str` |  | Telegram Bot API token |
| `username` | `str` |  | Telegram bot username (without @) |
| `skills` | `List[dict]` |  | Agent skill descriptors |
| `tags` | `List[str]` |  | Classification tags |
| `accepts_files` | `List[str]` |  | File types the agent can receive |
| `emits_files` | `List[str]` |  | File types the agent can produce |
| `system_prompt_override` | `Optional[str]` | `None` | Override the agent's default system prompt |

## Class `TelegramCrewConfig`

Root configuration for a multi-agent crew in a Telegram supergroup.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `group_id` | `int` |  | Telegram supergroup chat ID |
| `coordinator_token` | `str` |  | Bot token for the coordinator bot |
| `coordinator_username` | `str` |  | Telegram username of the coordinator bot |
| `hitl_user_ids` | `List[int]` |  | Telegram user IDs of human operators |
| `agents` | `Dict[str, CrewAgentEntry]` |  | Map of agent name to agent configuration |
| `announce_on_join` | `bool` | `True` | Announce when an agent joins the crew |
| `update_pinned_registry` | `bool` | `True` | Maintain a pinned registry message |
| `reply_to_sender` | `bool` | `True` | Always @mention the sender in replies |
| `silent_tool_calls` | `bool` | `True` | Suppress tool call messages in the group |
| `typing_indicator` | `bool` | `True` | Show typing indicator while processing |
| `max_message_length` | `int` | `4000` | Max chars per message before chunking |
| `temp_dir` | `str` | `'/tmp/parrot_crew'` | Temp directory for file exchange |
| `max_file_size_mb` | `int` | `50` | Max file size in MB for document exchange |
| `allowed_mime_types` | `List[str]` | `['text/csv'` | Allowed MIME types for document exchange |

### Method `TelegramCrewConfig.cap_message_length`

Telegram messages are capped at 4096 characters.

`cap_message_length(v: int) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` | `int` |  |  |

Returns: `int`

### Method `TelegramCrewConfig.from_yaml`

Load configuration from a YAML file with ${ENV_VAR} substitution.

`from_yaml(path: str) -> TelegramCrewConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | Path to the YAML configuration file. |

Returns: `TelegramCrewConfig` — A validated TelegramCrewConfig instance.

Raises:

- `FileNotFoundError` — If the YAML file does not exist.
- `yaml.YAMLError` — If the YAML is malformed.
- `ValidationError` — If the data fails Pydantic validation.

## Attribute `logger`
