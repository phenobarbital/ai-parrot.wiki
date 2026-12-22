# parrot.integrations.liveavatar.broadcast.session

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-integrations/src/parrot/integrations/liveavatar/broadcast/session.py)

Producer-side media lifecycle for one broadcast (FEAT-537 — Module 3).

Implements spec §2 "Architectural Design" and "Audio routing, failure and
interruption": one broadcast owns **one** Nova VoiceBot conversation, **one**
LiveAvatar generation session and **one** LiveKit output room, fanned out to up
to ten browsers.

Three properties drive almost every decision in this module:

1. **The direct publisher exists before the avatar does.**  The room and a
   silent ``direct-voice`` publisher are allocated first, so a failed avatar
   startup degrades to audio-only *in the same room the audience already
   joined* instead of stranding them (spec §2 step 3).
2. **Fallback is one-way and never replays ambiguous audio.**  ``avatar →
   audio_only`` has no reverse edge, and on cutover only frames that were
   never handed to the vendor are re-routed.  A frame whose send was in flight
   is *ambiguous* — it may already have been heard — so it is counted and
   dropped, not replayed (spec §2: "duplicate speech and silent loss of all
   subsequent speech are not [acceptable]" — a brief gap is).
3. **Interruption clears software *and* native queues.**  Emptying the Python
   deque is not enough: audio already handed to ``AudioSource`` keeps playing,
   which is why :meth:`RoomAudioPublisher.flush` was fixed in TASK-2956.

Every vendor-timing threshold is a constructor knob rather than a constant,
because the TASK-2950 live gate did **not** run (0/12 scenarios, no
credentials) and so the spec's 15 s / 10 s / 2 s defaults remain *unverified*.

## Class `BroadcastSession`

Owns the live media resources of one broadcast on the producer worker.

Live SDK objects never leave this process; only sanitized state reaches
Redis.  The session is created by the worker that won ``claim_owner`` and
torn down by :meth:`aclose`.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `descriptor` | `BroadcastDescriptor` |  | The broadcast this session produces for. |
| `registry` | `BroadcastRegistry` |  | Shared state store, used for transitions, ownership renewal and the stop flag. |
| `room_manager` | `LiveKitRoomManager` |  | LiveKit room/token operations. |
| `worker_id` | `str` |  | Opaque id of the owning worker. |
| `owner_epoch` | `int` |  | Ownership generation this session was started under.  Every registry write is fenced by it, so a superseded owner cannot transition a broadcast it no longer owns. |
| `avatar_session_factory` | `Optional[Callable[..., Awaitable[Any]]]` | `None` | Override for ``VoiceAvatarSession.start``. |
| `publisher_factory` | `Optional[Callable[..., Awaitable[Any]]]` | `None` | Override for ``RoomAudioPublisher.start``. |
| `clock` | `Optional[Callable[[], float]]` | `None` | Monotonic clock, injected for deterministic watchdog tests. |
| `avatar_startup_deadline_s` | `float` | `AVATAR_STARTUP_DEADLINE_S` | Readiness deadline before selecting audio-only.  **Unverified default** (spec §2, live gate NOT RUN). |
| `speech_watchdog_s` | `float` | `10.0` | Output-progress timeout while speech is expected. **Unverified default.** |
| `send_deadline_s` | `float` | `2.0` | Per-send vendor deadline.  **Unverified default.** |
| `max_queued_bytes` | `int` | `MAX_QUEUED_PCM_BYTES` | Bounded PCM queue — two seconds at 24 kHz mono PCM16. |
| `max_session_duration_s` | `Optional[int]` | `None` | Vendor session cap (spec §7: ≤ 600). |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `on_presence` | `Optional[Callable[[str, bool], Awaitable[None]]]` |  |
| `room_name` | `str` |  |
| `avatar_identity` | `str` |  |
| `direct_identity` | `str` |  |
| `state` | `BroadcastState` |  |
| `output_epoch` | `int` |  |
| `floor_epoch` | `int` |  |
| `failure_reason` | `Optional[BroadcastReason]` |  |
| `dropped_stale_frames` | `int` |  |
| `dropped_overflow_frames` | `int` |  |
| `dropped_ambiguous_samples` | `int` |  |
| `forwarded_on_cutover` | `int` |  |
| `queued_bytes` | `int` | PCM bytes buffered but not yet handed to a sink. |
| `closed` | `bool` | Whether :meth:`aclose` has run. |

### Method `BroadcastSession.media_state`

Sanitized snapshot of producer-owned media facts.

These are the values the public descriptor needs (selected identity,
room, epochs) but which :meth:`BroadcastRegistry.transition` has no
parameters for.  The service layer projects them.

`media_state() -> Dict[str, Any]`

Returns: `Dict[str, Any]` — A credential-free dict.

### Method `BroadcastSession.start`

Bring up the room, the direct publisher and then the avatar.

Order matters: the audience's fallback path must already exist before
the avatar is attempted, so an avatar failure is a degradation rather
than an outage.

An avatar failure at **any** stage selects ``audio_only`` and does not
raise.  A room or direct-publisher failure is a genuine outage: the
broadcast goes to ``failed`` with ``livekit_failure`` and the error is
re-raised, never dressed up as a working fallback (spec AC7).

`start() -> BroadcastState`

Returns: `BroadcastState` — The state the broadcast settled in — ``avatar`` or ``audio_only``.

Raises:

- `Exception` — Whatever the room or direct publisher raised.

### Method `BroadcastSession.push_audio`

Enqueue one generated PCM frame for the currently selected sink.

The frame is *not* sent here — the pump owns every vendor call — so a
slow vendor cannot back-pressure Nova's output loop directly.

`push_audio(frame: BroadcastAudioFrame) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `frame` | `BroadcastAudioFrame` |  | A fenced PCM frame. |

Raises:

- `BroadcastError` — If the direct sink is already the fallback and
still cannot keep up, the affected turn is aborted with
``livekit_failure`` rather than accumulating stale audio.

### Method `BroadcastSession.finish_turn`

Complete a turn that ended on its own.

Waits for the queue to drain, then lets the active sink finish: the
avatar gets ``agent.speak_end``; the direct publisher gets a *bounded*
playout wait.  This is the only place waiting for playout is correct —
cancellation paths discard that audio instead (spec §2).

`finish_turn(turn_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_id` | `str` |  | The turn that completed.  Used for logging only; the queue is generation-fenced. |

### Method `BroadcastSession.interrupt`

Stop current speech everywhere: software queue, vendor and native.

Clearing only the Python queue is insufficient — audio already handed
to the avatar or to ``AudioSource`` keeps playing.  All three are
cleared, which is why this always calls both ``avatar.interrupt()`` and
``publisher.flush()`` (a real ``clear_queue`` since TASK-2956).

`interrupt(reason: str = 'barge_in') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reason` | `str` | `'barge_in'` | Short label for the log. |

### Method `BroadcastSession.switch_speaker`

Producer half of the moderated handoff barrier.

Everything from the previous speaker is cancelled and cleared, the
floor epoch is advanced so late frames are rejected, and the pump must
*acknowledge* the new generation before the caller may install the new
speaker.  Acknowledgement is what makes "never two live sources" a
guarantee rather than a hope.

`switch_speaker(new_speaker_lease_id: str, floor_epoch: int) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `new_speaker_lease_id` | `str` |  | The lease about to receive the floor. |
| `floor_epoch` | `int` |  | The new floor epoch. |

Raises:

- `BroadcastError` — With ``stale_floor_epoch`` if the pump does not
acknowledge within :data:`HANDOFF_BARRIER_TIMEOUT_S`.  The
caller must then leave the floor idle and surface a retryable
error — never install the speaker anyway.

### Method `BroadcastSession.on_participant_disconnected`

Hook for room-level participant loss.

Wired by the service layer from LiveKit participant events or from
reconciliation.  Only the avatar's own identity triggers a cutover.

`on_participant_disconnected(identity: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `identity` | `str` |  | The participant that left. |

### Method `BroadcastSession.aclose`

Release every resource.  Idempotent and cancellation-safe.

Safe to call at any startup stage — each step is independently guarded,
so a session cancelled between the publisher and the avatar still
closes what it managed to open.

`aclose(*, final_state: BroadcastState = BroadcastState.ENDED, reason: Optional[BroadcastReason] = None, delete_room: bool = True) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `final_state` | `BroadcastState` | `BroadcastState.ENDED` | Terminal state to record. |
| `reason` | `Optional[BroadcastReason]` | `None` | Sanitized reason for that state. |
| `delete_room` | `bool` | `True` | Whether to delete the LiveKit room. |

## Attribute `DIRECT_TRACK_NAME`

Type: `str`

## Attribute `ROOM_CAPACITY`

Type: `int`

## Attribute `STOP_POLL_S`

Type: `float`
