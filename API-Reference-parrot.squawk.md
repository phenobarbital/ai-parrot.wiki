# parrot.squawk

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-squawk/src/parrot/squawk/__init__.py)

Squawk — typed binary inter-agent protocol for parrot-to-parrot cross-network calls (FEAT-746).

The transport-free data contract lives in core ``parrot.interagent``; this package owns
the Cap'n Proto schema and codec, the RPC and bus carriers, the serving dispatcher and
policy gate, the served ledger, the blob store, the client toolkit and the adapters.

## Exports

This package resolves its public names from its submodules, so they are documented on the
pages listed below rather than here.

- `__version__`

## Submodules

- [`parrot.squawk.blobs`](API-Reference-parrot.squawk.blobs)
- [`parrot.squawk.client`](API-Reference-parrot.squawk.client)
- [`parrot.squawk.config`](API-Reference-parrot.squawk.config)
- [`parrot.squawk.contract`](API-Reference-parrot.squawk.contract)
- [`parrot.squawk.server`](API-Reference-parrot.squawk.server)
- [`parrot.squawk.telemetry`](API-Reference-parrot.squawk.telemetry)
