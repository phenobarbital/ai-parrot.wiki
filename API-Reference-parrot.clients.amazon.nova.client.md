# parrot.clients.amazon.nova.client

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-client-amazon/src/parrot/clients/amazon/nova/client.py)

NovaClient — unified client for all Amazon Nova models (FEAT-315).

Composes the Bedrock Converse text engine with the voice and generation
mixins, mirroring how :class:`~parrot.clients.google.client.GoogleGenAIClient`
composes ``AbstractClient`` with ``GoogleGeneration``/``GoogleAnalysis``
(spec ``novaclient-amazon-aws`` §2/§3 Module 2)::

    class NovaClient(BedrockConverseBase, NovaAudio, NovaGeneration):
        ...

Text (``ask``/``ask_stream``/``invoke``/``resume``) is INHERITED from
:class:`~parrot.clients.amazon.bedrock.BedrockConverseBase` — no delegation
object, no reimplementation (resolved spec §8 U1). Voice
(``stream_voice``) comes from :class:`~parrot.clients.amazon.nova.audio.NovaAudio`
(TASK-1807). Generation (``generate_image``/``video_generation``) comes
from :class:`~parrot.clients.amazon.nova.generation.NovaGeneration` (TASK-1808).

See ``sdd/specs/novaclient-amazon-aws.spec.md`` (§3 Module 2) for the full
design.

## Alias `AmazonModel`

Re-exported from [`parrot.clients.amazon.models.AmazonModel`](API-Reference-parrot.clients.amazon.models).

## Alias `AudioFormat`

Re-exported from [`parrot.models.voice.AudioFormat`](API-Reference-parrot.models.voice).

## Alias `BedrockConverseBase`

Re-exported from [`parrot.clients.amazon.bedrock.BedrockConverseBase`](API-Reference-parrot.clients.amazon.bedrock).

## Alias `NOVA_VOICE_CATALOG`

Re-exported from [`parrot.clients.amazon.nova.audio.NOVA_VOICE_CATALOG`](API-Reference-parrot.clients.amazon.nova.audio).

## Alias `NovaAudio`

Re-exported from [`parrot.clients.amazon.nova.audio.NovaAudio`](API-Reference-parrot.clients.amazon.nova.audio).

## Class `NovaClient`

Unified client for all Amazon Nova models on Bedrock.

Covers every Nova modality through a single client, mirroring
:class:`~parrot.clients.google.client.GoogleGenAIClient`:

- **Text** (Nova 2 Lite, Micro, Pro, Premier): ``ask()``/
  ``ask_stream()``/``invoke()``/``resume()``, inherited from
  :class:`~parrot.clients.bedrock.BedrockConverseBase`.
- **Voice** (Nova Sonic / Nova 2 Sonic): ``stream_voice()``, from
  :class:`~parrot.clients.nova.audio.NovaAudio`. Requires the
  Pre-Alpha ``aws_sdk_bedrock_runtime`` package (Python >= 3.12) —
  only at first call, never for text/generation-only usage.
- **Generation** (Nova Canvas / Nova Reel): ``generate_image()``/
  ``video_generation()``, from
  :class:`~parrot.clients.nova.generation.NovaGeneration`.

Credentials (``aws_id``) are resolved by
:class:`~parrot.clients.bedrock.BedrockConverseBase` from
``parrot.conf::AWS_CREDENTIALS`` (correct keys, ``'default'``
fallback) — see that class for the full resolution order.

Nova 2 Lite and Nova Premier have NO in-region model access; they
require a geo/global inference-profile prefix (``us.``/``eu.``/
``jp.``/``global.``). ``region_prefix`` therefore DEFAULTS to
``"us"`` here (unlike :class:`BedrockConverseClient`, whose default is
``None``) so the default model resolves to
``us.amazon.nova-2-lite-v1:0`` out of the box. Override
``region_prefix`` for EU/JP deployments, or pass ``region_prefix=None``
to opt out entirely for in-region custom deployments.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `aws_id` | `Optional[str]` | `None` | Optional ``AWS_CREDENTIALS`` profile name. See :class:`~parrot.clients.bedrock.BedrockConverseBase` for the full resolution order. |
| `region` | `Optional[str]` | `None` | AWS region for the Bedrock Runtime endpoint. |
| `profile` | `Optional[str]` | `None` | Optional named AWS profile, passed to ``aioboto3.Session``. |
| `region_prefix` | `Optional[str]` | `'us'` | Cross-region inference-profile prefix. Defaults to ``"us"`` — Nova 2 Lite/Premier require a geo/global prefix; pass ``None`` to opt out for in-region custom deployments, or ``"eu"``/``"jp"``/``"global"`` for other regions. |
| `guardrail_id` | `Optional[str]` | `None` | Bedrock guardrail identifier. |
| `guardrail_version` | `Optional[str]` | `None` | Bedrock guardrail version. |
| `voice_id` | `str` | `'matthew'` | Default Nova Sonic synthesis voice (e.g. ``"matthew"``, ``"tiffany"``, ``"amy"``). Overridable per-call via ``stream_voice(voice_id=...)`` (spec §8 resolved). |
| `aws_access_key` | `Optional[str]` | `None` | AWS access key ID. See ``BedrockConverseBase``. |
| `aws_secret_key` | `Optional[str]` | `None` | AWS secret access key. See ``BedrockConverseBase``. |
| `aws_session_token` | `Optional[str]` | `None` | Optional STS session token. See ``BedrockConverseBase``. |
| `**kwargs` |  | `{}` | Forwarded to :class:`~parrot.clients.bedrock.BedrockConverseBase` (and, through it, :class:`~parrot.clients.base.AbstractClient`). |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `client_type` | `str` |  |
| `client_name` | `str` |  |
| `provider_keys` | `tuple[str, ...]` |  |
| `models` | `type[Enum]` |  |
| `deprecated_models` | `dict` |  |
| `voice_capabilities` | `VoiceCapabilities` | Describe what Nova 2 Sonic natively supports today (FEAT-418).  This descriptor reflects *current* behavior only. Nova already honors per-call ``temperature``/``max_tokens``/``top_p`` and ``parallel_tool_execution`` via ``**kwargs``/``options`` (``nova/audio.py``) and already emits ``metadata["reconnect_required"]`` at its ``_CONNECTION_LIMIT_SECONDS`` session limit (``nova/audio.py``) — so those flags are ``True`` from day one, unlike Gemini's. ``native_stt_only`` is ``False``: Nova always generates a spoken response even when ``stt_only=True`` is requested — accepted explicitly as of TASK-2170, never filtered (spec §8 resolved decision). ``supports_per_call_voice``/``supports_top_p`` are already exercised today, and as of TASK-2169 the requested voice is also validated against :data:`~parrot.clients.nova.audio.NOVA_VOICE_CATALOG` (with a warned fallback) instead of being passed through unchecked. |

## Alias `NovaGeneration`

Re-exported from [`parrot.clients.amazon.nova.generation.NovaGeneration`](API-Reference-parrot.clients.amazon.nova.generation).

## Alias `RETIRED_MODELS`

Re-exported from [`parrot.clients.amazon.models.RETIRED_MODELS`](API-Reference-parrot.clients.amazon.models).

## Alias `VoiceCapabilities`

Re-exported from [`parrot.models.voice.VoiceCapabilities`](API-Reference-parrot.models.voice).

## Alias `VoiceProvider`

Re-exported from [`parrot.models.voice.VoiceProvider`](API-Reference-parrot.models.voice).
