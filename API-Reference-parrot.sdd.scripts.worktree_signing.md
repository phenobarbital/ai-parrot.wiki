# parrot.sdd.scripts.worktree_signing

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/sdd/scripts/worktree_signing.py)

Defer and restore commit signing for one SDD linked worktree (host only).

A sandboxed worker cannot reach the operator's signing key (~/.gnupg and agent sockets stay hidden), but a
linked worktree inherits commit.gpgsign=true. The worker launcher defers signing in that worktree's
config.worktree; push-protection disable re-signs the unpushed commits on the host before the push.

## Alias `EXIT_TARGET`

Re-exported from [`parrot.sdd.scripts.worktree_sync.EXIT_TARGET`](API-Reference-parrot.sdd.scripts.worktree_sync).

## Alias `EXIT_TRANSPORT`

Re-exported from [`parrot.sdd.scripts.worktree_sync.EXIT_TRANSPORT`](API-Reference-parrot.sdd.scripts.worktree_sync).

## Attribute `SIGNING_DEFERRED_KEY`

## Alias `SyncError`

Re-exported from [`parrot.sdd.scripts.worktree_sync.SyncError`](API-Reference-parrot.sdd.scripts.worktree_sync).

## Function `defer_signing`

Defer commit signing in wt when its effective commit.gpgsign is true.

Reads "git -C wt config --type=bool commit.gpgsign" first: anything but true (including a Git error, e.g.
wt is not a repository) returns None and writes nothing. When the marker is already set, returns
"commit signing already deferred". Otherwise sets extensions.worktreeConfig=true if it is not effectively
true, writes SIGNING_DEFERRED_KEY=true and then commit.gpgsign=false with "git config --worktree", and verifies
the effective commit.gpgsign is now false.

`defer_signing(wt: Path) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wt` | `Path` |  |  |

Returns: `str | None` — None when signing is not required, else an operator-facing summary.

Raises:

- `SyncError` — EXIT_TRANSPORT inside a sandbox (in_sandbox()); EXIT_TARGET when wt is the primary checkout
(--git-dir equals --git-common-dir), the common config sets core.worktree or core.bare=true, a git
config write fails, or the effective value is still true afterwards. Never writes commit.gpgsign outside config.worktree.

## Alias `in_sandbox`

Re-exported from [`parrot.sdd.scripts.worktree_sync.in_sandbox`](API-Reference-parrot.sdd.scripts.worktree_sync).

## Function `resign_deferred_commits`

Re-sign the unpushed commits of wt and restore its signing configuration.

Without SIGNING_DEFERRED_KEY in wt's config, returns None and writes nothing. Otherwise takes
"git rev-list --topo-order --reverse --parents HEAD --not --remotes=origin"; for each commit, in that order,
reads the raw object ("git cat-file commit") and creates its replacement with
"git commit-tree -S <tree> -p <mapped parent>..." (message on stdin, GIT_AUTHOR_NAME / GIT_AUTHOR_EMAIL /
GIT_AUTHOR_DATE from the original author header, committer from the host configuration). A parent that was
not rewritten keeps its SHA. After the last commit, moves HEAD with "git update-ref HEAD <new> <old>",
then unsets commit.gpgsign and SIGNING_DEFERRED_KEY in config.worktree. With no unpushed commit, only the
configuration is restored.

`resign_deferred_commits(wt: Path) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wt` | `Path` |  |  |

Returns: `str | None` — None when signing was never deferred, else a summary such as "re-signed 3 commit(s)".

Raises:

- `SyncError` — EXIT_TRANSPORT inside a sandbox; EXIT_TARGET when a commit-tree -S fails (no key, locked
agent), a commit carries an encoding or mergetag header, or update-ref refuses because HEAD moved.
On any of those refusals no ref and no config value has changed. EXIT_TARGET also when restoring
the worktree config fails; the marker then stays, so a retry completes the restore.
