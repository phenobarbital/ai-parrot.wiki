# navrules._native

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/navrules/src/navrules/_native/__init__.py)

Native (Rust) backend shim.

Follows the querysource ``qs_parsers`` pattern: try the packaged extension,
then a top-level module (``maturin develop`` layout), else fall back to pure
Python with ``HAS_RUST = False``. The environment variable
``NAVRULES_DISABLE_RUST=1`` forces the fallback (used by the parity suite).

## Attribute `HAS_RUST`

## Alias `navrules/_native/_navrules/*`

Re-exported from [`navrules._native._navrules`](API-Reference-navrules._native).
