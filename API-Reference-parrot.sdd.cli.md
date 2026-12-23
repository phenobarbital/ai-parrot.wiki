# parrot.sdd.cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/sdd/cli.py)

``parrot sdd`` — install the SDD flow (commands, agents, rules, templates) into a repository,
and expose its packaged helpers as ``parrot sdd <noun> <verb>`` (C30) inside the venv the launcher resolved.

## Alias `InstallTargetError`

Re-exported from [`parrot.launcher.InstallTargetError`](API-Reference-parrot.launcher).

## Alias `SUPPORTED_HOSTS`

Re-exported from [`parrot.sdd.installer.SUPPORTED_HOSTS`](API-Reference-parrot.sdd.installer).

## Attribute `VERBS`

Type: `dict[str, dict[str, tuple[str, tuple[str, ...], str]]]`

## Function `install`

Deploy the packaged SDD assets into the repository, replacing older or edited copies (seeds are kept).

`install(path_: Path | None, hosts: tuple[str, ...], keep_edits: bool, force: bool, portable: bool | None, base_branch: str | None, push_base: bool, hotfix_base: str | None, no_dangerous_guard: bool, no_sdd_coder: bool, no_agy_permissions: bool, fix_deny_rules: bool | None, dry_run: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path_` | `Path \| None` |  |  |
| `hosts` | `tuple[str, ...]` |  |  |
| `keep_edits` | `bool` |  |  |
| `force` | `bool` |  |  |
| `portable` | `bool \| None` |  |  |
| `base_branch` | `str \| None` |  |  |
| `push_base` | `bool` |  |  |
| `hotfix_base` | `str \| None` |  |  |
| `no_dangerous_guard` | `bool` |  |  |
| `no_sdd_coder` | `bool` |  |  |
| `no_agy_permissions` | `bool` |  |  |
| `fix_deny_rules` | `bool \| None` |  |  |
| `dry_run` | `bool` |  |  |

## Alias `install_root`

Re-exported from [`parrot.launcher.install_root`](API-Reference-parrot.launcher).

## Alias `install_sdd_integration`

Re-exported from [`parrot.sdd.installer.install_sdd_integration`](API-Reference-parrot.sdd.installer).

## Function `mounted_modules`

Return every ``parrot.sdd.scripts`` module reachable through a verb.

`mounted_modules() -> set[str]`

Returns: `set[str]`

## Alias `remove_stale_sdd_files`

Re-exported from [`parrot.sdd.installer.remove_stale_sdd_files`](API-Reference-parrot.sdd.installer).

## Alias `require_primary_checkout`

Re-exported from [`parrot.launcher.require_primary_checkout`](API-Reference-parrot.launcher).

## Function `sdd`

Spec-Driven Development flow: install / uninstall / status, <noun> <verb>.

`sdd() -> None`

## Alias `sdd_status`

Re-exported from [`parrot.sdd.installer.sdd_status`](API-Reference-parrot.sdd.installer).

## Function `status`

Show each SDD asset as current, outdated, edited, foreign or missing per host, plus seeds and state.

`status(path_: Path | None, as_json: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path_` | `Path \| None` |  |  |
| `as_json` | `bool` |  |  |

## Function `uninstall`

Remove the SDD files (commands, agents, rules, templates); seeds and state are kept.

With --stalled, remove only stale files and stale MCP entries instead.

`uninstall(path_: Path | None, hosts: tuple[str, ...], keep_edits: bool, dry_run: bool, stalled: bool, keep: tuple[str, ...]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path_` | `Path \| None` |  |  |
| `hosts` | `tuple[str, ...]` |  |  |
| `keep_edits` | `bool` |  |  |
| `dry_run` | `bool` |  |  |
| `stalled` | `bool` |  |  |
| `keep` | `tuple[str, ...]` |  |  |

## Alias `uninstall_sdd_integration`

Re-exported from [`parrot.sdd.installer.uninstall_sdd_integration`](API-Reference-parrot.sdd.installer).
