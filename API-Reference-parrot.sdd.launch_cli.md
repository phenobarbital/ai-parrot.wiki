# parrot.sdd.launch_cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/sdd/launch_cli.py)

`parrot sdd launch worker|brief|fix` — the three interactive entry points of an SDD cycle (FEAT-633, C30 item 5).

## Function `brief`

Open a Claude session running `/sdd-brief SOURCE [flags...]` in the primary checkout.

`brief(ctx: click.Context, source: str, rest: tuple[str, ...]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `click.Context` |  |  |
| `source` | `str` |  |  |
| `rest` | `tuple[str, ...]` |  |  |

## Function `fix`

Open a Claude session running `/sdd-fix [issue-id | --top N ...]` in the primary checkout.

`fix(ctx: click.Context, rest: tuple[str, ...]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `click.Context` |  |  |
| `rest` | `tuple[str, ...]` |  |  |

## Function `launch`

Start an SDD cycle interactively: a sandboxed feature worker, a brief, or a ledger fix session.

`launch() -> None`

## Function `worker`

Prepare FEATURE and launch its sdd-worker console.

`worker(ctx: click.Context, feature: str, use_tmux: bool, detach: bool, sandbox: str | None, allowed_domains: tuple[str, ...], no_upstream: bool, no_gh_token: bool, claude_args: tuple[str, ...]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `click.Context` |  |  |
| `feature` | `str` |  |  |
| `use_tmux` | `bool` |  |  |
| `detach` | `bool` |  |  |
| `sandbox` | `str \| None` |  |  |
| `allowed_domains` | `tuple[str, ...]` |  |  |
| `no_upstream` | `bool` |  |  |
| `no_gh_token` | `bool` |  |  |
| `claude_args` | `tuple[str, ...]` |  |  |
