# parrot.mcp.portability

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/mcp/portability.py)

Shared command-form decision for installer emitters.

## Attribute `BAKED_NOTE_TEMPLATE`

Type: `str`

## Class `PortableDecision`

Chosen form, provenance and optional fallback explanation.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `portable` | `bool` |  |  |
| `reason` | `PortableReason` |  |  |
| `note` | `str \| None` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `portable` | `bool` |  |  |
| `reason` | `PortableReason` |  |  |
| `note` | `str \| None` |  |  |

## Attribute `PortableReason`

## Alias `managed_launcher_on_path`

Re-exported from [`parrot.launcher.managed_launcher_on_path`](API-Reference-parrot.launcher).

## Function `resolve_portable_mode`

Resolve explicit, sticky, launcher and baked-fallback choices in that order.

`resolve_portable_mode(explicit: bool | None, *, current: bool | None) -> PortableDecision`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `explicit` | `bool \| None` |  |  |
| `current` | `bool \| None` |  |  |

Returns: `PortableDecision`
