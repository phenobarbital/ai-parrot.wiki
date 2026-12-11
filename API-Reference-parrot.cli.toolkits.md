# parrot.cli.toolkits

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/cli/toolkits.py)

`parrot toolkits` — install and manage local MCP toolkit servers (FEAT-570).

Top-level lazy Click group. The `parrot mcp` group is owned by ai-parrot-server,
so core attaches a sibling top-level command instead (precedent: `mcp-local`).

wikitoolkit is deliberately invisible here — it stays owned by `parrot claude install`.

## Alias `LinkedWorktreeError`

Re-exported from [`parrot.launcher.LinkedWorktreeError`](API-Reference-parrot.launcher).

## Function `disable`

Disable selected toolkits without deleting their retained configuration.

`disable(names: tuple[str, ...], hosts_: tuple[str, ...], yes: bool, path_: Path | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `names` | `tuple[str, ...]` |  |  |
| `hosts_` | `tuple[str, ...]` |  |  |
| `yes` | `bool` |  |  |
| `path_` | `Path \| None` |  |  |

## Function `enable`

Enable selected toolkits at the resolved target using the selected command form.

`enable(names: tuple[str, ...], hosts_: tuple[str, ...], yes: bool, path_: Path | None, portable: bool | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `names` | `tuple[str, ...]` |  |  |
| `hosts_` | `tuple[str, ...]` |  |  |
| `yes` | `bool` |  |  |
| `path_` | `Path \| None` |  |  |
| `portable` | `bool \| None` |  |  |

## Attribute `host_option`

## Function `install`

Seed selected toolkits and registered agents at the resolved target.

`install(names: tuple[str, ...], hosts_: tuple[str, ...], yes: bool, path_: Path | None, portable: bool | None, agents: tuple[str, ...] = ()) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `names` | `tuple[str, ...]` |  |  |
| `hosts_` | `tuple[str, ...]` |  |  |
| `yes` | `bool` |  |  |
| `path_` | `Path \| None` |  |  |
| `portable` | `bool \| None` |  |  |
| `agents` | `tuple[str, ...]` | `()` |  |

## Alias `install_root`

Re-exported from [`parrot.launcher.install_root`](API-Reference-parrot.launcher).

## Function `list_`

Show every available toolkit with its state, hosts, drift and dependencies.

`list_(hosts_: tuple[str, ...], agents_: bool = False) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `hosts_` | `tuple[str, ...]` |  |  |
| `agents_` | `bool` | `False` |  |

## Alias `require_primary_checkout`

Re-exported from [`parrot.launcher.require_primary_checkout`](API-Reference-parrot.launcher).

## Function `status`

Show each host's resolved config paths, scope and health.

`status(hosts_: tuple[str, ...]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `hosts_` | `tuple[str, ...]` |  |  |

## Function `toolkits`

Install and manage local MCP toolkit servers.

`toolkits() -> None`

## Function `uninstall`

Remove selected toolkit configuration from the resolved target.

Removes CONFIG ONLY — spec §8 Q2: operator data (scraping plans, db results)
is never deleted.

`uninstall(names: tuple[str, ...], hosts_: tuple[str, ...], yes: bool, path_: Path | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `names` | `tuple[str, ...]` |  |  |
| `hosts_` | `tuple[str, ...]` |  |  |
| `yes` | `bool` |  |  |
| `path_` | `Path \| None` |  |  |

## Attribute `yes_option`
