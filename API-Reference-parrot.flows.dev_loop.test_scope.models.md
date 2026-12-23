# parrot.flows.dev_loop.test_scope.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/test_scope/models.py)

Pydantic boundary models for the test-scope kernel (FEAT-563). The ONLY kernel module importing pydantic.

## Class `CoreHitModel`

A changed core module that triggered escalation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |
| `module` | `str` |  |  |
| `fanin` | `int` |  |  |
| `forced` | `bool` |  |  |
| `distributions` | `list[str]` |  |  |

## Class `InvocationModel`

One per-distribution runner invocation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `distribution` | `str` |  |  |
| `argv` | `list[str]` |  |  |
| `targets` | `list[TestTargetModel]` |  |  |
| `runner` | `str` | `'pytest'` |  |
| `cwd` | `str` | `'.'` |  |
| `report_path` | `str` | `''` |  |
| `report_format` | `str` | `'junit'` |  |
| `timeout_s` | `int` | `0` |  |

## Alias `ScopePlan`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.ScopePlan`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Class `ScopePlanModel`

JSON-serialisable mirror of `ScopePlan`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tier` | `Literal['task', 'merge', 'feature']` |  |  |
| `invocations` | `list[InvocationModel]` |  |  |
| `escalated` | `list[str]` |  |  |
| `notes` | `list[str]` |  |  |
| `core_hits` | `list[CoreHitModel]` |  |  |
| `skipped_escalations` | `list[str]` |  |  |
| `cap_hits` | `dict[str, list[str]]` |  |  |
| `cap_impacted` | `dict[str, str]` |  |  |
| `mode` | `str` | `'fallback'` |  |
| `cached` | `list[str]` |  |  |

### Method `ScopePlanModel.from_plan`

Convert the stdlib dataclass plan into its Pydantic mirror.

`from_plan(plan: ScopePlan) -> 'ScopePlanModel'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plan` | `ScopePlan` |  |  |

Returns: `'ScopePlanModel'`

## Class `TestTargetModel`

One selected test path and why it was selected.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |
| `distribution` | `str` |  |  |
| `reason` | `Literal['declared', 'contract', 'mirror', 'import', 'core', 'escalated']` |  |  |
