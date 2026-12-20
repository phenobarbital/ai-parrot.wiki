# parrot.mcp.portability

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/mcp/portability.py)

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

## Function `project_venv_active`

Whether the running interpreter's venv (``sys.prefix``) lives inside ``root`` — a repo-only install.

`project_venv_active(root: Path | None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path \| None` |  | Repository root, or ``None`` when the caller has none. |

Returns: `bool` — ``False`` for ``root=None``; never raises (an OSError while resolving paths returns False).

## Function `resolve_portable_mode`

Resolve explicit, sticky, launcher, project-venv and baked-fallback choices in that order.

`resolve_portable_mode(explicit: bool | None, *, current: bool | None, root: Path | None = None) -> PortableDecision`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `explicit` | `bool \| None` |  |  |
| `current` | `bool \| None` |  |  |
| `root` | `Path \| None` | `None` |  |

Returns: `PortableDecision`
