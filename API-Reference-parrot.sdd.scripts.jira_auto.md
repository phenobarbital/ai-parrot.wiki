# parrot.sdd.scripts.jira_auto

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/sdd/scripts/jira_auto.py)

CLI shim for ``parrot sdd jira``: prepare, dispatch or reconcile automatic Jira publication.

## Function `main`

Run one ``parrot.sdd.jira_auto`` command in the publishing checkout.

`main(argv: Sequence[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str] \| None` | `None` | Optional command-line arguments, starting with the command name. |

Returns: `int` — The process exit code.
