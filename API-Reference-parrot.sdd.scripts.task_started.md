# parrot.sdd.scripts.task_started

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/sdd/scripts/task_started.py)

Record a best-effort ``task.started`` event in the shared SDD ledger (FEAT-1043; replaces the /sdd-start heredoc).

## Function `main`

``parrot sdd task started <TASK-ID> <feature-slug>``: best-effort task.started ledger event; always 0.

`main(argv: Sequence[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str] \| None` | `None` |  |

Returns: `int`
