# parrot.integrations.telegram.utils

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-integrations/src/parrot/integrations/telegram/utils.py)

Utility functions for Telegram bot message processing.

Provides helpers for extracting user queries from group messages.

## Function `extract_query_from_mention`

Extract the actual query from a mention or command message.

Strips the @bot_username and any leading /command from the message
to get the user's actual query text.

`extract_query_from_mention(message: Message, bot: Bot) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  | The Telegram message |
| `bot` | `Bot` |  | The aiogram Bot instance |

Returns: `str` — Cleaned query string with @mention and /command removed

## Function `get_user_display_name`

Get a display name for the message sender.

`get_user_display_name(message: Message) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |

Returns: `str`
