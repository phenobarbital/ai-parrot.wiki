# parrot.integrations.liveavatar.output_bridge

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-integrations/src/parrot/integrations/liveavatar/output_bridge.py)

Structured-output → AgentChat UI bridge (FEAT-243 / FEAT-249).

During a chat or voice turn the ai-parrot response bifurcates: plain text is
spoken by the avatar (via ``AvatarTurnSpeaker`` / ``speak_text``), while
structured outputs (charts, data, canvas updates, tool calls) are pushed to the
**existing** AgentChat UI WebSocket channel keyed by ``session_id`` — the same
conversation the avatar is speaking.

The bridge calls ``UserSocketManager.broadcast_to_channel`` (verified at
``packages/ai-parrot-server/src/parrot/handlers/user.py:357``). The socket
manager is dependency-injected (duck-typed) so this module stays free of a hard
import on the ai-parrot-server package and is trivially unit-testable.

For cross-process delivery (multi-worker gunicorn), pass a
:class:`~parrot.integrations.liveavatar.output_transport.RedisBroadcastForwarder`
as the socket manager; see ``output_transport.py``.

## Class `OutputBridge`

Publishes structured ai-parrot outputs to the AgentChat UI WS channel.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `socket_manager` | `Any` |  | A ``UserSocketManager``-like object exposing ``async def broadcast_to_channel(channel, message, exclude_ws=None)``. Injected rather than imported to keep ``ai-parrot-integrations`` decoupled from the server package and to allow fakes in tests. |

### Method `OutputBridge.publish`

Publish a structured output to the channel keyed by ``session_id``.

`publish(msg: StructuredOutputMessage) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `msg` | `StructuredOutputMessage` |  | The structured output to deliver to the AgentChat UI. It is broadcast on the channel named after ``msg.session_id`` so the avatar speech and the UI render share one conversation. |
