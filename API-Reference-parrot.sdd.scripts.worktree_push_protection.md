# parrot.sdd.scripts.worktree_push_protection

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/sdd/scripts/worktree_push_protection.py)

Provision or remove sandbox push protection on one SDD linked worktree (host only).

Sandbox ``sync-base --cherry-pick`` requires ``extensions.worktreeConfig=true`` and exactly one
effective ``remote.origin.pushurl=no_push`` on the target worktree. The worker launcher enables it
before a sandboxed worker starts; ``/sdd-done`` disables it before the host pushes the branch.
Only the target worktree's ``config.worktree`` is written; the common push URL and sibling
worktrees are never touched.

## Alias `EXIT_OK`

Re-exported from [`parrot.sdd.scripts.worktree_sync.EXIT_OK`](API-Reference-parrot.sdd.scripts.worktree_sync).

## Alias `EXIT_TARGET`

Re-exported from [`parrot.sdd.scripts.worktree_sync.EXIT_TARGET`](API-Reference-parrot.sdd.scripts.worktree_sync).

## Alias `EXIT_TRANSPORT`

Re-exported from [`parrot.sdd.scripts.worktree_sync.EXIT_TRANSPORT`](API-Reference-parrot.sdd.scripts.worktree_sync).

## Attribute `NO_PUSH`

## Class `PushProtectionResult`

Machine-readable push-protection outcome.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `str` |  |  |
| `action` | `Literal['enable', 'disable', 'status']` |  |  |
| `protected` | `bool` |  |  |
| `exit_code` | `int` |  |  |
| `message` | `str` |  |  |

## Alias `SyncError`

Re-exported from [`parrot.sdd.scripts.worktree_sync.SyncError`](API-Reference-parrot.sdd.scripts.worktree_sync).

## Function `disable`

Remove the worktree-local push URL so the host can push this worktree's branch again.

`disable(wt: Path) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wt` | `Path` |  | Linked worktree path. |

Returns: `str` — Operator-facing summary.

Raises:

- `SyncError` — In a sandbox (exit 5), when a common push URL would still block the push
(exit 2, nothing written), or when Git refuses the removal (exit 2), or when
deferred commits cannot be re-signed (exit 2; push protection stays enabled).

## Function `enable`

Make ``remote.origin.pushurl=no_push`` the sole effective push URL of one linked worktree.

`enable(wt: Path) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wt` | `Path` |  | Linked worktree path. |

Returns: `str` — Operator-facing summary.

Raises:

- `SyncError` — In a sandbox (exit 5), or when the repository needs the manual procedure in
``docs/sdd/worktree-sync-base.md`` (exit 2). Nothing is written on refusal.

## Alias `in_sandbox`

Re-exported from [`parrot.sdd.scripts.worktree_sync.in_sandbox`](API-Reference-parrot.sdd.scripts.worktree_sync).

## Function `main`

Serve ``parrot sdd worktree push-protection {enable,disable,status} <target>``.

`main(argv: Sequence[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str] \| None` | `None` |  |

Returns: `int`

## Alias `push_protection_ok`

Re-exported from [`parrot.sdd.scripts.worktree_sync.push_protection_ok`](API-Reference-parrot.sdd.scripts.worktree_sync).

## Alias `resign_deferred_commits`

Re-exported from [`parrot.sdd.scripts.worktree_signing.resign_deferred_commits`](API-Reference-parrot.sdd.scripts.worktree_signing).

## Alias `resolve_target`

Re-exported from [`parrot.sdd.scripts.worktree_sync.resolve_target`](API-Reference-parrot.sdd.scripts.worktree_sync).
