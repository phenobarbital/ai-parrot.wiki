# parrot.integrations.liveavatar.voice_session

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-integrations/src/parrot/integrations/liveavatar/voice_session.py)

VoiceAvatarSession — drive a LiveAvatar mouth from a realtime PCM stream (FEAT-245).

Thin session-lifecycle wrapper that connects a realtime PCM source (e.g. Gemini
Live's 24 kHz output) to the LiveAvatar LITE "mouth" (``AvatarWebSocket``).
No TTS, no resampling — the caller supplies ready-to-send 24 kHz mono 16-bit PCM.

Lifecycle::

    session = await VoiceAvatarSession.start(
        agent_id="my-agent",
        session_id="sess-abc",
        tenant_id="acme",          # optional
        avatar_id="custom-avatar", # optional; falls back to LIVEAVATAR_AVATAR_ID
    )
    # session_started reply → include session.viewer_credentials
    async for chunk in gemini_stream:
        if chunk.audio_data:
            await session.speak(chunk.audio_data)
        if chunk.is_complete:
            await session.finish_turn()
        if chunk.is_interrupted:
            await session.interrupt()
    await session.aclose()

Design notes
------------
- The opt-in gate (``is_avatar_enabled``) is NOT called here — that check is the
  caller's responsibility (TASK-1589).  This keeps the helper transport-only and
  independently unit-testable.
- ``aclose`` is idempotent and never raises; it is safe to call from cleanup code.
- ``mint_room_tokens`` is sync CPU work (JWT signing); it is offloaded via
  ``asyncio.to_thread``.
- The ``AvatarWebSocket`` is opened in ``start`` and held open for the session
  lifetime (NOT used as a short-lived ``async with`` block, per the FEAT-242
  keep-alive caveat at avatar.py:157-176).

## Alias `AvatarSessionHandle`

Re-exported from [`parrot.integrations.liveavatar.models.AvatarSessionHandle`](API-Reference-parrot.integrations.liveavatar.models).

## Class `AvatarStartupTimeout`

The avatar did not become ready within the startup deadline.

Distinct from a generic failure so the broadcast can record
``avatar_startup_timeout`` and fall back to audio-only rather than treating
a slow vendor as a fatal error (spec §2: "the startup deadline selects
``audio_only``").

## Alias `AvatarWebSocket`

Re-exported from [`parrot.integrations.liveavatar.avatar_ws.AvatarWebSocket`](API-Reference-parrot.integrations.liveavatar.avatar_ws).

## Attribute `CloseCallback`

## Attribute `EventCallback`

## Alias `LiveAvatarClient`

Re-exported from [`parrot.integrations.liveavatar.client.LiveAvatarClient`](API-Reference-parrot.integrations.liveavatar.client).

## Alias `LiveAvatarConfig`

Re-exported from [`parrot.integrations.liveavatar.models.LiveAvatarConfig`](API-Reference-parrot.integrations.liveavatar.models).

## Alias `LiveKitRoomManager`

Re-exported from [`parrot.integrations.liveavatar.room_manager.LiveKitRoomManager`](API-Reference-parrot.integrations.liveavatar.room_manager).

## Alias `LiveKitRoomTokens`

Re-exported from [`parrot.integrations.liveavatar.models.LiveKitRoomTokens`](API-Reference-parrot.integrations.liveavatar.models).

## Class `VoiceAvatarSession`

Drives a LiveAvatar mouth from a realtime PCM (24 kHz mono 16-bit) stream.

Create one instance per voice session via the :meth:`start` async class method.
The instance holds the LiveKit room tokens, live :class:`LiveAvatarClient`,
active :class:`AvatarSessionHandle`, and open :class:`AvatarWebSocket`.

Caller responsibilities:
- Run the opt-in gate (``is_avatar_enabled``) BEFORE calling :meth:`start`.
- Call :meth:`aclose` in the cleanup path (idempotent; never raises).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tokens` | `LiveKitRoomTokens` |  |  |
| `client` | `LiveAvatarClient` |  |  |
| `handle` | `AvatarSessionHandle` |  |  |
| `ws` | `AvatarWebSocket` |  |  |
| `avatar_identity` | `Optional[str]` | `None` |  |
| `injected_credentials` | `bool` | `False` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `viewer_credentials` | `dict[str, str]` | Browser-safe viewer credentials for the LiveKit room.  Returns ONLY the subscribe-only ``client_token`` (+ URL + room name). The ``agent_token`` / ``ws_url`` / ``session_token`` are NEVER exposed.  On the broadcast path the ``client_token`` is whatever ``viewer_token`` the caller passed (often empty): broadcast participants receive their own per-lease subscribe-only credentials from the admission API, never a shared one from here. |
| `liveavatar_session_id` | `str` | The vendor's session id — audit only, never an access token. |
| `room_name` | `str` | The LiveKit room this avatar publishes into. |
| `avatar_identity` | `Optional[str]` | The LiveKit identity the avatar publishes under, when known. |
| `closed` | `bool` | Whether :meth:`aclose` has already run. |

### Method `VoiceAvatarSession.start`

Bring up a full LiveAvatar LITE session for realtime PCM delivery.

Steps:
1. Build :class:`LiveAvatarConfig` from env (``LIVEAVATAR_API_KEY``,
   ``LIVEAVATAR_AVATAR_ID``, ``LIVEAVATAR_BASE_URL``,
   ``LIVEAVATAR_SANDBOX``).
2. Mint LiveKit room tokens via ``LiveKitRoomManager().mint_room_tokens``
   (offloaded to a thread — sync CPU work).
3. Open a :class:`LiveAvatarClient` (``aopen``).
4. Create a LITE session token (``create_session_token`` with
   ``livekit_config`` so the avatar joins our room).
5. Start the session (``start_session``).
6. Open the :class:`AvatarWebSocket` and await the connected gate
   (``start_speaking``).
7. Return the ready :class:`VoiceAvatarSession`.

On any failure, partially-opened resources are cleaned up before
re-raising.

`start(*, agent_id: str, session_id: str, tenant_id: str | None, avatar_id: str | None = None, livekit_url: str | None = None, room_name: str | None = None, avatar_publisher_token: str | None = None, viewer_token: str | None = None, avatar_identity: str | None = None, broadcast: bool = False, on_event: Optional[EventCallback] = None, on_close: Optional[CloseCallback] = None, send_timeout_s: float | None = None, startup_deadline_s: float | None = None, max_session_duration_s: int | None = None) -> 'VoiceAvatarSession'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  | Caller identity string (used as the LiveKit participant identity for the viewer token). |
| `session_id` | `str` |  | ai-parrot session ID; becomes the LiveKit room name. |
| `tenant_id` | `str \| None` |  | Optional tenant identifier (stored on the handle for future opt-in / billing use). |
| `avatar_id` | `str \| None` | `None` | Optional avatar ID override.  Falls back to the ``LIVEAVATAR_AVATAR_ID`` environment variable. |
| `livekit_url` | `str \| None` | `None` | Pre-allocated room URL (broadcast path). |
| `room_name` | `str \| None` | `None` | Pre-allocated room name (broadcast path). |
| `avatar_publisher_token` | `str \| None` | `None` | The **avatar's own** publish-capable token for that room.  Supplying all three skips step 2 entirely: in a broadcast the room and both publisher identities are allocated *before* the avatar starts, and the avatar must not mint a second room or reuse the fixed ``avatar-agent`` identity. |
| `viewer_token` | `str \| None` | `None` | Optional subscribe-only token, only so :attr:`viewer_credentials` stays well-formed.  Broadcast participants get their own per-lease tokens instead. |
| `avatar_identity` | `str \| None` | `None` | The LiveKit identity the avatar publishes under, recorded for the public descriptor. |
| `broadcast` | `bool` | `False` | Configure the control socket for broadcast semantics — no silent reconnect, cross-call frame aggregation, and the caller's event/close callbacks. |
| `on_event` | `Optional[EventCallback]` | `None` | Forwarded to :class:`AvatarWebSocket` (broadcast only). |
| `on_close` | `Optional[CloseCallback]` | `None` | Forwarded to :class:`AvatarWebSocket` (broadcast only). |
| `send_timeout_s` | `float \| None` | `None` | Per-send vendor deadline (broadcast only). |
| `startup_deadline_s` | `float \| None` | `None` | Bound on steps 3–6.  On expiry the partial resources are cleaned up and :class:`AvatarStartupTimeout` is raised so the caller can select audio-only. |
| `max_session_duration_s` | `int \| None` | `None` | Vendor session cap (spec §7: ≤ 600). |

Returns: `'VoiceAvatarSession'` — A fully-initialised :class:`VoiceAvatarSession`.

Raises:

- `RuntimeError` — If required env vars are missing.
- `ValueError` — If the injected-credential arguments are incomplete.
- `AvatarStartupTimeout` — If ``startup_deadline_s`` elapses.

### Method `VoiceAvatarSession.speak`

Push one PCM chunk into the avatar's mouth.

The bytes are forwarded as-is to :meth:`AvatarWebSocket.send_audio_frame`
— no resampling, no buffering.  Input must be 24 kHz mono 16-bit LE,
which matches Gemini Live's output format exactly.

`speak(pcm: bytes) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pcm` | `bytes` |  | Raw PCM bytes (int16 LE mono 24 kHz). |

### Method `VoiceAvatarSession.finish_turn`

Flush the avatar's audio buffer at the end of a turn.

Sends the ``agent.speak_end`` frame so the avatar media server knows
this utterance is complete and can flush its playback buffer.

`finish_turn() -> None`

### Method `VoiceAvatarSession.interrupt`

Clear the avatar's scheduled audio on a barge-in.

Sends ``agent.interrupt`` to stop any in-progress avatar speech
immediately.  Call this when ``LiveVoiceResponse.is_interrupted`` is
``True``.

`interrupt() -> None`

### Method `VoiceAvatarSession.aclose`

Tear down the avatar session.  Idempotent, never raises.

Closes the :class:`AvatarWebSocket`, stops the LiveAvatar session
(``stop_session``), and closes the HTTP client (``aclose``).  Safe to
call multiple times; subsequent calls are no-ops.

`aclose() -> None`
