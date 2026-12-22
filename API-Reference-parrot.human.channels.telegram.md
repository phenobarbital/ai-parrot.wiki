# parrot.human.channels.telegram

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-integrations/src/parrot/human/channels/telegram.py)

Telegram Human Channel for AI-Parrot HITL.

Uses aiogram v3 to send interactive messages (inline keyboards, polls)
to humans via Telegram private chat, and captures responses through
callback queries.

Security:
- All interactions are point-to-point (private chat only).
- Callback buttons use secure tokens (not raw interaction IDs).
- Tokens are single-use and bound to a specific human + interaction.
- Respondent identity is verified against the interaction's target_humans.

This channel is designed to work alongside the existing Telegram
integration (TelegramBotManager / TelegramAgentWrapper). It can
share the same aiogram Bot instance or use a dedicated one for HITL.

## Alias `ChannelRegistry`

Re-exported from [`parrot.human.channels.ChannelRegistry`](API-Reference-parrot.human.channels).

## Alias `ChoiceOption`

Re-exported from [`parrot.human.models.ChoiceOption`](API-Reference-parrot.human.models).

## Alias `CommentCallback`

Re-exported from [`parrot.human.channels.base.CommentCallback`](API-Reference-parrot.human.channels.base).

## Alias `ESCALATE_OPTION_KEY`

Re-exported from [`parrot.human.channels.base.ESCALATE_OPTION_KEY`](API-Reference-parrot.human.channels.base).

## Attribute `HAS_AIOGRAM`

## Alias `HitlAuditUnavailable`

Re-exported from [`parrot.human.journal.HitlAuditUnavailable`](API-Reference-parrot.human.journal).

## Alias `HumanChannel`

Re-exported from [`parrot.human.channels.base.HumanChannel`](API-Reference-parrot.human.channels.base).

## Alias `HumanInteraction`

Re-exported from [`parrot.human.models.HumanInteraction`](API-Reference-parrot.human.models).

## Alias `HumanResponse`

Re-exported from [`parrot.human.models.HumanResponse`](API-Reference-parrot.human.models).

## Alias `InteractionType`

Re-exported from [`parrot.human.models.InteractionType`](API-Reference-parrot.human.models).

## Alias `PromptState`

Re-exported from [`parrot.human.models.PromptState`](API-Reference-parrot.human.models).

## Class `TelegramHumanChannel`

Telegram channel for Human-in-the-Loop interactions.

Translates HumanInteraction objects into Telegram-native UI:
- Approval → Two inline buttons (✅ Approve / ❌ Reject)
- Single choice → Inline keyboard with one button per option
- Multi choice → Toggle buttons + Done button
- Free text → Text prompt, human replies with a message
- Poll → Telegram native poll (for consensus/voting)
- Form → Sequential text prompts (simplified in Telegram)

All callbacks use secure, single-use tokens stored in Redis
to prevent unauthorized responses and replay attacks.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot` | `Any` |  | aiogram Bot instance (can be shared with TelegramBotManager). |
| `redis` | `Any` |  | Async Redis client. |
| `token_ttl` | `int` | `86400` | TTL for callback tokens in seconds (default: 24h). |
| `parse_mode` | `str` | `'Markdown'` | Telegram message parse mode. |
| `voice_config` | `Optional[Any]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `comment_prompt_required` | `str` |  |
| `comment_prompt_optional` | `str` |  |
| `comment_skip_label` | `str` |  |
| `comment_recorded_ack` | `str` |  |
| `comment_reply_ttl` | `float` |  |
| `bot` | `Bot` |  |

### Method `TelegramHumanChannel.register_response_handler`

Register the manager's response callback.

`register_response_handler(callback: Callable[[HumanResponse], Awaitable[None]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `callback` | `Callable[[HumanResponse], Awaitable[None]]` |  |  |

### Method `TelegramHumanChannel.register_cancel_handler`

Register the manager's cancel callback (cancel_pending).

The callback is invoked as ``await callback(interaction_id, reason)``
where ``reason`` is ``"slash_cancel"`` for ``/cancel`` and
``"button_cancel"`` for the ✕ inline button.

`register_cancel_handler(callback: Callable[[str, str], Awaitable[bool]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `callback` | `Callable[[str, str], Awaitable[bool]]` |  |  |

### Method `TelegramHumanChannel.register_comment_handler`

Store the manager's ``attach_comment`` (soft-mode late reasons).

`register_comment_handler(callback: CommentCallback) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `callback` | `CommentCallback` |  |  |

### Method `TelegramHumanChannel.send_interaction`

Send an interaction to a human via Telegram private chat.

`send_interaction(interaction: HumanInteraction, recipient: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction` | `HumanInteraction` |  |  |
| `recipient` | `str` |  |  |

Returns: `bool`

### Method `TelegramHumanChannel.send_notification`

Send a simple text notification; ``False`` if Telegram did not accept it.

Comments are free text and can break Markdown entity parsing: on failure with a parse mode set,
retry once as plain text (FEAT-996 AC22).

`send_notification(recipient: str, message: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `recipient` | `str` |  |  |
| `message` | `str` |  |  |

Returns: `bool`

### Method `TelegramHumanChannel.cancel_interaction`

Cancel/withdraw an interaction by removing its keyboard.

Returns ``True`` when a tracked message was found and updated,
``False`` when nothing was tracked for ``interaction_id`` or the
Redis lookup itself raised.

`cancel_interaction(interaction_id: str, recipient: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `str` |  |  |
| `recipient` | `str` |  |  |

Returns: `bool`

### Method `TelegramHumanChannel.update_interaction`

Prune matching terminal delivery memory without replacing Telegram cards.

Telegram card replacement is unchanged, so this always returns False.
Only terminal states prune the in-memory delivery mapping, and only
when the stored mapping still points at the same delivery attempt — a
superseded (newer) delivery mapping is never removed by a stale pass.
A terminal state also releases a strict reason hold for the recipient.
Durable provenance in Redis is left untouched.

`update_interaction(interaction_id: str, recipient: str, *, delivery_id: Optional[str], state: PromptState, respondent: Optional[str] = None, decided_at: Optional[datetime] = None, comment: Optional[str] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `str` |  | Interaction the prompt belongs to. |
| `recipient` | `str` |  | Address the prompt was dispatched to. |
| `delivery_id` | `Optional[str]` |  | The delivery attempt that produced the prompt, when known. |
| `state` | `PromptState` |  | What the prompt must now show. |
| `respondent` | `Optional[str]` | `None` | Display name (or id) of who decided, for terminal states. |
| `decided_at` | `Optional[datetime]` | `None` | When the state was reached (UTC). |
| `comment` | `Optional[str]` | `None` | Deciding comment (unused: Telegram cards are not replaced). |

Returns: `bool` — ``False`` always: no Telegram card is edited here.

### Method `TelegramHumanChannel.close`

Release transcriber resources (call on bot shutdown).

`close() -> None`

## Alias `comment_requirement`

Re-exported from [`parrot.human.models.comment_requirement`](API-Reference-parrot.human.models).
