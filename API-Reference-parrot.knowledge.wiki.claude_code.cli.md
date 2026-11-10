# parrot.knowledge.wiki.claude_code.cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/claude_code/cli.py)

``parrot claude`` — install the LLM Wiki as Claude Code infrastructure.

## Alias `LinkedWorktreeError`

Re-exported from [`parrot.launcher.LinkedWorktreeError`](API-Reference-parrot.launcher).

## Alias `WikiConfigError`

Re-exported from [`parrot.knowledge.wiki.project.WikiConfigError`](API-Reference-parrot.knowledge.wiki.project).

## Function `claude`

Claude Code integration for the repository LLM Wiki.

`claude() -> None`

## Function `hook`

PreToolUse hook runtime (reads the payload from stdin).

`hook() -> None`

## Function `install`

Install the wiki toolkit as Claude Code infrastructure.

Writes a small config plus assistant-facing wiring so Claude Code
consults the knowledge graph for codebase questions — preferring
scoped `wikitoolkit query "<question>"` calls over grepping raw
files — and keeps the graph fresh on every git commit. By default it
also enables the fast-jev-compaction plugin, which replaces Claude
Code's compaction summary with a verbatim history pruned by
TypeSafe's Jev model (`--no-compaction` to skip).
A post-install wizard can configure the SDD sandbox mode.

`install(path_: Optional[str], git_hook: bool, gitignore: bool, build_now: bool, bookstore: bool, tool_guards: bool, approve_mcp: bool, compaction: bool, typesafe_api_key: Optional[str], plugin_cli: bool, use_remote: bool, remote_url: Optional[str], token_env: Optional[str], portable: Optional[bool], sandbox_mode: Optional[str], non_interactive: bool, no_welcome: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path_` | `Optional[str]` |  |  |
| `git_hook` | `bool` |  |  |
| `gitignore` | `bool` |  |  |
| `build_now` | `bool` |  |  |
| `bookstore` | `bool` |  |  |
| `tool_guards` | `bool` |  |  |
| `approve_mcp` | `bool` |  |  |
| `compaction` | `bool` |  |  |
| `typesafe_api_key` | `Optional[str]` |  |  |
| `plugin_cli` | `bool` |  |  |
| `use_remote` | `bool` |  |  |
| `remote_url` | `Optional[str]` |  |  |
| `token_env` | `Optional[str]` |  |  |
| `portable` | `Optional[bool]` |  |  |
| `sandbox_mode` | `Optional[str]` |  |  |
| `non_interactive` | `bool` |  |  |
| `no_welcome` | `bool` |  |  |

## Alias `install_claude_integration`

Re-exported from [`parrot.knowledge.wiki.claude_code.installer.install_claude_integration`](API-Reference-parrot.knowledge.wiki.claude_code.installer).

## Alias `install_root`

Re-exported from [`parrot.launcher.install_root`](API-Reference-parrot.launcher).

## Alias `integration_status`

Re-exported from [`parrot.knowledge.wiki.claude_code.installer.integration_status`](API-Reference-parrot.knowledge.wiki.claude_code.installer).

## Alias `load_effective_config`

Re-exported from [`parrot.knowledge.wiki.project.load_effective_config`](API-Reference-parrot.knowledge.wiki.project).

## Attribute `path_option`

## Alias `require_primary_checkout`

Re-exported from [`parrot.launcher.require_primary_checkout`](API-Reference-parrot.launcher).

## Alias `shared_state_root`

Re-exported from [`parrot.launcher.shared_state_root`](API-Reference-parrot.launcher).

## Function `status`

Show which integration pieces are installed.

`status(path_: Optional[str], as_json: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path_` | `Optional[str]` |  |  |
| `as_json` | `bool` |  |  |

## Function `uninstall`

Remove the Claude Code integration (keeps the wiki plane).

`uninstall(path_: Optional[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path_` | `Optional[str]` |  |  |

## Alias `uninstall_claude_integration`

Re-exported from [`parrot.knowledge.wiki.claude_code.installer.uninstall_claude_integration`](API-Reference-parrot.knowledge.wiki.claude_code.installer).
