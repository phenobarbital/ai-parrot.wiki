# parrot.roost.squawk_bridge

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/roost/squawk_bridge.py)

The ONLY Roost module that names the Squawk satellite (FEAT-747 M11, resolved Q1).

Every satellite import is inside a function body; without the satellite Roost degrades, never fails.

## Alias `CapabilityMatch`

Re-exported from [`parrot.roost.directory.CapabilityMatch`](API-Reference-parrot.roost.directory).

## Alias `EnvelopeCodec`

Re-exported from [`parrot.roost.codec.EnvelopeCodec`](API-Reference-parrot.roost.codec).

## Alias `JsonEnvelopeCodec`

Re-exported from [`parrot.roost.codec.JsonEnvelopeCodec`](API-Reference-parrot.roost.codec).

## Alias `LocalEnvelope`

Re-exported from [`parrot.roost.messages.LocalEnvelope`](API-Reference-parrot.roost.messages).

## Alias `RoostMessage`

Re-exported from [`parrot.roost.messages.RoostMessage`](API-Reference-parrot.roost.messages).

## Attribute `SQUAWK_MODULE`

Type: `Final[str]`

## Class `SquawkCodecAdapter`

EnvelopeCodec over the satellite codec and bus payload serializer.

### Method `SquawkCodecAdapter.encode`

Encode a Roost message through the satellite payload and binary codecs.

`encode(msg: RoostMessage) -> bytes`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `msg` | `RoostMessage` |  |  |

Returns: `bytes`

### Method `SquawkCodecAdapter.decode`

Decode satellite bytes into a Roost message.

`decode(data: bytes) -> RoostMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `bytes` |  |  |

Returns: `RoostMessage`

## Class `SquawkUnavailable`

A satellite feature was required but ``parrot.squawk`` is not installed.

## Alias `ToolManager`

Re-exported from [`parrot.tools.manager.ToolManager`](API-Reference-parrot.tools.manager).

## Alias `TraceContext`

Re-exported from [`parrot.core.events.lifecycle.TraceContext`](API-Reference-parrot.core.events.lifecycle).

## Function `load_codec`

Return the satellite codec when available, otherwise the JSON fallback.

`load_codec() -> EnvelopeCodec`

Returns: `EnvelopeCodec`

## Attribute `logger`

## Function `mount_capabilities`

Mount each matched satellite capability, degrading to an empty list when unavailable.

`mount_capabilities(tool_manager: 'ToolManager', matches: Sequence[CapabilityMatch]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_manager` | `'ToolManager'` |  |  |
| `matches` | `Sequence[CapabilityMatch]` |  |  |

Returns: `list[str]`

## Function `new_envelope`

Return a satellite CallMessage when available, otherwise a LocalEnvelope.

`new_envelope(*, correlation_id: str, caller: str, trace: Optional[TraceContext] = None, budget_ms: Optional[int] = None, token_budget: Optional[int] = None, idempotency_key: Optional[str] = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `correlation_id` | `str` |  |  |
| `caller` | `str` |  |  |
| `trace` | `Optional[TraceContext]` | `None` |  |
| `budget_ms` | `Optional[int]` | `None` |  |
| `token_budget` | `Optional[int]` | `None` |  |
| `idempotency_key` | `Optional[str]` | `None` |  |

Returns: `Any`

## Function `resolve_authority`

Prefer verified token authority, falling back to the serialized permission context.

`resolve_authority(msg: RoostMessage) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `msg` | `RoostMessage` |  |  |

Returns: `Any`

## Function `squawk_available`

Return whether the satellite namespace resolves, cached per process.

`squawk_available() -> bool`

Returns: `bool`
