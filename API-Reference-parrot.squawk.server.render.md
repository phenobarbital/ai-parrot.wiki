# parrot.squawk.server.render

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-squawk/src/parrot/squawk/server/render.py)

The only human-readable view of Squawk traffic (D2): ledger entries and stored bus envelopes.

## Alias `BusPayloadSerializer`

Re-exported from [`parrot.interagent.BusPayloadSerializer`](API-Reference-parrot.interagent).

## Alias `CallMessage`

Re-exported from [`parrot.interagent.CallMessage`](API-Reference-parrot.interagent).

## Alias `CancelMessage`

Re-exported from [`parrot.interagent.CancelMessage`](API-Reference-parrot.interagent).

## Alias `ProgressMessage`

Re-exported from [`parrot.interagent.ProgressMessage`](API-Reference-parrot.interagent).

## Alias `ResultMessage`

Re-exported from [`parrot.interagent.ResultMessage`](API-Reference-parrot.interagent).

## Alias `ServedLedgerEntry`

Re-exported from [`parrot.interagent.ServedLedgerEntry`](API-Reference-parrot.interagent).

## Function `render_entry`

One line per field group; never payloads.

`render_entry(e: ServedLedgerEntry) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `e` | `ServedLedgerEntry` |  |  |

Returns: `str`

## Function `render_envelope`

Decode a bus payload (BusPayloadSerializer) and pretty-print it; bytes fields become digests.

`render_envelope(payload: dict[str, Any]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `dict[str, Any]` |  |  |

Returns: `str`
