# parrot.sdd.scripts.closeout_hooks_config

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/sdd/scripts/closeout_hooks_config.py)

Closeout-hook registry for /sdd-done (FEAT-764): models + `.parrot/sdd_hooks.toml` loader.

## Attribute `CONFIG_PATH`

Type: `str`

## Class `Defaulting`

Format-map dict that renders unknown template fields as empty strings.

## Attribute `EVENTS`

Type: `tuple[str, ...]`

## Class `HookContext`

Context handed to every hook (JSON file + env vars).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `feat_id` | `str` |  |  |
| `spec_path` | `str` |  |  |
| `branch` | `str` |  |  |
| `base_branch` | `str` |  |  |
| `worktree` | `str` |  |  |
| `pr_url` | `str \| None` | `None` |  |
| `merge_sha` | `str \| None` | `None` |  |
| `test_report_md` | `str \| None` | `None` |  |
| `e2e_gate` | `dict[str, Any] \| None` | `None` |  |
| `abort_reason` | `str \| None` | `None` |  |
| `dry_run` | `bool` | `False` |  |

## Class `HookKind`

How a hook is executed.

## Class `HookResult`

Outcome of one hook.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `kind` | `HookKind` |  |  |
| `status` | `Literal['pass', 'fail', 'skipped', 'pending', 'timeout']` |  |  |
| `blocking` | `bool` |  |  |
| `duration_s` | `float` | `0.0` |  |
| `summary` | `str` | `''` |  |
| `artifacts` | `list[str]` |  |  |

## Class `HookSpec`

One subscribed hook.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `kind` | `HookKind` |  |  |
| `run` | `str \| None` | `None` |  |
| `agent` | `str \| None` | `None` |  |
| `prompt` | `str \| None` | `None` |  |
| `builtin` | `str \| None` | `None` |  |
| `with_` | `dict[str, Any]` |  |  |
| `blocking` | `bool` | `False` |  |
| `timeout_s` | `int` | `600` |  |
| `artifacts` | `str \| None` | `None` |  |
| `enabled` | `bool` | `True` |  |

## Class `HooksConfig`

Hooks grouped by closeout event.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `pre_pr` | `list[HookSpec]` |  |  |
| `post_pr` | `list[HookSpec]` |  |  |
| `on_failure` | `list[HookSpec]` |  |  |

### Method `HooksConfig.for_event`

Return the enabled hooks for ``event`` in declaration order.

`for_event(event: str) -> list[HookSpec]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `str` |  |  |

Returns: `list[HookSpec]`

## Class `HooksConfigError`

Raised when .parrot/sdd_hooks.toml is malformed.

## Attribute `KNOWN_BUILTINS`

Type: `frozenset[str]`

## Attribute `NON_BLOCKING_EVENTS`

Type: `frozenset[str]`

## Attribute `PUSH_PROVIDERS`

Type: `frozenset[str]`

## Function `load_hooks`

Load and validate hooks; return an empty HooksConfig when the file is absent.

`load_hooks(root: Path) -> HooksConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `HooksConfig`

Raises:

- `HooksConfigError` — invalid TOML or schema violation (never a silent default).
