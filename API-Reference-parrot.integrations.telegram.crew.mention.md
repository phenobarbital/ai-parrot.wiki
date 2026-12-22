# parrot.integrations.telegram.crew.mention

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-integrations/src/parrot/integrations/telegram/crew/mention.py)

MentionBuilder — utilities for constructing @mention strings.

Provides helper functions for building Telegram @mentions from
usernames, user IDs, and AgentCard instances. Used throughout
the crew transport for message addressing.

## Alias `AgentCard`

Re-exported from [`parrot.integrations.telegram.crew.agent_card.AgentCard`](API-Reference-parrot.integrations.telegram.crew.agent_card).

## Function `format_reply`

Format a response by prepending a mention to the text.

`format_reply(mention: str, text: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `mention` | `str` |  | The @mention string to prepend. |
| `text` | `str` |  | The response text body. |

Returns: `str` — Combined string with mention on the first line, followed by the text on a new line.

## Function `mention_from_card`

Build an @mention string from an AgentCard.

`mention_from_card(card: AgentCard) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `AgentCard` |  | The AgentCard to extract the username from. |

Returns: `str` — String in the format ``@username``.

## Function `mention_from_user_id`

Build a Telegram HTML deep-link mention from a user ID.

`mention_from_user_id(user_id: int, display_name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `int` |  | Telegram user ID. |
| `display_name` | `str` |  | Display name shown in the mention link. |

Returns: `str` — HTML anchor tag linking to the user via ``tg://user?id=``.

## Function `mention_from_username`

Build an @mention string from a Telegram username.

Idempotent: strips leading @ if already present.

`mention_from_username(username: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `username` | `str` |  | Telegram username, with or without leading @. |

Returns: `str` — String in the format ``@username``.
