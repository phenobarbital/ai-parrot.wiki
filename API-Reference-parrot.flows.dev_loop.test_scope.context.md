# parrot.flows.dev_loop.test_scope.context

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/test_scope/context.py)

Attempt context and escalation ledger stored in the per-worktree git dir (FEAT-563 M3).

## Alias `AttemptContext`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.AttemptContext`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Attribute `CONTEXT_FILENAME`

Type: `str`

## Alias `CoreHit`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.CoreHit`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Attribute `LEDGER_FILENAME`

Type: `str`

## Alias `LedgerEntry`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.LedgerEntry`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Function `pending_escalations`

Return distributions to run and those whose core and cap records still match.

`pending_escalations(worktree: Path, hits: Sequence[CoreHit], cap_hits: Mapping[str, Sequence[str]] = {}, cap_impacted: Mapping[str, str] = {}) -> tuple[list[str], list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |
| `hits` | `Sequence[CoreHit]` |  |  |
| `cap_hits` | `Mapping[str, Sequence[str]]` | `{}` |  |
| `cap_impacted` | `Mapping[str, str]` | `{}` |  |

Returns: `tuple[list[str], list[str]]`

## Function `read_attempt_context`

None when absent or malformed — the guard is then inactive.

`read_attempt_context(worktree: Path) -> AttemptContext | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |

Returns: `AttemptContext | None`

## Function `read_ledger`

Empty when absent or malformed (→ escalations re-run; never silently skipped).

`read_ledger(worktree: Path) -> dict[str, LedgerEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |

Returns: `dict[str, LedgerEntry]`

## Function `record_green_escalation`

Store blob hashes of core and impact files for each distribution after a green run.

`record_green_escalation(worktree: Path, hit_dists: Sequence[str], core_files: Sequence[str], impact_files: Sequence[str] = (), impacted_hashes: Mapping[str, str] = {}) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |
| `hit_dists` | `Sequence[str]` |  |  |
| `core_files` | `Sequence[str]` |  |  |
| `impact_files` | `Sequence[str]` | `()` |  |
| `impacted_hashes` | `Mapping[str, str]` | `{}` |  |

## Function `record_red_run`

Drop each `hit_dists` distribution's ledger entry after a red escalated run (spec R14/AC9c:
"any content change or red run re-arms it"). `record_green_escalation` is the only writer of a
ledger entry, so without this a red run on otherwise-unchanged core-file content silently
leaves the stale green record in place — `pending_escalations` would then keep skipping the
same escalation on every later plan even though it is currently failing.

`record_red_run(worktree: Path, hit_dists: Sequence[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |
| `hit_dists` | `Sequence[str]` |  |  |

## Function `worktree_git_dir`

Per-worktree admin dir (the `gitdir:` target, NOT commondir); None outside git.

`worktree_git_dir(worktree: Path) -> Path | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |

Returns: `Path | None`

## Function `write_attempt_context`

Write ``ctx`` to ``<per-worktree git dir>/parrot-test-scope.json``.

`write_attempt_context(worktree: Path, ctx: AttemptContext) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |
| `ctx` | `AttemptContext` |  |  |

Returns: `Path`

Raises:

- `RuntimeError` — when ``worktree`` is not inside a git worktree.
