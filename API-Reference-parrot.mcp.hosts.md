# parrot.mcp.hosts

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/mcp/hosts.py)

One adapter contract over three asymmetric MCP hosts (FEAT-570, spec §3 M1).

Claude Code, Codex and Google Antigravity differ in config format, ownership
detection and — critically — scope: Google's primary config is USER-GLOBAL.
`parrot toolkits` talks to this protocol, never to a host's private helpers.

## Class `ClaudeAdapter`

Claude Code — repo `.mcp.json`, per-entry managed-shape ownership, approvals.

### Method `ClaudeAdapter.config_paths`

`config_paths(root: Path) -> tuple[Path, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `tuple[Path, ...]`

### Method `ClaudeAdapter.is_repo_scoped`

`is_repo_scoped() -> bool`

Returns: `bool`

### Method `ClaudeAdapter.inspect`

`inspect(root: Path, names: Sequence[str]) -> dict[str, HostEntryState]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `names` | `Sequence[str]` |  |  |

Returns: `dict[str, HostEntryState]`

### Method `ClaudeAdapter.reconcile`

Reconcile managed toolkit entries, forwarding the caller's tri-state form.

`reconcile(root: Path, *, portable: bool | None = None) -> tuple[list[str], list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `portable` | `bool \| None` | `None` |  |

Returns: `tuple[list[str], list[str]]`

### Method `ClaudeAdapter.sync_approvals`

`sync_approvals(root: Path, removed: Sequence[str] = ()) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `removed` | `Sequence[str]` | `()` |  |

Returns: `Optional[str]`

## Class `CodexAdapter`

Codex — repo `.codex/config.toml`, STRUCTURAL ownership (managed marker block).

### Method `CodexAdapter.config_paths`

`config_paths(root: Path) -> tuple[Path, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `tuple[Path, ...]`

### Method `CodexAdapter.is_repo_scoped`

`is_repo_scoped() -> bool`

Returns: `bool`

### Method `CodexAdapter.inspect`

`inspect(root: Path, names: Sequence[str]) -> dict[str, HostEntryState]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `names` | `Sequence[str]` |  |  |

Returns: `dict[str, HostEntryState]`

### Method `CodexAdapter.reconcile`

Reconcile managed toolkit entries, forwarding the caller's tri-state form.

`reconcile(root: Path, *, portable: bool | None = None) -> tuple[list[str], list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `portable` | `bool \| None` | `None` |  |

Returns: `tuple[list[str], list[str]]`

### Method `CodexAdapter.sync_approvals`

`sync_approvals(root: Path, removed: Sequence[str] = ()) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `removed` | `Sequence[str]` | `()` |  |

Returns: `Optional[str]`

## Class `GoogleAdapter`

Antigravity — USER-GLOBAL `~/.gemini/config/mcp_config.json` + repo plugin file.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `mcp_path` | `Optional[Path]` | `None` |  |

### Method `GoogleAdapter.config_paths`

`config_paths(root: Path) -> tuple[Path, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `tuple[Path, ...]`

### Method `GoogleAdapter.is_repo_scoped`

`is_repo_scoped() -> bool`

Returns: `bool`

### Method `GoogleAdapter.inspect`

`inspect(root: Path, names: Sequence[str]) -> dict[str, HostEntryState]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `names` | `Sequence[str]` |  |  |

Returns: `dict[str, HostEntryState]`

### Method `GoogleAdapter.reconcile`

Reconcile managed toolkit entries, forwarding the caller's tri-state form.

`reconcile(root: Path, *, portable: bool | None = None) -> tuple[list[str], list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `portable` | `bool \| None` | `None` |  |

Returns: `tuple[list[str], list[str]]`

### Method `GoogleAdapter.sync_approvals`

`sync_approvals(root: Path, removed: Sequence[str] = ()) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `removed` | `Sequence[str]` | `()` |  |

Returns: `Optional[str]`

## Class `HostAdapter`

One MCP host's toolkit-entry surface. Implementations NEVER touch wikitoolkit.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `kind` | `HostKind` |  |

### Method `HostAdapter.config_paths`

Config files this host reads, most significant first.

`config_paths(root: Path) -> tuple[Path, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `tuple[Path, ...]`

### Method `HostAdapter.is_repo_scoped`

False when the primary config is user-global (Google only).

`is_repo_scoped() -> bool`

Returns: `bool`

### Method `HostAdapter.inspect`

Per-toolkit entry state. Reads config files only; imports no toolkit.

`inspect(root: Path, names: Sequence[str]) -> dict[str, HostEntryState]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `names` | `Sequence[str]` |  |  |

Returns: `dict[str, HostEntryState]`

### Method `HostAdapter.reconcile`

Reconcile managed toolkit entries, forwarding the caller's tri-state form.

`reconcile(root: Path, *, portable: bool | None = None) -> tuple[list[str], list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `portable` | `bool \| None` | `None` |  |

Returns: `tuple[list[str], list[str]]`

### Method `HostAdapter.sync_approvals`

Claude Code only; returns None elsewhere.

`sync_approvals(root: Path, removed: Sequence[str] = ()) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `removed` | `Sequence[str]` | `()` |  |

Returns: `Optional[str]`

## Class `HostEntryState`

One toolkit's entry state in one host.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `host` | `HostKind` |  |  |
| `config_paths` | `tuple[Path, ...]` |  |  |
| `config_present` | `bool` |  |  |
| `repo_scoped` | `bool` |  |  |
| `managed` | `bool` |  |  |
| `foreign` | `bool` |  |  |

## Class `HostKind`

The MCP hosts `parrot toolkits` can register a toolkit with.

## Function `detect_hosts`

Hosts whose config already exists — the default target set for `parrot toolkits`.

Spec §8 Q1 interim default (a): Google IS auto-detected when its user-global
config exists, and callers warn that writing it affects every project on the
machine (see `HostAdapter.is_repo_scoped`). Creates nothing.

`detect_hosts(root: Path) -> list[HostKind]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `list[HostKind]`

## Function `get_adapter`

Return the adapter for `kind`.

`get_adapter(kind: HostKind) -> HostAdapter`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `HostKind` |  |  |

Returns: `HostAdapter`
