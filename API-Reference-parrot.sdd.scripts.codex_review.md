# parrot.sdd.scripts.codex_review

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/sdd/scripts/codex_review.py)

Launcher-owned Codex review exception. Standard library only; also runs as a private script.

## Attribute `MAX_BRIEF_BYTES`

## Attribute `REVIEW_ENV`

## Attribute `REVIEW_SCHEMA`

## Attribute `REVIEW_TIMEOUT`

## Function `codex_command`

Pin a read-only reviewer in a host-owned cwd, with no worker/user tool configuration.

Running from the private directory prevents discovery of the worktree's .codex config.
Existing CODEX_HOME supplies authentication only; user config and execpolicy are ignored.

`codex_command(policy: dict[str, Any], run_dir: Path) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `policy` | `dict[str, Any]` |  |  |
| `run_dir` | `Path` |  |  |

Returns: `list[str]`

## Function `load_policy`

Read the immutable policy adjacent to this launcher-owned runtime copy.

`load_policy(directory: Path) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `directory` | `Path` |  |  |

Returns: `dict[str, Any]`

## Attribute `logger`

## Function `main`

Run only the policy stored beside this immutable executable copy.

`main() -> None`

## Function `parse_arguments`

Accept only a brief and exactly one review target, never arbitrary Codex options.

`parse_arguments(argv: Sequence[str]) -> argparse.Namespace`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  |  |

Returns: `argparse.Namespace`

## Function `reviewer_environment`

Discard worker loader, shell, Git, proxy and Codex overrides; retain host login credentials.

`reviewer_environment(policy: dict[str, Any], run_dir: Path) -> dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `policy` | `dict[str, Any]` |  |  |
| `run_dir` | `Path` |  |  |

Returns: `dict[str, str]`

## Function `run_review`

Validate the request, run Codex, and preserve its real exit status with review evidence.

`run_review(directory: Path, argv: Sequence[str]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `directory` | `Path` |  |  |
| `argv` | `Sequence[str]` |  |  |

Returns: `int`

## Function `validate_command`

Recognize a literal wrapper invocation; reject shell expansion, chaining and redirection.

Return False for ordinary commands so the existing sandbox hook still handles them.
The launcher supplies the executable through the hook's inherited environment.

`validate_command(command: str, executable: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `str` |  |  |
| `executable` | `str` |  |  |

Returns: `bool`
