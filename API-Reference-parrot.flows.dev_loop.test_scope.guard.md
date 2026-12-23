# parrot.flows.dev_loop.test_scope.guard

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/test_scope/guard.py)

Over-broad pytest guard for sdd-coder attempts (FEAT-563, spec Module 3).

## Attribute `BLOCK_MESSAGE`

Type: `str`

## Class `GuardOutcome`

Guard decision for one command.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `action` | `str` |  |  |
| `argvs` | `tuple[tuple[str, ...], ...]` | `()` |  |
| `message` | `str` | `''` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `action` | `str` |  |  |
| `argvs` | `tuple[tuple[str, ...], ...]` | `()` |  |
| `message` | `str` | `''` |  |

## Alias `RunnerAdapter`

Re-exported from [`parrot.flows.dev_loop.test_scope.runners.base.RunnerAdapter`](API-Reference-parrot.flows.dev_loop.test_scope.runners.base).

## Alias `RunnerRegistry`

Re-exported from [`parrot.flows.dev_loop.test_scope.runners.registry.RunnerRegistry`](API-Reference-parrot.flows.dev_loop.test_scope.runners.registry).

## Alias `ScopePlan`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.ScopePlan`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Attribute `VERDICT_ARGV`

Type: `tuple[str, ...]`

## Alias `changed_files`

Re-exported from [`parrot.flows.dev_loop.test_scope.select.changed_files`](API-Reference-parrot.flows.dev_loop.test_scope.select).

## Function `guard_argv`

Return a task-tier validation verdict for a broad registered runner command.

`guard_argv(argv: Sequence[str], *, worktree: Path) -> GuardOutcome`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  |  |
| `worktree` | `Path` |  |  |

Returns: `GuardOutcome`

## Function `guard_bash`

Return a verdict command for one broad runner command, bare or wrapped; real compounds remain allowed.

`guard_bash(command: str, *, worktree: Path) -> tuple[GuardOutcome, str | None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `str` |  |  |
| `worktree` | `Path` |  |  |

Returns: `tuple[GuardOutcome, str | None]`

## Alias `load_registry`

Re-exported from [`parrot.flows.dev_loop.test_scope.runners.registry.load_registry`](API-Reference-parrot.flows.dev_loop.test_scope.runners.registry).

## Alias `parse_validation_commands`

Re-exported from [`parrot.flows.dev_loop.test_scope.contract.parse_validation_commands`](API-Reference-parrot.flows.dev_loop.test_scope.contract).

## Alias `plan_tests`

Re-exported from [`parrot.flows.dev_loop.test_scope.select.plan_tests`](API-Reference-parrot.flows.dev_loop.test_scope.select).

## Alias `read_attempt_context`

Re-exported from [`parrot.flows.dev_loop.test_scope.context.read_attempt_context`](API-Reference-parrot.flows.dev_loop.test_scope.context).
