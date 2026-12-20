# parrot.integrations.whatsapp.handler

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-integrations/src/parrot/integrations/whatsapp/handler.py)

WhatsApp user session tracking.

Manages per-user conversation state and 24-hour messaging window tracking.

## Alias `ConversationMemory`

Re-exported from [`parrot.memory.ConversationMemory`](API-Reference-parrot.memory).

## Class `WhatsAppUserSession`

Per-user session tracking for WhatsApp conversations.

Tracks conversation memory, message timestamps (for 24h window),
and per-user metadata.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `phone_number` | `str` |  |  |
| `conversation_memory` | `Optional[ConversationMemory]` | `None` |  |
| `jid_server` | `Optional[str]` | `None` |  |
| `last_message_time` | `Optional[datetime]` | `None` |  |
| `message_count` | `int` | `0` |  |
| `metadata` | `Dict[str, Any]` | `dict()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `phone_number` | `str` |  | The user's WhatsApp phone number (wa_id). |
| `conversation_memory` | `Optional[ConversationMemory]` | `None` | InMemoryConversation instance for this user. |
| `jid_server` | `Optional[str]` | `None` |  |
| `last_message_time` | `Optional[datetime]` | `None` | Timestamp of the user's last incoming message (UTC). |
| `message_count` | `int` | `0` | Total messages received from this user. |
| `metadata` | `Dict[str, Any]` | `field(default_factory=dict)` | Arbitrary per-user metadata. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `is_within_24h_window` | `bool` | Check if the user's last message is within the 24-hour messaging window.  WhatsApp restricts free-form messages to 24 hours after the user's last message. Outside this window, only template messages can be sent. |

### Method `WhatsAppUserSession.touch`

Update last message time and increment counter.

`touch() -> None`
