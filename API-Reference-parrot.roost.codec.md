# parrot.roost.codec

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/roost/codec.py)

Envelope codecs (FEAT-747 M9, resolved Q2). Sync, bytes-safe.

## Alias `AgentAddress`

Re-exported from [`parrot.roost.messages.AgentAddress`](API-Reference-parrot.roost.messages).

## Class `EnvelopeCodec`

Synchronous codec for a Roost message and its envelope.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `content_type` | `str` |  |

### Method `EnvelopeCodec.encode`

Encode *msg* as bytes.

`encode(msg: RoostMessage) -> bytes`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `msg` | `RoostMessage` |  |  |

Returns: `bytes`

### Method `EnvelopeCodec.decode`

Decode *data* into a Roost message.

`decode(data: bytes) -> RoostMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `bytes` |  |  |

Returns: `RoostMessage`

## Alias `FailureInfo`

Re-exported from [`parrot.roost.messages.FailureInfo`](API-Reference-parrot.roost.messages).

## Class `JsonEnvelopeCodec`

Roost's fallback codec (dev, tests, satellite-less deployments).

### Method `JsonEnvelopeCodec.encode`

Encode a message and the structural envelope fields as JSON bytes.

`encode(msg: RoostMessage) -> bytes`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `msg` | `RoostMessage` |  |  |

Returns: `bytes`

Raises:

- `UnencodableContent` — The message content is not JSON-compatible.

### Method `JsonEnvelopeCodec.decode`

Decode JSON bytes, rebuilding a local envelope and typed content when importable.

`decode(data: bytes) -> RoostMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `bytes` |  |  |

Returns: `RoostMessage`

## Alias `LocalEnvelope`

Re-exported from [`parrot.roost.messages.LocalEnvelope`](API-Reference-parrot.roost.messages).

## Alias `RoostMessage`

Re-exported from [`parrot.roost.messages.RoostMessage`](API-Reference-parrot.roost.messages).

## Alias `TraceContext`

Re-exported from [`parrot.core.events.lifecycle.TraceContext`](API-Reference-parrot.core.events.lifecycle).

## Class `UnencodableContent`

Content is neither a Pydantic model, a JSON value nor a handle id — move it to a handle first.

## Attribute `logger`
