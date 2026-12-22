# parrot.knowledge.wiki.claude_code.compaction

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/claude_code/compaction.py)

Managed ``fast-jev-compaction`` plugin installation for Claude Code.

`fast-jev-compaction <https://github.com/tamaratran/fast-jev-compaction>`_ is
a Claude Code function-hook plugin that replaces the built-in compaction
summary with a verbatim history: every tool call and tool result is scored
by TypeSafe's Jev model in one fast request, stale ones are dropped or
truncated, and everything kept stays word for word. User and assistant text
is never rewritten.

``parrot claude install`` wires it in declaratively, the way Claude Code
documents team plugins (``docs/en/plugin-marketplaces``): the project's
``.claude/settings.json`` gains

- ``env.CLAUDE_CODE_ENABLE_FUNCTION_HOOKS = "1"`` — function hooks are an
  early-access surface (Claude Code >= 2.1.274) and must be switched on;
- ``extraKnownMarketplaces["fast-jev-compaction"]`` — the plugin's own
  repository is its marketplace (``.claude-plugin/marketplace.json``);
- ``enabledPlugins["fast-jev-compaction@fast-jev-compaction"] = true``.

Claude Code adds the marketplace and installs the plugin for every team
member once they trust the folder. When the ``claude`` CLI is on ``PATH`` the
installer additionally runs ``claude plugin marketplace add`` / ``claude
plugin install --scope project`` so the plugin is available in the very next
session without waiting for that reconciliation. The TypeSafe API key is
**never** written to the shared ``settings.json``: it stays in the
environment (``TYPESAFE_API_KEY``) or, when passed explicitly, goes to the
git-ignored ``.claude/settings.local.json``.

Everything is idempotent and reversible: ``parrot claude uninstall`` removes
only the entries this module wrote and never touches a marketplace or plugin
entry it does not recognise as its own.

## Attribute `API_KEY_ENV`

## Attribute `FUNCTION_HOOKS_ENV`

## Attribute `MARKETPLACE_ENTRY`

Type: `dict[str, Any]`

## Attribute `MARKETPLACE_NAME`

## Attribute `MARKETPLACE_REPO`

## Attribute `PLUGIN_CLI_TIMEOUT`

## Attribute `PLUGIN_ID`

## Function `compaction_status`

Report whether the plugin wiring, the function-hooks flag and an API key are present.

`compaction_status(root: Path) -> dict[str, bool]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root. |

Returns: `dict[str, bool]` — ``compaction_plugin``, ``compaction_function_hooks`` and ``compaction_api_key`` booleans.

## Function `install_compaction`

Install the fast-jev-compaction plugin wiring into a repository.

`install_compaction(root: Path, *, api_key: Optional[str] = None, plugin_cli: bool = True) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root. |
| `api_key` | `Optional[str]` | `None` | TypeSafe API key to store in ``.claude/settings.local.json``. ``None`` leaves key resolution to ``TYPESAFE_API_KEY``. |
| `plugin_cli` | `bool` | `True` | Also run the ``claude plugin`` CLI when it is installed. |

Returns: `list[str]` — Human-readable list of actions performed.

Raises:

- `RuntimeError` — When a settings file cannot be parsed or has the wrong
shape at a key this installer needs.

## Function `uninstall_compaction`

Remove the managed plugin wiring; foreign entries and the API key are left alone.

The function-hooks flag is dropped only when no other plugin remains
enabled, since other function-hook plugins may depend on it.

`uninstall_compaction(root: Path, *, plugin_cli: bool = True) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root. |
| `plugin_cli` | `bool` | `True` | Also run ``claude plugin uninstall`` when the CLI is installed. |

Returns: `list[str]` — Human-readable list of actions performed (empty when nothing was installed).
