# parrot.sdd.scripts.techwiki_check

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/sdd/scripts/techwiki_check.py)

CLI shim for ``parrot sdd techwiki check``.

## Function `main`

Report a spec's declared documentation pages (never blocking).

By construction there is no blocking exit code.

`main(argv: Sequence[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str] \| None` | `None` | Optional command-line arguments. |

Returns: `int` — The process exit code.
