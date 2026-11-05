# parrot.sdd.config

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/sdd/config.py)

Per-repository SDD configuration (`sdd/config.json`) — FEAT-633 rev 0.2, amendment C6.

## Attribute `CONFIG_PATH`

## Class `SddConfig`

Team-owned SDD settings. Secrets never belong here.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `base_branch` | `str` | `'dev'` |  |
| `staging_branch` | `str \| None` | `None` |  |
| `hotfix_base` | `str` | `'main'` |  |
| `ledger_branch` | `str \| None` | `None` |  |
| `issue_tracker` | `Literal['jira', 'none']` | `'none'` |  |
| `jira_host` | `str \| None` | `None` |  |
| `reviewer` | `Literal['codex', 'none']` | `'none'` |  |
| `test_command` | `str \| None` | `None` |  |
| `projects` | `list[str] \| None` | `None` |  |
| `techwiki` | `TechwikiConfig \| None` | `None` |  |

## Class `SddConfigError`

Raised when ``sdd/config.json`` exists but cannot be used.

## Alias `TechwikiConfig`

Re-exported from [`parrot.sdd.techwiki.config.TechwikiConfig`](API-Reference-parrot.sdd.techwiki.config).

## Function `default_sdd_config`

Return the configuration used when a repository has no ``sdd/config.json``.

`default_sdd_config() -> SddConfig`

Returns: `SddConfig`

## Function `find_repo_root`

Walk up from ``start`` (default cwd) to the first directory holding ``.git`` (dir or file).

`find_repo_root(start: Path | None = None) -> Path | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `start` | `Path \| None` | `None` |  |

Returns: `Path | None` — The repository root, or ``None`` when ``start`` is not inside a repository.

## Function `ledger_destination`

Return the branch the ledger outbox delivers to: ``ledger_branch``, else ``base_branch``.

`ledger_destination(config: SddConfig) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `SddConfig` |  |  |

Returns: `str`

## Function `load_sdd_config`

Load ``<root>/sdd/config.json``; absent file or no repository means defaults.

`load_sdd_config(root: Path | None = None) -> SddConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path \| None` | `None` |  |

Returns: `SddConfig`

Raises:

- `SddConfigError` — When the file exists but is not valid JSON or fails validation.

## Function `write_default_config`

Write the default config to ``<root>/sdd/config.json``.

`write_default_config(root: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `Path`

Raises:

- `FileExistsError` — When the file already exists (never overwritten).
