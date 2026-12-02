# parrot.sdd.scripts.techwiki_api

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/sdd/scripts/techwiki_api.py)

CLI shim for ``parrot sdd techwiki api``.

## Function `main`

Generate the Markdown API reference for configured packages.

`main(argv: Sequence[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str] \| None` | `None` | Optional command-line arguments. |

Returns: `int` — Zero on success, or the documented configuration/dependency/strict code.
