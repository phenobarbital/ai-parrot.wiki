# parrot.human.channels.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/human/channels/base.py)

Abstract base class for human communication channels.

## Attribute `CancelCallback`

## Alias `ChoiceOption`

Re-exported from [`parrot.human.models.ChoiceOption`](API-Reference-parrot.human.models).

## Attribute `ESCALATE_OPTION_KEY`

Type: `str`

## Class `HumanChannel`

Abstraction over a communication channel with humans.

Concrete implementations handle channel-specific formatting
(Telegram inline buttons, Teams adaptive cards, CLI prompts, etc.)
and callback registration for incoming responses.

Note on async ``register_*`` methods:
    Registration is currently a pure assignment in every concrete
    channel — these methods are kept ``async`` deliberately to leave
    room for channels that need to perform a remote handshake at
    registration time (e.g. subscribing to a webhook topic).

Note on ``render_reject_button``:
    When ``True`` the channel appends an "↑ Escalar" reject button
    to the rendered UI for policy-bound interactions.  Channels that
    do not have an interactive UI (CLI, etc.) should leave this as
    ``False`` — the text-based fallback is provided by
    :class:`~parrot.human.escalation_intent.RejectIntentDetector`.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `channel_type` | `str` |  |
| `render_reject_button` | `bool` |  |

### Method `HumanChannel.start`

Start background workers / open connections.

Default implementation is a no-op. Override for channels that
need to spin up listeners, open sockets, or subscribe to topics.

`start() -> None`

### Method `HumanChannel.stop`

Stop background workers / close connections.

Default implementation is a no-op. Override to release resources
opened in :meth:`start`.

`stop() -> None`

### Method `HumanChannel.send_interaction`

Send an interaction request to a human via this channel.

`send_interaction(interaction: HumanInteraction, recipient: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction` | `HumanInteraction` |  |  |
| `recipient` | `str` |  |  |

Returns: `bool` — ``True`` when the channel successfully delivered the message to ``recipient`` (or accepted it for delivery). ``False`` when delivery did not happen for any reason (unknown recipient, transient API failure, channel not yet ready). Implementations should swallow expected exceptions and return ``False``; the manager treats ``False`` as "this recipient was not reached" and logs it but does not retry.

### Method `HumanChannel.send_notification`

Send a one-way notification message to a human.

Used by escalation actions (e.g. ``NotifyAction``) to inform a
human without expecting a response.

`send_notification(recipient: str, message: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `recipient` | `str` |  |  |
| `message` | `str` |  |  |

### Method `HumanChannel.cancel_interaction`

Cancel/withdraw a pending interaction from the channel.

`cancel_interaction(interaction_id: str, recipient: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `str` |  |  |
| `recipient` | `str` |  |  |

Returns: `bool` — ``True`` when the channel had state for ``interaction_id`` (an outgoing message, a pending prompt, a tracked token) and successfully removed/marked it. ``False`` when there was nothing to cancel or the channel could not reach its remote API. Idempotent: calling twice is safe.

### Method `HumanChannel.register_response_handler`

Register a callback invoked when a human responds.

The callback is :meth:`HumanInteractionManager.receive_response`.
It takes a :class:`HumanResponse` and returns ``None``.

`register_response_handler(callback: ResponseCallback) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `callback` | `ResponseCallback` |  |  |

### Method `HumanChannel.register_cancel_handler`

Register a callback invoked when the human cancels from the channel.

The callback is :meth:`HumanInteractionManager.cancel_pending`.
It takes ``(interaction_id, reason)`` and returns ``True`` when a
pending interaction was found and cancelled. Channels should pass
a meaningful ``reason`` (e.g. ``"slash_cancel"``, ``"button_cancel"``)
so the audit trail captures the user action.

Default implementation is a no-op; channels that expose a
user-facing cancel UI (``/cancel`` command, ✕ button) should
override this and store the callback so they can resolve pending
interactions via the manager.

`register_cancel_handler(callback: CancelCallback) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `callback` | `CancelCallback` |  |  |

## Alias `HumanInteraction`

Re-exported from [`parrot.human.models.HumanInteraction`](API-Reference-parrot.human.models).

## Alias `HumanResponse`

Re-exported from [`parrot.human.models.HumanResponse`](API-Reference-parrot.human.models).

## Attribute `ResponseCallback`

## Function `escalate_option`

Return the standardised "↑ Escalar" choice option.

Channels that opt in to the reject button append this option to their
rendered UI when the interaction is policy-bound
(``interaction.policy is not None``).

`escalate_option() -> 'ChoiceOption'`

Returns: `'ChoiceOption'` — class:`~parrot.human.models.ChoiceOption` with ``key=ESCALATE_OPTION_KEY`` and ``label="↑ Escalar"``.
