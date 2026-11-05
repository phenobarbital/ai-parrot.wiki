# parrot.integrations.liveavatar.voice_provider

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-integrations/src/parrot/integrations/liveavatar/voice_provider.py)

Shared avatar voice provider (FEAT-242 Phase A — chat→avatar wiring).

Bridges the agent's text replies to the LiveAvatar "mouth" by synthesizing
speakable sentences to **raw PCM at the rate the avatar expects** (24 kHz mono
16-bit, see :mod:`parrot.integrations.liveavatar.avatar_ws`).

Two concerns are solved here so the request handlers stay thin:

1. **Lazy, shared Supertonic pipeline.** Building a :class:`SupertonicPipeline`
   loads four ONNX graphs and costs seconds, so the pipeline is created ONCE on
   first use (under an async lock) and reused across every avatar turn.  The
   provider object itself is cheap to construct, so it can be stored on the
   aiohttp ``app`` at startup without paying the model-load cost up front.

2. **Sample-rate reconciliation.** Supertonic-3 emits PCM at its *native* rate
   (``pipeline.sample_rate`` — 44.1 kHz for the shipped weights), but the
   LiveAvatar LITE media server assumes 24 kHz mono 16-bit (the chunk sizing in
   ``avatar_ws.py`` is built around that).  Feeding 44.1 kHz PCM unchanged makes
   the avatar play audio at the wrong pitch/speed, so the provider resamples to
   :data:`AVATAR_PCM_SAMPLE_RATE` before returning.

The public surface is a single async callable :meth:`synthesize_pcm` with the
shape ``(text: str) -> bytes`` — exactly what :class:`AvatarTurnSpeaker`
consumes.  Synthesis runs in a worker thread so the event loop is never blocked.

## Attribute `AVATAR_PCM_SAMPLE_RATE`

Type: `int`

## Class `AvatarVoiceProvider`

Lazily-built, shared Supertonic→PCM provider for avatar speech.

Construct once (cheap) and store on the aiohttp ``app``.  The first call to
:meth:`synthesize_pcm` builds the ONNX pipeline; subsequent calls reuse it.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model_dir` | `Optional[str]` | `None` | Supertonic model directory.  When ``None`` the standard resolution order is used: ``SUPERTONIC_MODEL_PATH`` env var, then ``<BASE_DIR>/models/supertonic-3``. |
| `voice` | `Optional[str]` | `None` | Default Supertonic voice id (``M1``..``F5``). |
| `language` | `Optional[str]` | `None` | Default BCP-47 language tag. |
| `target_sample_rate` | `int` | `AVATAR_PCM_SAMPLE_RATE` | Output PCM sample rate handed to the avatar. Defaults to :data:`AVATAR_PCM_SAMPLE_RATE` (24 kHz). |

### Method `AvatarVoiceProvider.synthesize_pcm`

Synthesize ``text`` to avatar-ready PCM (24 kHz mono 16-bit LE).

Builds the pipeline on first use, runs synthesis in a worker thread,
and resamples the native-rate output down to the avatar's expected
rate.  Returns ``b""`` for blank input.

`synthesize_pcm(text: str) -> bytes`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | A speakable sentence (already markdown-flattened). |

Returns: `bytes` — Raw PCM bytes at :attr:`_target_sample_rate`, or ``b""`` if there is nothing to speak.
