# parrot.sdd.scripts.techwiki_bundle

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/sdd/scripts/techwiki_bundle.py)

CLI shim for ``parrot sdd techwiki bundle`` and ``sidebar``.

## Function `main`

Assemble a publishable technical-wiki bundle.

`main(argv: Sequence[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str] \| None` | `None` | Optional command-line arguments. |

Returns: `int` — Zero on success, one for validation errors, two for config or bundle errors, three when griffe is absent, or four with ``--strict`` when a module was skipped.
