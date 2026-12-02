# parrot.integrations.telegram.filters

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-integrations/src/parrot/integrations/telegram/filters.py)

Custom aiogram filters for Telegram bot message handling.

Provides filters for detecting bot mentions in group messages.

## Class `BotMentionedFilter`

Filter that matches messages where the bot is @mentioned.

Works by checking:
1. Message entities for 'mention' type matching the bot username
2. Message text containing @bot_username (fallback)

## Class `CommandInGroupFilter`

Filter that matches commands directed at this bot in groups.

Handles both:
- /command (standard command)
- /command@bot_username (command explicitly for this bot)

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `str` |  |  |
