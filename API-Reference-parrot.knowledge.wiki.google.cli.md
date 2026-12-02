# parrot.knowledge.wiki.google.cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/wiki/google/cli.py)

``parrot google`` — install WikiToolkit as Google Antigravity / Gemini CLI infrastructure.

## Alias `LinkedWorktreeError`

Re-exported from [`parrot.launcher.LinkedWorktreeError`](API-Reference-parrot.launcher).

## Alias `WikiConfigError`

Re-exported from [`parrot.knowledge.wiki.project.WikiConfigError`](API-Reference-parrot.knowledge.wiki.project).

## Attribute `gemini`

## Function `google`

Google Antigravity / Gemini CLI integration for LLM Wiki and Bookstore.

`google() -> None`

## Function `install`

Install WikiToolkit and Bookstore MCP servers and skills for Google Antigravity.

`install(path_: Optional[str], gitignore: bool, build_now: bool, bookstore: bool, portable: Optional[bool]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path_` | `Optional[str]` |  |  |
| `gitignore` | `bool` |  |  |
| `build_now` | `bool` |  |  |
| `bookstore` | `bool` |  |  |
| `portable` | `Optional[bool]` |  |  |

## Alias `install_google_integration`

Re-exported from [`parrot.knowledge.wiki.google.installer.install_google_integration`](API-Reference-parrot.knowledge.wiki.google.installer).

## Alias `install_root`

Re-exported from [`parrot.launcher.install_root`](API-Reference-parrot.launcher).

## Alias `integration_status`

Re-exported from [`parrot.knowledge.wiki.google.installer.integration_status`](API-Reference-parrot.knowledge.wiki.google.installer).

## Alias `load_effective_config`

Re-exported from [`parrot.knowledge.wiki.project.load_effective_config`](API-Reference-parrot.knowledge.wiki.project).

## Attribute `path_option`

## Alias `require_primary_checkout`

Re-exported from [`parrot.launcher.require_primary_checkout`](API-Reference-parrot.launcher).

## Alias `shared_state_root`

Re-exported from [`parrot.launcher.shared_state_root`](API-Reference-parrot.launcher).

## Function `status`

Show which Google Antigravity integration pieces are installed.

`status(path_: Optional[str], as_json: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path_` | `Optional[str]` |  |  |
| `as_json` | `bool` |  |  |

## Function `uninstall`

Remove the Google Antigravity integration while retaining the wiki plane.

`uninstall(path_: Optional[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path_` | `Optional[str]` |  |  |

## Alias `uninstall_google_integration`

Re-exported from [`parrot.knowledge.wiki.google.installer.uninstall_google_integration`](API-Reference-parrot.knowledge.wiki.google.installer).
