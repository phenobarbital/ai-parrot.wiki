# parrot.sdd.scripts.check_secret_leaks

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/sdd/scripts/check_secret_leaks.py)

Block /sdd-done when a commit to be pushed contains a credential from the operator's ``env/``.

Compares the added lines and messages of every commit in ``origin/<base>..HEAD`` with the real values kept in the
primary checkout's git-ignored ``env/``. Every commit is read, not the final diff: a secret added and later removed is
still published by the push. Reports variable names and locations, never values.

Exit: 0 clean (or no ``env/`` to compare with) · 1 leak found · 2 the check could not run.

## Attribute `MIN_LENGTH`

## Function `find_leaks`

Look for ``secrets`` in the commits to be pushed.

`find_leaks(worktree: Path, base: str, secrets: dict[str, set[str]]) -> tuple[list[str], list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  | The feature worktree. |
| `base` | `str` |  | The ref the branch is published against. |
| `secrets` | `dict[str, set[str]]` |  | Values mapped to setting names, from :func:`load_secrets`. |

Returns: `tuple[list[str], list[str]]` — Leaks that block, and matches already present in the base branch (reported only). Neither has values.

## Function `load_secrets`

Collect secret values from ``env_dir``.

`load_secrets(env_dir: Path) -> tuple[dict[str, set[str]], int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `env_dir` | `Path` |  | The navconfig ``env/`` directory. |

Returns: `tuple[dict[str, set[str]], int]` — Each secret value mapped to the settings holding it, and how many settings were too short to compare.

Raises:

- `OSError` — A directory or credential file cannot be read.

## Function `main`

CLI entry point.

`main(argv: Sequence[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str] \| None` | `None` |  |

Returns: `int`

## Function `published_lines`

Yield ``(location, text)`` for each message line and added line of ``base..HEAD``.

`published_lines(worktree: Path, base: str) -> Iterator[tuple[str, str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |
| `base` | `str` |  |  |

Returns: `Iterator[tuple[str, str]]`

## Alias `repository_paths`

Re-exported from [`parrot.sdd.scripts.worktree_environment.repository_paths`](API-Reference-parrot.sdd.scripts.worktree_environment).
