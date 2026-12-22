# parrot.mcp.toolkit_install

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/mcp/toolkit_install.py)

Host-agnostic orchestration for `parrot toolkits` (FEAT-570, spec §3 M6).

Joins packaged templates x declared config x per-host entry state, and performs
the four mutations. wikitoolkit is never included — it belongs to
`parrot claude install`.

## Alias `AGENT_TOOLKIT_CLASS_PATH`

Re-exported from [`parrot.mcp.toolkit_config.AGENT_TOOLKIT_CLASS_PATH`](API-Reference-parrot.mcp.toolkit_config).

## Class `ActionReport`

What one mutation did, including per-host failures (never raised).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `actions` | `list[str]` |  |  |
| `warnings` | `list[str]` |  |  |
| `failed_hosts` | `dict[HostKind, str]` |  |  |

## Alias `HostEntryState`

Re-exported from [`parrot.mcp.hosts.HostEntryState`](API-Reference-parrot.mcp.hosts).

## Alias `HostKind`

Re-exported from [`parrot.mcp.hosts.HostKind`](API-Reference-parrot.mcp.hosts).

## Alias `REPO_ROOT_PLACEHOLDER`

Re-exported from [`parrot.mcp.toolkit_seed.REPO_ROOT_PLACEHOLDER`](API-Reference-parrot.mcp.toolkit_seed).

## Class `ToolkitRow`

One packaged template joined with its declared and per-host state.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `summary` | `str` |  |  |
| `class_path` | `str` |  |  |
| `state` | `ToolkitState` |  |  |
| `requires_llm` | `bool` | `False` |  |
| `requires_dist` | `tuple[str, ...]` | `()` |  |
| `dist_available` | `bool` | `True` |  |
| `requires_pip` | `tuple[str, ...]` | `()` |  |
| `post_install` | `tuple[str, ...]` | `()` |  |
| `requires_env` | `tuple[str, ...]` | `()` |  |
| `drift` | `list[str]` |  |  |
| `hosts` | `list[HostEntryState]` |  |  |

## Class `ToolkitState`

## Function `agent_inventory`

Return one row per exposable agent and per orphaned installed agent section.

`agent_inventory(root: Path, hosts: Sequence[HostKind] | None = None) -> list[ToolkitRow]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `hosts` | `Sequence[HostKind] \| None` | `None` |  |

Returns: `list[ToolkitRow]`

## Alias `agent_section_name`

Re-exported from [`parrot.mcp.toolkit_config.agent_section_name`](API-Reference-parrot.mcp.toolkit_config).

## Alias `available_templates`

Re-exported from [`parrot.mcp.toolkit_seed.available_templates`](API-Reference-parrot.mcp.toolkit_seed).

## Alias `detect_hosts`

Re-exported from [`parrot.mcp.hosts.detect_hosts`](API-Reference-parrot.mcp.hosts).

## Function `dist_available`

True when every named distribution is importable, WITHOUT importing it.

Uses `importlib.util.find_spec`, never `import_module`: `inventory()` backs
`parrot toolkits list`, which must import no toolkit class (AC1). An empty
`requires_dist` means core-only and is always True.

`dist_available(requires_dist: Sequence[str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `requires_dist` | `Sequence[str]` |  |  |

Returns: `bool`

## Alias `get_adapter`

Re-exported from [`parrot.mcp.hosts.get_adapter`](API-Reference-parrot.mcp.hosts).

## Function `install_agent_toolkits`

Resolve, seed, reconcile, and approve agent sections atomically before the first write.

`install_agent_toolkits(root: Path, agents: Sequence[str], hosts: Sequence[HostKind], *, portable: bool | None = None) -> ActionReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `agents` | `Sequence[str]` |  |  |
| `hosts` | `Sequence[HostKind]` |  |  |
| `portable` | `bool \| None` | `None` |  |

Returns: `ActionReport`

Raises:

- `ValueError` — An agent cannot be exposed, two agents share a section name, or the config is malformed.

## Function `install_toolkits`

Seed and register toolkits with the caller's explicit or inferred form.

Order: preflight -> seed -> reconcile -> approvals. Preflight raises BEFORE any
write, so an unknown name leaves the config byte-identical (AC8).

`install_toolkits(root: Path, names: Sequence[str], hosts: Sequence[HostKind], *, portable: bool | None = None) -> ActionReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `names` | `Sequence[str]` |  |  |
| `hosts` | `Sequence[HostKind]` |  |  |
| `portable` | `bool \| None` | `None` |  |

Returns: `ActionReport`

Raises:

- `ValueError` — any name is unknown, or the existing config is malformed.

## Function `inventory`

One row per packaged template: state, drift, dependency and per-host status.

wikitoolkit is never a row. Imports no toolkit class.

`inventory(root: Path, hosts: Sequence[HostKind] | None = None) -> list[ToolkitRow]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `hosts` | `Sequence[HostKind] \| None` | `None` |  |

Returns: `list[ToolkitRow]`

## Alias `is_agent_section`

Re-exported from [`parrot.mcp.toolkit_config.is_agent_section`](API-Reference-parrot.mcp.toolkit_config).

## Alias `load_template`

Re-exported from [`parrot.mcp.toolkit_seed.load_template`](API-Reference-parrot.mcp.toolkit_seed).

## Alias `load_toolkits_config`

Re-exported from [`parrot.mcp.toolkit_config.load_toolkits_config`](API-Reference-parrot.mcp.toolkit_config).

## Alias `preflight_seed`

Re-exported from [`parrot.mcp.toolkit_seed.preflight_seed`](API-Reference-parrot.mcp.toolkit_seed).

## Alias `remove_section`

Re-exported from [`parrot.mcp.toolkit_seed.remove_section`](API-Reference-parrot.mcp.toolkit_seed).

## Alias `seed_agent_sections`

Re-exported from [`parrot.mcp.toolkit_seed.seed_agent_sections`](API-Reference-parrot.mcp.toolkit_seed).

## Alias `seed_toolkit_sections`

Re-exported from [`parrot.mcp.toolkit_seed.seed_toolkit_sections`](API-Reference-parrot.mcp.toolkit_seed).

## Alias `set_section_enabled`

Re-exported from [`parrot.mcp.toolkit_seed.set_section_enabled`](API-Reference-parrot.mcp.toolkit_seed).

## Function `set_toolkits_enabled`

Toggle sections and reconcile while retaining all existing approval semantics.

`set_toolkits_enabled(root: Path, names: Sequence[str], enabled: bool, hosts: Sequence[HostKind], *, portable: bool | None = None) -> ActionReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `names` | `Sequence[str]` |  |  |
| `enabled` | `bool` |  |  |
| `hosts` | `Sequence[HostKind]` |  |  |
| `portable` | `bool \| None` | `None` |  |

Returns: `ActionReport`

## Alias `template_drift`

Re-exported from [`parrot.mcp.toolkit_seed.template_drift`](API-Reference-parrot.mcp.toolkit_seed).

## Function `uninstall_toolkits`

Remove `names`' sections and their host entries. Removes CONFIG ONLY.

Per spec §8 Q2 this NEVER deletes a toolkit's on-disk artifacts (scraping
plans, db results) — operator data is not ours to delete.

`uninstall_toolkits(root: Path, names: Sequence[str], hosts: Sequence[HostKind]) -> ActionReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `names` | `Sequence[str]` |  |  |
| `hosts` | `Sequence[HostKind]` |  |  |

Returns: `ActionReport`
