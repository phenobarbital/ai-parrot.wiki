# parrot.integrations.liveavatar.speaker

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-integrations/src/parrot/integrations/liveavatar/speaker.py)

Per-turn avatar speaker (FEAT-242 Phase A — chat→avatar wiring).

The missing bridge between the chat handler and the avatar's "mouth".

Unlike :class:`AvatarSessionOrchestrator` — which owns the whole session
lifecycle (create → start → speak → stop) for a single one-shot turn — this
class **reuses an already-started session** (the one created by
``POST /api/v1/agents/avatar/{agent}/start`` and stored in
``app['avatar_sessions']``).  That matches the real lifecycle:

    /start  → session created once, persists
    /chat   → AvatarTurnSpeaker opens a WS, speaks this turn, closes the WS
    /chat   → …another turn, same session…
    /stop   → session torn down

Design goals:

- **Never block the text stream.**  Synthesis is CPU-heavy ONNX work.  If the
  chat handler awaited synthesis inside its per-chunk loop, the browser's text
  stream would stall.  So sentences are pushed onto an :class:`asyncio.Queue`
  (a cheap, non-blocking op) and a background consumer task synthesizes + sends
  the PCM concurrently.  The avatar audio lags the text slightly — which is the
  desired behaviour.
- **Graceful degradation.**  Any TTS or WS error is logged and skipped; the
  chat turn continues in text-only mode (spec §7).
- **Mode-aware sink (FEAT-256).**  When a :class:`~room_audio_publisher.RoomAudioPublisher`
  is injected (avatar-OFF path), the speaker routes PCM to the room audio source
  instead of the LiveAvatar WebSocket.  Exactly one sink is active per session
  (avatar-ON XOR avatar-OFF) — no double audio.

Usage (avatar-ON)::

    async with AvatarTurnSpeaker(handle, synth_pcm_fn) as speaker:
        async for chunk in bot.ask_stream(...):
            if isinstance(chunk, str):
                speaker.feed(chunk)        # cheap, non-blocking
        await speaker.finish()             # flush + flush WS buffer

Usage (avatar-OFF / FEAT-256)::

    async with AvatarTurnSpeaker(
        handle, synth_pcm_fn, room_publisher=publisher
    ) as speaker:
        ...

## Alias `AvatarSessionHandle`

Re-exported from [`parrot.integrations.liveavatar.models.AvatarSessionHandle`](API-Reference-parrot.integrations.liveavatar.models).

## Class `AvatarTurnSpeaker`

Speak one chat turn through an already-started LiveAvatar session.

Supports two audio sinks (FEAT-256):
- **avatar-ON** (default): PCM is pushed to the LiveAvatar ``agent.speak``
  WebSocket via :class:`~avatar_ws.AvatarWebSocket`.
- **avatar-OFF**: PCM is pushed to a
  :class:`~room_audio_publisher.RoomAudioPublisher` (direct LiveKit track).
  Pass the publisher as ``room_publisher`` to activate this mode.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `handle` | `Optional[AvatarSessionHandle]` |  | The active :class:`AvatarSessionHandle` (from ``/start``), which carries the avatar media-server ``ws_url`` and ``session_token``. Required for avatar-ON mode; ignored (but still required for the constructor signature) in avatar-OFF mode. |
| `synthesize_pcm_fn` | `Callable[[str], Awaitable[bytes]]` |  | Async callable ``(text: str) -> bytes`` returning raw PCM at the rate the avatar expects (24 kHz mono 16-bit LE).  In production this is :meth:`AvatarVoiceProvider.synthesize_pcm`. |
| `ws_session` | `Optional[aiohttp.ClientSession]` | `None` | Optional shared ``aiohttp.ClientSession`` for the WS (avatar-ON only; ignored when ``room_publisher`` is set). |
| `room_publisher` | `Optional['RoomAudioPublisher']` | `None` | Optional :class:`~room_audio_publisher.RoomAudioPublisher` for the avatar-OFF path (FEAT-256).  When set the LiveAvatar WS is never opened; PCM goes to the room audio track instead. |

### Method `AvatarTurnSpeaker.feed`

Feed a streamed text chunk; queue any newly completed sentences.

Cheap and non-blocking — markdown flattening + sentence segmentation is
pure-Python, and queueing is O(1).  The actual synthesis happens in the
background consumer.  Sentences are dropped (with a warning) only if the
queue is full, which should not happen under normal load.

`feed(chunk: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chunk` | `str` |  | Next partial text chunk from ``ask_stream()``. |

### Method `AvatarTurnSpeaker.collected_pcm`

Return all PCM synthesized this turn (for a replay/play button).

Concatenation of every sentence's PCM (24 kHz mono 16-bit) — the exact
audio sent to the room/avatar. Empty until the turn has been spoken
(call after ``finish()``).

`collected_pcm() -> bytes`

Returns: `bytes`

### Method `AvatarTurnSpeaker.finish`

Flush the remaining buffer, wait for playback, and flush the avatar.

Queues any trailing partial sentence, signals the consumer to drain,
waits for it to finish synthesizing/sending every queued sentence, then
sends ``agent.speak_end`` so the media server flushes its playback
buffer.

`finish() -> None`

### Method `AvatarTurnSpeaker.interrupt`

Cancel in-flight audio (barge-in / interrupt).

Cancels the background consumer and signals the active sink to flush
any buffered/in-flight audio:
- avatar-OFF: calls :meth:`~room_audio_publisher.RoomAudioPublisher.flush`.
- avatar-ON: calls :meth:`~avatar_ws.AvatarWebSocket.interrupt` (sends
  ``agent.interrupt`` to the LiveAvatar media server).

Idempotent — safe to call when already closed.

`interrupt() -> None`

### Method `AvatarTurnSpeaker.aclose`

Tear down the consumer task and close the WebSocket (idempotent).

`aclose() -> None`

## Alias `AvatarWebSocket`

Re-exported from [`parrot.integrations.liveavatar.avatar_ws.AvatarWebSocket`](API-Reference-parrot.integrations.liveavatar.avatar_ws).

## Alias `RoomAudioPublisher`

Re-exported from [`parrot.integrations.liveavatar.room_audio_publisher.RoomAudioPublisher`](API-Reference-parrot.integrations.liveavatar.room_audio_publisher).

## Alias `SpeakableFlattener`

Re-exported from [`parrot.integrations.liveavatar.speakable.SpeakableFlattener`](API-Reference-parrot.integrations.liveavatar.speakable).
