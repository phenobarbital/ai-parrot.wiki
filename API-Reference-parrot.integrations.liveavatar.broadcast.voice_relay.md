# parrot.integrations.liveavatar.broadcast.voice_relay

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/liveavatar/broadcast/voice_relay.py)

Broadcast-owned voice session and response relay (FEAT-537 — Module 4).

Implements spec §2 end-to-end step 7: the producer session and its response
task belong to the **broadcast**, not to the first participant's WebSocket.  A
viewer closing their browser must not take the conversation with them.

Three differences from the single-user :class:`_HandlerVoiceSession`:

* **PCM never goes down a participant socket.**  Generated audio is pushed once
  into :class:`BroadcastSession`, which routes it to the avatar or the direct
  publisher in the shared room.  Every browser hears it from LiveKit, so
  echoing base64 PCM per socket would produce a second, unsynchronised audible
  source — exactly the "one audible source" rule spec §2 forbids breaking.
* **No connection-local avatar tee.**  The legacy tee speaks to a per-connection
  ``avatar_session``; a broadcast has exactly one avatar for the whole audience.
* **Turns are attributed to the current speaker.**  ``user_id`` for each turn is
  the *speaker's* principal, never the creator's or the moderator's, while the
  conversation key stays the broadcast's stable ``voice_session_id``.  The
  memory namespace is not an authorization principal (spec §2).

Text, transcription, tool and lifecycle frames are still produced by the very
same :func:`~parrot.voice.handler.build_voice_frames` the single-user path
uses, so the two cannot drift in what a browser receives.

## Class `BroadcastVoiceSession`

The one voice session a broadcast owns, shared by every speaker.

Constructed once by the producing worker.  Speakers come and go through
:meth:`begin_speaker_turn` / :meth:`end_speaker_turn`; the conversation,
the bot and the avatar do not change with them.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` | Forwarded to :class:`~parrot.voice.session.VoiceSession`. |
| `broadcast` | `Any` |  | The :class:`BroadcastSession` that owns the media sinks. |
| `**kwargs` | `Any` | `{}` | Forwarded to :class:`~parrot.voice.session.VoiceSession`. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `suppressed_stale_responses` | `int` |  |
| `pushed_audio_frames` | `int` |  |
| `speaker_lease_id` | `Optional[str]` | Lease currently permitted to speak, if any. |
| `turn_generation` | `int` | Monotonic counter bumped on every speaker change. |

### Method `BroadcastVoiceSession.set_fanout`

Attach the control-socket fan-out (TASK-2960 supplies it).

`set_fanout(fanout: FanOut) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fanout` | `FanOut` |  | Coroutine sending one frame to **every** participant. |

### Method `BroadcastVoiceSession.begin_speaker_turn`

Install the speaker whose microphone audio the next turn will carry.

The turn runs as **that participant**: their ``user_id`` is what the
bot resolves tool permissions and context from.  Reusing the creator's
or moderator's identity for someone else's turn would silently hand
them another user's privileges (spec §2).

`begin_speaker_turn(lease_id: str, principal: ParticipantPrincipal, floor_epoch: int) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `lease_id` | `str` |  | The granted lease. |
| `principal` | `ParticipantPrincipal` |  | The speaker's scoped principal. |
| `floor_epoch` | `int` |  | Floor epoch this grant belongs to. |

Returns: `int` — The new turn generation.

### Method `BroadcastVoiceSession.end_speaker_turn`

Clear the speaker context so no further input is attributable.

`end_speaker_turn() -> None`

### Method `BroadcastVoiceSession.start_turn`

Begin an input turn, refusing one that has no established speaker.

`start_turn() -> None`

### Method `BroadcastVoiceSession.push_audio`

Accept microphone PCM, re-fenced against the LIVE floor.

Ingress validated this frame against a descriptor it read earlier; a
handoff can land in between (the descriptor read and the lease read are
separate awaits).  Checking only that *some* speaker context exists
would let the outgoing speaker's in-flight PCM through — spec §2
requires validation "at both ingress and the producer just before
queueing PCM", and this is the producer half.

`push_audio(pcm: bytes) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pcm` | `bytes` |  |  |

Raises:

- `BroadcastError` — ``floor_not_granted`` when no speaker context is
established, or ``stale_floor_epoch`` when the floor has moved
since this speaker's turn began.

## Attribute `FanOut`
