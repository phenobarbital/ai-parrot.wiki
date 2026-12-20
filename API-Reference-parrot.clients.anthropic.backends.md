# parrot.clients.anthropic.backends

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-client-anthropic/src/parrot/clients/anthropic/backends.py)

Composable backend strategy objects for AnthropicClient (FEAT-232).

Each backend encapsulates the SDK-client construction and model-ID
translation for one Anthropic transport:

- ``DirectBackend``       — direct Anthropic API (``AsyncAnthropic``).
- ``BedrockBackend``      — AWS Bedrock (``AsyncAnthropicBedrock``).
- ``AWSWorkspaceBackend`` — Claude-on-AWS workspace (``AsyncAnthropicAWS``).

``AnthropicClient.__init__`` resolves credentials from parrot.conf → env →
``None`` (SDK chain) and passes the resolved values to the chosen backend
via ``__init__``.  ``AnthropicClient.get_client()`` delegates to
``backend.build_client()``.

Usage::

    backend = BedrockBackend(
        aws_region="us-east-1",
        aws_access_key="AKIA...",
        aws_secret_key="...",
        aws_session_token=None,
        region_prefix="us",
    )
    sdk_client = await backend.build_client()
    translated = backend.translate_model("claude-sonnet-4-6")

## Class `AWSWorkspaceBackend`

Backend strategy for Claude-on-AWS (``AsyncAnthropicAWS``).

Both ``aws_region`` **and** ``workspace_id`` are mandatory — the SDK
raises at construction time if either is missing with no fallback.
This backend validates them eagerly in ``build_client()`` and raises a
clear ``ValueError`` naming the env var to set.

The SDK parameter is ``workspace_id`` (NOT ``aws_workspace_id``); the
conf/env constant is ``ANTHROPIC_AWS_WORKSPACE_ID``, which is mapped
to ``workspace_id`` at the call site.

AWS credentials are optional (``aws_access_key`` / ``aws_secret_key``
/ ``aws_session_token`` / ``aws_profile``); pass ``None`` to let the
SDK use the standard AWS chain.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `aws_region` | `Optional[str]` | `None` | AWS region — **mandatory**. |
| `workspace_id` | `Optional[str]` | `None` | Claude-on-AWS workspace ID — **mandatory**. |
| `api_key` | `Optional[str]` | `None` | The workspace API key (``ANTHROPIC_AWS_API_KEY``). This is a DIFFERENT credential from the direct ``ANTHROPIC_API_KEY``, which is not valid against a workspace.  ``None`` → the SDK falls back to SigV4 with the AWS credentials below. |
| `aws_access_key` | `Optional[str]` | `None` | AWS access key ID.  ``None`` → SDK chain. |
| `aws_secret_key` | `Optional[str]` | `None` | AWS secret access key.  ``None`` → SDK chain. |
| `aws_session_token` | `Optional[str]` | `None` | Optional STS session token.  ``None`` → omitted. |
| `aws_profile` | `Optional[str]` | `None` | Optional AWS profile name.  ``None`` → omitted. |

### Method `AWSWorkspaceBackend.build_client`

Build and return an ``AsyncAnthropicAWS`` SDK client.

Validates that ``aws_region`` and ``workspace_id`` are non-empty
before constructing the SDK client (the SDK raises otherwise with an
unhelpful message).

`build_client() -> 'AsyncAnthropicAWS'`

Returns: `'AsyncAnthropicAWS'` — An ``AsyncAnthropicAWS`` instance.

Raises:

- `ValueError` — When ``aws_region`` or ``workspace_id`` is missing,
with a message naming the corresponding env var to set.
- `ImportError` — When ``anthropic[aws]`` is not installed, with a
hint to install ``ai-parrot[bedrock]``.

### Method `AWSWorkspaceBackend.translate_model`

Identity — AWS-workspace uses public model IDs unchanged.

