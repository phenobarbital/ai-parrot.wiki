# parrot.clients.amazon.nova.generation

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-client-amazon/src/parrot/clients/amazon/nova/generation.py)

NovaGeneration — Nova Canvas image + Nova Reel video generation (FEAT-315).

Capability mixin composed into
:class:`~parrot.clients.amazon.nova.client.NovaClient` alongside
``BedrockConverseBase`` and ``NovaAudio`` (spec ``novaclient-amazon-aws``
§2/§3 Module 4), with method names mirroring
:class:`~parrot.clients.google.generation.GoogleGeneration`
(``generate_image``, ``video_generation``) so callers can swap providers.
Scope is minimal parity (spec §8 resolved U4): no batch variants, no reel
assembly, no speech.

AWS facts (verified 2026-07-17, spec §6 "Verified AWS Facts"):

- Nova Canvas (``amazon.nova-canvas-v1:0``): synchronous ``invoke_model``,
  ``taskType: "TEXT_IMAGE"``, base64 images in the response body.
- Nova Reel (``amazon.nova-reel-v1:0``): ``start_async_invoke`` →
  ``get_async_invoke`` polling ONLY (no synchronous API). Requires
  ``outputDataConfig.s3OutputDataConfig.s3Uri``.

See ``sdd/specs/novaclient-amazon-aws.spec.md`` (§3 Module 4) for the full
design.

Retired (2026-12-07): AWS took Nova Canvas and Nova Reel out of service on
2026-09-30 and names no replacement. Both stay the defaults so the methods
fail fast: ``translate()`` raises
:class:`~parrot.clients.amazon.models.RetiredModelError` before any S3 or
Bedrock call is made.

## Alias `AIMessage`

Re-exported from [`parrot.models.responses.AIMessage`](API-Reference-parrot.models.responses).

## Alias `AIMessageFactory`

Re-exported from [`parrot.models.responses.AIMessageFactory`](API-Reference-parrot.models.responses).

## Alias `AWS_CREDENTIALS`

Re-exported from [`parrot.conf.AWS_CREDENTIALS`](API-Reference-parrot.conf).

## Alias `CompletionUsage`

Re-exported from [`parrot.models.basic.CompletionUsage`](API-Reference-parrot.models.basic).

## Alias `InvokeError`

Re-exported from [`parrot.exceptions.InvokeError`](API-Reference-parrot.exceptions).

## Class `NovaGeneration`

Nova Canvas (image) + Nova Reel (video) generation mixin.

Plain mixin — defines NO ``__init__`` (MRO constraint, spec §7) and
reads the following attributes from the composed client (set by
:class:`~parrot.clients.amazon.nova.client.NovaClient` / inherited from
``BedrockConverseBase``): ``self._translate_model(model)``,
``self._ensure_client()`` (per-loop cached ``aioboto3`` Bedrock Runtime
client), ``self._aws_id``, ``self._aws_access_key``,
``self._aws_secret_key``, ``self._aws_session_token``, ``self._region``,
``self._profile``, ``self.logger``.

### Method `NovaGeneration.generate_image`

Generate image(s) via Amazon Nova Canvas.

`generate_image(prompt: str, *, model: Optional[str] = None, negative_prompt: Optional[str] = None, number_of_images: int = 1, width: int = 1024, height: int = 1024, seed: Optional[int] = None, output_directory: Optional[Union[str, Path]] = None, as_base64: bool = False, **kwargs: Any) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | Text prompt describing the image. |
| `model` | `Optional[str]` | `None` | Model override. Defaults to ``"nova-canvas"``. |
| `negative_prompt` | `Optional[str]` | `None` | Optional text describing what to avoid. |
| `number_of_images` | `int` | `1` | Number of candidate images to request. |
| `width` | `int` | `1024` | Output image width in pixels. |
| `height` | `int` | `1024` | Output image height in pixels. |
| `seed` | `Optional[int]` | `None` | Optional generation seed for reproducibility. |
| `output_directory` | `Optional[Union[str, Path]]` | `None` | When given, decoded images are saved here as PNG files (async write via ``aiofiles``). |
| `as_base64` | `bool` | `False` | When ``True``, ``AIMessage.output`` carries the raw base64 strings instead of saved file paths. |
| `**kwargs` | `Any` | `{}` | Reserved for future Canvas parameters. |

Returns: `AIMessage` — class:`AIMessage` with ``images`` (saved file paths, if ``output_directory`` was given) and ``output`` (base64 strings or file paths per ``as_base64``).

Raises:

- `RetiredModelError` — When the model has reached end of life — the
default ``"nova-canvas"`` has, since 2026-09-30.

### Method `NovaGeneration.video_generation`

Generate a video via Amazon Nova Reel.

Runs the mandatory ``start_async_invoke`` → ``get_async_invoke``
polling cycle (Nova Reel has NO synchronous API) and downloads the
finished MP4 from S3 into *output_directory*.

`video_generation(prompt: str, *, model: Optional[str] = None, reference_image: Optional[Union[str, Path]] = None, duration: int = 6, output_directory: Optional[Union[str, Path]] = None, s3_output_uri: Optional[str] = None, poll_interval: float = 10.0, timeout: float = 900.0, **kwargs: Any) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | Text prompt describing the video. |
| `model` | `Optional[str]` | `None` | Model override. Defaults to ``"nova-reel"``. |
| `reference_image` | `Optional[Union[str, Path]]` | `None` | Optional path to a starting-frame image. |
| `duration` | `int` | `6` | Video duration in seconds. |
| `output_directory` | `Optional[Union[str, Path]]` | `None` | Directory the finished MP4 is downloaded to. Defaults to the current working directory. |
| `s3_output_uri` | `Optional[str]` | `None` | Mandatory S3 output location override. Falls back to ``AWS_CREDENTIALS[self._aws_id]["bucket_name"]``. |
| `poll_interval` | `float` | `10.0` | Seconds between ``get_async_invoke`` polls. |
| `timeout` | `float` | `900.0` | Maximum seconds to wait for job completion. |
| `**kwargs` | `Any` | `{}` | Reserved for future Reel parameters. |

Returns: `AIMessage` — class:`AIMessage` whose ``output``/``images`` (well, the local MP4 path is exposed via ``output``) point at the downloaded video file.

Raises:

- `RetiredModelError` — When the model has reached end of life — the
default ``"nova-reel"`` has, since 2026-09-30. Raised before
the S3 output location is resolved.
- `ValueError` — When no S3 output location can be resolved.
- `InvokeError` — When the Reel job reaches ``Failed`` status or
does not complete within *timeout*.

## Alias `translate_bedrock_model`

Re-exported from [`parrot.clients.amazon.models.translate`](API-Reference-parrot.clients.amazon.models).
