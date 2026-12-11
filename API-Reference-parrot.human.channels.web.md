# parrot.human.channels.web

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/human/channels/web.py)

WebHumanChannel — delivers HITL interactions over WebSocket.

Implements :class:`HumanChannel` using the existing
:class:`~parrot.handlers.user.UserSocketManager` infrastructure to push
``hitl:question`` payloads to the browser over the channel named after
the user's session ID.

The HTTP POST endpoint (:class:`~parrot.handlers.web_hitl.HITLResponseHandler`)
reaches the manager *directly* via ``manager.receive_response()``, so this
channel stores the response callback (required by the ``HumanChannel``
contract) but does not invoke it itself.

## Alias `COMMENT_MAX_LENGTH`

Re-exported from [`parrot.human.models.COMMENT_MAX_LENGTH`](API-Reference-parrot.human.models).

## Alias `ESCALATE_OPTION_KEY`

Re-exported from [`parrot.human.channels.base.ESCALATE_OPTION_KEY`](API-Reference-parrot.human.channels.base).

## Alias `HumanChannel`

Re-exported from [`parrot.human.channels.base.HumanChannel`](API-Reference-parrot.human.channels.base).

## Alias `HumanInteraction`

Re-exported from [`parrot.human.models.HumanInteraction`](API-Reference-parrot.human.models).

## Alias `HumanResponse`

Re-exported from [`parrot.human.models.HumanResponse`](API-Reference-parrot.human.models).

## Alias `InteractionType`

Re-exported from [`parrot.human.models.InteractionType`](API-Reference-parrot.human.models).

## Alias `UserSocketManager`

Re-exported from [`parrot.handlers.user.UserSocketManager`](API-Reference-parrot.handlers.user).

## Class `WebHumanChannel`

Human channel that delivers interactions via WebSocket.

Translates :class:`~parrot.human.models.HumanInteraction` objects into
JSON payloads of type ``hitl:question`` and publishes them to the
WebSocket channel identified by the ``recipient`` argument (which is
typically the user's ``session_id``).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `socket_manager` | `'UserSocketManager'` |  | The :class:`~parrot.handlers.user.UserSocketManager` instance used to publish messages to WebSocket channels. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `channel_type` | `str` | Identifier for this channel type, fixed to ``"web"``. |
| `render_reject_button` | `bool` |  |

### Method `WebHumanChannel.send_interaction`

Serialize an interaction and push it to the user's WebSocket channel.

Builds a ``hitl:question`` JSON payload from *interaction* and calls
``socket_manager.notify_channel(recipient, payload)``.

`send_interaction(interaction: HumanInteraction, recipient: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction` | `HumanInteraction` |  | The interaction to deliver. |
| `recipient` | `str` |  | WebSocket channel name — typically the user's session ID. |

Returns: `bool` — ``True`` if the message was delivered (at least one subscriber received it), ``False`` if the channel had no subscribers.

### Method `WebHumanChannel.register_response_handler`

Store the response callback registered by the manager.

The web channel does not invoke this callback itself — the
:class:`~parrot.handlers.web_hitl.HITLResponseHandler` calls
``manager.receive_response()`` directly. The callback is stored
to satisfy the :class:`HumanChannel` contract.

`register_response_handler(callback: Callable[[HumanResponse], Awaitable[None]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `callback` | `Callable[[HumanResponse], Awaitable[None]]` |  | Async callable invoked with a :class:`~parrot.human.models.HumanResponse` when a human responds. |

### Method `WebHumanChannel.send_notification`

Send a plain notification message to a WebSocket channel.

`send_notification(recipient: str, message: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `recipient` | `str` |  | WebSocket channel name to publish to. |
| `message` | `str` |  | Plain-text notification string. |

### Method `WebHumanChannel.cancel_interaction`

Emit a cancellation payload to the user's WebSocket channel.

`cancel_interaction(interaction_id: str, recipient: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `str` |  | UUID of the interaction being cancelled. |
| `recipient` | `str` |  | WebSocket channel name to publish to. |

Returns: `bool` — ``True`` when the socket manager accepted the publish, ``False`` if it raised.
