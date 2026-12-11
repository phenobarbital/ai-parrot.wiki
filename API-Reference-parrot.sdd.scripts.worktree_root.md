# parrot.sdd.scripts.worktree_root

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/sdd/scripts/worktree_root.py)

Print the resolved SDD worktree root for a primary checkout (FEAT-802).

Read-only: never creates directories, never changes the working directory, never loads
``parrot.conf``. Shell workflows capture its stdout:
``WORKTREES_DIR=$(parrot sdd worktree root --root "$MAIN_ROOT") || exit $?``.

## Function `main`

Print ``worktree_root(--root)`` and exit 0; argparse usage errors exit 2.

`main(argv: Sequence[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str] \| None` | `None` |  |

Returns: `int`

## Alias `worktree_root`

Re-exported from [`parrot.sdd.config.worktree_root`](API-Reference-parrot.sdd.config).
