# parrot.bots.chatbot

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/chatbot.py)

Foundational base of every Chatbot and Agent in ai-parrot.

## Alias `AbstractTool`

Re-exported from [`parrot.tools.AbstractTool`](API-Reference-parrot.tools).

## Alias `BaseBot`

Re-exported from [`parrot.bots.base.BaseBot`](API-Reference-parrot.bots.base).

## Alias `BotModel`

Re-exported from [`parrot.models.bots.BotModel`](API-Reference-parrot.models.bots).

## Class `Chatbot`

Represents an Bot (Chatbot, Agent) in Navigator.

This class is the base for all chatbots and agents in the ai-parrot framework.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `'Nav'` | Bot name |
| `system_prompt` | `str` | `None` | Custom system prompt |
| `human_prompt` | `str` | `None` | Custom human prompt |
| `from_database` | `bool` | `True` | Whether to load configuration from database |
| `tools` | `List[Union[str, AbstractTool]]` | `None` | List of tools for manual creation |
| `**kwargs` |  | `{}` | Additional configuration |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `confidence_threshold` | `float` |  |
| `documents_dir` | `Path` |  |
| `company_information` | `dict` |  |
| `available_tool_instances` | `Dict[str, Any]` |  |

### Method `Chatbot.configure`

Load configuration for this Chatbot.

`configure(app=None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` |  | `None` |  |

### Method `Chatbot.import_kb_class`

`import_kb_class(kb_path: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kb_path` | `str` |  |  |

### Method `Chatbot.from_manual_config`

Configure the bot manually without database dependency.

`from_manual_config() -> None`

### Method `Chatbot.bot_exists`

Check if the Chatbot exists in the Database.

`bot_exists(name: str = None, uuid: uuid.UUID = None) -> Union[BotModel, bool]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `None` |  |
| `uuid` | `uuid.UUID` | `None` |  |

Returns: `Union[BotModel, bool]`

### Method `Chatbot.from_database`

Load the Chatbot/Agent Configuration from the Database.
If the bot is not found, it will raise a ConfigError.

`from_database(bot: Union[BotModel, None] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot` | `Union[BotModel, None]` | `None` |  |

### Method `Chatbot.update_database_config`

Update bot configuration in database.

`update_database_config(**updates) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**updates` |  | `{}` | Configuration updates to apply |

Returns: `bool` — True if update was successful, False otherwise

### Method `Chatbot.save_to_database`

Save current bot configuration to database.

`save_to_database() -> bool`

Returns: `bool` — True if save was successful, False otherwise

### Method `Chatbot.get_configuration_summary`

Get a summary of the current bot configuration.

`get_configuration_summary() -> Dict[str, Any]`

Returns: `Dict[str, Any]` — Dict containing configuration summary

### Method `Chatbot.test_configuration`

Test the current bot configuration and return status.

`test_configuration() -> Dict[str, Any]`

Returns: `Dict[str, Any]` — Dict containing test results

### Method `Chatbot.reload_from_database`

Reload bot configuration from database.

`reload_from_database() -> bool`

Returns: `bool` — True if reload was successful, False otherwise

## Alias `DEFAULT_LLM_MODEL`

Re-exported from [`parrot.conf.DEFAULT_LLM_MODEL`](API-Reference-parrot.conf).

## Alias `KB_DEFAULT_MODEL`

Re-exported from [`parrot.conf.KB_DEFAULT_MODEL`](API-Reference-parrot.conf).

## Alias `UserdataConfig`

Re-exported from [`parrot.auth.session_profile.UserdataConfig`](API-Reference-parrot.auth.session_profile).

## Alias `default_dsn`

Re-exported from [`parrot.conf.default_dsn`](API-Reference-parrot.conf).

## Alias `get_model_recommendations`

Re-exported from [`parrot.embeddings.get_model_recommendations`](API-Reference-parrot.embeddings).