`translate_model(model: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  | Public model ID string. |

Returns: `str` — The same *model* string unchanged.

## Class `AnthropicBackendProtocol`

Structural protocol for Anthropic backend strategies.

All three concrete backends (``DirectBackend``, ``BedrockBackend``,
``AWSWorkspaceBackend``) satisfy this protocol.  Annotating
``AnthropicClient._backend`` against it gives type-checkers and IDEs
precise completion without requiring a shared ABC.

### Method `AnthropicBackendProtocol.build_client`

`build_client()`

### Method `AnthropicBackendProtocol.translate_model`

`translate_model(model: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  |  |

Returns: `str`

## Class `BedrockBackend`

Backend strategy for AWS Bedrock (``AsyncAnthropicBedrock``).

Translates public model IDs to Bedrock IDs via
:func:`parrot.clients.amazon.models.translate` before every SDK call.
AWS credentials are optional — pass ``None`` to fall through to the
standard AWS credential chain (``~/.aws/credentials`` / IAM role / IMDS).

Requires Claude 4.7 or later: anthropic SDK 2.x sends API version
``2026-10-21``, which Bedrock accepts only for Claude 4.7+ models.
Opus/Sonnet 4.6, Haiku 4.5 and older fail on this backend; call them
through :class:`~parrot.clients.amazon.bedrock.BedrockConverseClient`.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `aws_region` | `Optional[str]` | `None` | AWS region (e.g. ``"us-east-1"``). |
| `aws_access_key` | `Optional[str]` | `None` | AWS access key ID.  ``None`` → SDK chain. |
| `aws_secret_key` | `Optional[str]` | `None` | AWS secret access key.  ``None`` → SDK chain. |
| `aws_session_token` | `Optional[str]` | `None` | Optional STS session token.  ``None`` → omitted. |
| `region_prefix` | `Optional[str]` | `None` | Cross-region inference-profile prefix (``"us"``, ``"eu"``, ``"apac"``).  ``None`` → no prefix. |
| `api_key` | `Optional[str]` | `None` | Bedrock API key (bearer token).  When set it is the only credential passed to the SDK: the AWS keys are dropped, because the SDK refuses both together.  ``None`` → the SDK reads ``AWS_BEARER_TOKEN_BEDROCK`` from the process env itself. |

### Method `BedrockBackend.build_client`

Build and return an ``AsyncAnthropicBedrock`` SDK client.

Passes ``None`` credentials through so the SDK falls back to the
standard AWS credential chain when they are absent.

`build_client() -> 'AsyncAnthropicBedrock'`

Returns: `'AsyncAnthropicBedrock'` — An ``AsyncAnthropicBedrock`` instance.

Raises:

- `ImportError` — When ``anthropic[aws]`` is not installed, with a
hint to install ``ai-parrot[bedrock]``.

### Method `BedrockBackend.translate_model`

Translate *model* to its AWS Bedrock ID.

Delegates to :func:`parrot.clients.amazon.models.translate` with the
configured ``region_prefix``.

`translate_model(model: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  | Public or Bedrock model ID string. |

Returns: `str` — Translated Bedrock model ID string.

## Class `DirectBackend`

Backend strategy for the direct Anthropic API (``AsyncAnthropic``).

This reproduces the current ``get_client()`` behaviour so that adding
``backend`` to ``AnthropicClient`` is a no-op when ``backend="direct"``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `api_key` | `Optional[str]` | `None` | Anthropic API key.  Pass ``None`` to let the SDK read the ``ANTHROPIC_API_KEY`` environment variable. |

### Method `DirectBackend.build_client`

Build and return an ``AsyncAnthropic`` SDK client.

`build_client() -> 'AsyncAnthropic'`

Returns: `'AsyncAnthropic'` — An ``AsyncAnthropic`` instance configured with ``max_retries=2``.

Raises:

- `ImportError` — When the ``anthropic`` SDK is not installed, with a
hint to install ``ai-parrot[anthropic]``.

### Method `DirectBackend.translate_model`

Identity — direct API uses public model IDs unchanged.

`translate_model(model: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  | Public model ID string. |

Returns: `str` — The same *model* string unchanged.
