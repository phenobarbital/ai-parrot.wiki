# parrot.sdd.scripts.lint_scope

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/sdd/scripts/lint_scope.py)

Shared diff-scoped SDD lint command; delegates all writes to the engine pass.

## Function `main`

Parse check/apply, emit LintReport JSON, and return the specified 0/1/2.

`main(argv: list[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `list[str] \| None` | `None` |  |

Returns: `int`
