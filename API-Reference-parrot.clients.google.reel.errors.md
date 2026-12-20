# parrot.clients.google.reel.errors

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-client-google/src/parrot/clients/google/reel/errors.py)

Structured error taxonomy and provider-error classification for video reels.

Implements spec module M2 ("Profile registry & error taxonomy") of
``sdd/specs/video-reel-omni-veo-reliability.spec.md`` §3: a stable
``ReelErrorCode`` enum, the ``ReelError``/``ReelValidationError`` exception
pair, and ``classify_provider_error()`` — the single entry point that turns a
raw provider/local failure into a structured, stable-coded error using only
structured status/reason fields (never message substring inference).

Safety, auth and invalid-configuration failures are always terminal
(``retryable=False``); only quota, timeout and generic provider failures may
be marked retryable, and even then only for bounded, safe reads/downloads —
never as authorization to resubmit generation (see spec §2 item 10).

## Class `DownloadFailure`

Normalizes a local/transport failure while downloading generated media.

## Class `FilteredOutputError`

Normalizes an empty/safety-filtered successful response (no HTTP error
was raised, but the provider returned no usable content).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  | Description of what was filtered/empty. |
| `reason` | `Optional[str]` | `None` | Structured provider reason string, if one was reported (e.g. ``"SAFETY"``, ``"PROHIBITED_CONTENT"``, ``"RECITATION"``, ``"BLOCKLIST"``). ``None`` means no structured reason was given. |
| `operation_id` | `Optional[str]` | `None` | The operation's provider-assigned ID, if known. |

## Class `MediaValidationFailure`

Normalizes a local failure validating downloaded/decoded media
(unreadable file, MIME mismatch, zero bytes, corrupt container, ...).

## Class `OperationFailure`

Normalizes a terminal long-running-operation error (e.g. Veo's
``operation.error``) so it can be passed through :func:`classify_provider_error`.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  | Provider-reported error message. |
| `code` | `Optional[Any]` | `None` | Provider-reported status/error code, if any (int or gRPC string). |
| `operation_id` | `Optional[str]` | `None` | The operation's provider-assigned ID, if known. |

## Class `ReelError`

Structured, stable-coded error for any stage of reel generation.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `ReelErrorCode` |  | Stable :class:`ReelErrorCode` identifying the failure category. |
| `message` | `str` |  | Human-readable, redacted description (no credentials/base64). |
| `stage` | `str` |  | Pipeline stage where the failure occurred (e.g. ``"veo_submit"``). |
| `scene_index` | `Optional[int]` | `None` | Original scene index, if the failure is scene-scoped. |
| `retryable` | `bool` | `False` | Whether a bounded, safe retry (read/download only, never a generation resubmission) is permitted for this failure. |
| `operation_id` | `Optional[str]` | `None` | Provider long-running operation ID, if one was issued. |

## Class `ReelErrorCode`

Stable, spec-defined error codes for video-reel generation failures.

## Class `ReelValidationError`

Raised before any paid provider call (config/registry validation).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `ReelErrorCode` |  |  |
| `message` | `str` |  |  |
| `stage` | `str` | `'validation'` |  |
| `scene_index` | `Optional[int]` | `None` |  |

## Function `classify_provider_error`

Maps a provider or local failure to a structured, stable-coded ``ReelError``.

Classifies ``google.genai.errors.APIError`` (including ``ClientError``/
``ServerError``) using structured ``status``/reason fields, plus the
local normalization types defined in this module for terminal operation
errors (:class:`OperationFailure`), filtered/empty output
(:class:`FilteredOutputError`), download failures
(:class:`DownloadFailure`) and local media failures
(:class:`MediaValidationFailure`). Safety, auth and invalid-configuration
failures are always terminal (``retryable=False``).

``asyncio.CancelledError`` is always re-raised unchanged so cooperative
cancellation is never swallowed or reclassified.

`classify_provider_error(exc: BaseException, *, stage: str, scene_index: Optional[int] = None) -> ReelError`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `exc` | `BaseException` |  | The exception to classify. |
| `stage` | `str` |  | Pipeline stage the exception occurred in (e.g. ``"veo_submit"``). |
| `scene_index` | `Optional[int]` | `None` | Original scene index, if the failure is scene-scoped. |

Returns: `ReelError` — class:`ReelError` with a stable code, redacted message and retryable flag.

Raises:

- `asyncio.CancelledError` — Re-raised unchanged, never classified.
