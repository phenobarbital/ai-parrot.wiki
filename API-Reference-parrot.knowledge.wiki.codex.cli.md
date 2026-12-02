# parrot.knowledge.wiki.codex.cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/wiki/codex/cli.py)

``parrot codex`` — install WikiToolkit as Codex infrastructure.

## Alias `LinkedWorktreeError`

Re-exported from [`parrot.launcher.LinkedWorktreeError`](API-Reference-parrot.launcher).

## Alias `WikiConfigError`

Re-exported from [`parrot.knowledge.wiki.project.WikiConfigError`](API-Reference-parrot.knowledge.wiki.project).

## Function `codex`

Codex integration for the repository LLM Wiki and Bookstore.

`codex() -> None`

## Function `install`

Install WikiToolkit and Bookstore MCP servers and skills for Codex.

`install(path_: Optional[str], gitignore: bool, build_now: bool, bookstore: bool, tool_guards: bool, use_remote: bool, remote_url: Optional[str], token_env: Optional[str], portable: Optional[bool]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path_` | `Optional[str]` |  |  |
| `gitignore` | `bool` |  |  |
| `build_now` | `bool` |  |  |
| `bookstore` | `bool` |  |  |
| `tool_guards` | `bool` |  |  |
| `use_remote` | `bool` |  |  |
| `remote_url` | `Optional[str]` |  |  |
| `token_env` | `Optional[str]` |  |  |
| `portable` | `Optional[bool]` |  |  |

## Alias `install_codex_integration`

Re-exported from [`parrot.knowledge.wiki.codex.installer.install_codex_integration`](API-Reference-parrot.knowledge.wiki.codex.installer).

## Alias `install_root`

Re-exported from [`parrot.launcher.install_root`](API-Reference-parrot.launcher).

## Alias `integration_status`

Re-exported from [`parrot.knowledge.wiki.codex.installer.integration_status`](API-Reference-parrot.knowledge.wiki.codex.installer).

## Alias `load_effective_config`

Re-exported from [`parrot.knowledge.wiki.project.load_effective_config`](API-Reference-parrot.knowledge.wiki.project).

## Attribute `path_option`

## Alias `require_primary_checkout`

Re-exported from [`parrot.launcher.require_primary_checkout`](API-Reference-parrot.launcher).

## Alias `shared_state_root`

Re-exported from [`parrot.launcher.shared_state_root`](API-Reference-parrot.launcher).

## Function `status`

Show which Codex integration pieces are installed.

`status(path_: Optional[str], as_json: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path_` | `Optional[str]` |  |  |
| `as_json` | `bool` |  |  |

## Function `uninstall`

Remove the Codex integration while retaining the wiki plane.

`uninstall(path_: Optional[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path_` | `Optional[str]` |  |  |

## Alias `uninstall_codex_integration`

Re-exported from [`parrot.knowledge.wiki.codex.installer.uninstall_codex_integration`](API-Reference-parrot.knowledge.wiki.codex.installer).
