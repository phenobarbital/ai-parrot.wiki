# parrot.interagent.bus_codec

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/interagent/bus_codec.py)

Bytes-safe mapping of Squawk messages onto a JSON EventEnvelope.payload (Squawk-owned convention, spec §8 Q2).

## Attribute `BusMessage`

## Class `BusPayloadSerializer`

{'kind', 'v', 'data'} with every bytes field as {'__b64__': ...}. No pycapnp; FEAT-747 M9 imports exactly this.

### Method `BusPayloadSerializer.to_payload`

Serialize a bus message to a JSON-safe payload dict.

`to_payload(message: BusMessage) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `BusMessage` |  | The bus message to serialize. |

Returns: `dict[str, Any]` — A dict with 'kind', 'v', and 'data' keys. All bytes fields are encoded as {'__b64__': '<base64>'}.

### Method `BusPayloadSerializer.from_payload`

Deserialize an untrusted JSON payload to a bus message.

Any ``caller`` in the payload is discarded: the server sets it from the
handshake / envelope metadata, so a peer cannot assert another identity.
Every malformed input — wrong shape, bad base64, oversized bytes field,
unknown kind/version or failed validation — raises the same error.

`from_payload(payload: dict[str, Any]) -> BusMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `dict[str, Any]` |  | A dict with 'kind', 'v', and 'data' keys. |

Returns: `BusMessage` — The deserialized bus message.

Raises:

- `SquawkError` — ``UPSTREAM_FAILED`` / ``malformed`` for any malformed payload.

## Alias `CallMessage`

Re-exported from [`parrot.interagent.messages.CallMessage`](API-Reference-parrot.interagent.messages).

## Alias `CancelMessage`

Re-exported from [`parrot.interagent.messages.CancelMessage`](API-Reference-parrot.interagent.messages).

## Attribute `MAX_BYTES_FIELD`

## Alias `ProgressMessage`

Re-exported from [`parrot.interagent.messages.ProgressMessage`](API-Reference-parrot.interagent.messages).

## Alias `ResultMessage`

Re-exported from [`parrot.interagent.messages.ResultMessage`](API-Reference-parrot.interagent.messages).

## Alias `SquawkError`

Re-exported from [`parrot.interagent.errors.SquawkError`](API-Reference-parrot.interagent.errors).

## Alias `SquawkErrorCode`

Re-exported from [`parrot.interagent.errors.SquawkErrorCode`](API-Reference-parrot.interagent.errors).

## Attribute `VERSION`
