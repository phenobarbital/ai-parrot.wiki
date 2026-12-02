# parrot.integrations.matrix.crew.mention

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-integrations/src/parrot/integrations/matrix/crew/mention.py)

Matrix mention parsing and formatting utilities.

Handles both plain-text ``@localpart`` mentions and Matrix HTML pill mentions
(``<a href="https://matrix.to/#/@user:server">name</a>``).

## Function `build_pill`

Build a Matrix "pill" HTML mention link.

Produces a clickable user mention compatible with Matrix clients that
support rich text (formatted_body).

`build_pill(mxid: str, display_name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `mxid` | `str` |  | Full Matrix ID (e.g. ``"@analyst:example.com"``). |
| `display_name` | `str` |  | Display name shown inside the pill link. |

Returns: `str` — HTML anchor element, e.g. ``'<a href="https://matrix.to/#/@analyst:example.com">Financial Analyst</a>'``

## Function `build_reply_content`

Build the ``m.relates_to`` content dict for a reply-to message.

Constructs the event content fragment needed to mark a Matrix message
as a threaded reply to an existing event.

`build_reply_content(text: str, reply_to_event_id: str) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Message body text. |
| `reply_to_event_id` | `str` |  | Event ID of the message being replied to. |

Returns: `dict` — Dict with ``body`` and ``m.relates_to`` keys suitable for inclusion in a Matrix event content.

## Function `format_reply`

Format a reply with the agent's identity prepended.

`format_reply(agent_mxid: str, display_name: str, text: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_mxid` | `str` |  | Full Matrix ID of the agent (e.g. ``"@analyst:server"``). |
| `display_name` | `str` |  | Human-readable display name of the agent. |
| `text` | `str` |  | Response text to format. |

Returns: `str` — Formatted string with the display name header followed by the text.

## Function `parse_mention`

Extract the agent localpart from a Matrix message body.

Handles two formats:
- Plain text: ``"@analyst what is AAPL?"`` → ``"analyst"``
- Matrix pill HTML:
  ``<a href="https://matrix.to/#/@analyst:server">analyst</a>``
  → ``"analyst"``

`parse_mention(body: str, server_name: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `body` | `str` |  | Message body (may be plain text or contain HTML pill markup). |
| `server_name` | `str` |  | Server domain name used to validate pill mentions. |

Returns: `Optional[str]` — The localpart (e.g. ``"analyst"``) or ``None`` if no valid mention was found.
