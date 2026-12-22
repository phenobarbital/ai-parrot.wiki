# parrot.sdd.scripts.worktree_baseline

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/sdd/scripts/worktree_baseline.py)

Runnable baseline checkout of a base ref, with the compiled extensions in place.

Agents that need to know whether a failure "already happened on dev" used to
improvise a baseline (``git archive``, ``git worktree add --detach``, ``git show``).
Such a tree carries no gitignored ``.so`` files, so ``import parrot`` fails on
``parrot.utils.types`` and the agent ends up hand-copying artifacts — possibly
built for another interpreter. This command is the one sanctioned way to get a
baseline tree: it wraps the FEAT-699 ``prepare_baseline_checkout`` (a private
copy of the commit, written without touching Git metadata so it works inside a
worker sandbox, + ``sync_native_artifacts``) and its cleanup.

Usage::

    parrot sdd worktree baseline create --base origin/dev   # prints the checkout path
    parrot sdd worktree baseline remove <path>

## Function `main`

CLI entry point.

`main(argv: Sequence[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str] \| None` | `None` | Arguments (defaults to ``sys.argv[1:]``). |

Returns: `int` — Process exit code.

## Alias `worktree_root`

Re-exported from [`parrot.sdd.config.worktree_root`](API-Reference-parrot.sdd.config).
