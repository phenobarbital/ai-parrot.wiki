# parrot.flows.dev_loop.test_scope.datatypes

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/flows/dev_loop/test_scope/datatypes.py)

Frozen, stdlib-only data carriers for the test-scope kernel (FEAT-563).

## Class `AttemptContext`

Written by the sdd-coder engine into an attempt's per-worktree git dir.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tier` | `str` |  |  |
| `task_id` | `str` |  |  |
| `task_file` | `str` |  |  |
| `base_ref` | `str` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tier` | `str` |  |  |
| `task_id` | `str` |  |  |
| `task_file` | `str` |  |  |
| `base_ref` | `str` |  |  |

## Class `BaselineVerdict`

Classification of one failed node id against origin/<base_branch> (FEAT-699).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `nodeid` | `str` |  |  |
| `status` | `str` |  |  |
| `detail` | `str` | `''` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `nodeid` | `str` |  |  |
| `status` | `str` |  |  |
| `detail` | `str` | `''` |  |

## Class `CoreHit`

A changed core source module that triggers escalation.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |
| `module` | `str` |  |  |
| `fanin` | `int` |  |  |
| `forced` | `bool` |  |  |
| `distributions` | `tuple[str, ...]` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |
| `module` | `str` |  |  |
| `fanin` | `int` |  |  |
| `forced` | `bool` |  |  |
| `distributions` | `tuple[str, ...]` |  |  |

## Class `Failure`

One failed node as a seat sees it.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `runner` | `str` |  |  |
| `nodeid` | `str` |  |  |
| `verdict` | `str` |  |  |
| `excerpt` | `str` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `runner` | `str` |  |  |
| `nodeid` | `str` |  |  |
| `verdict` | `str` |  |  |
| `excerpt` | `str` |  |  |

## Class `GreenCacheEntry`

One cached-green test target within a feature (FEAT-699 green cache).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `str` |  |  |
| `key` | `str` |  |  |
| `recorded_at` | `str` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `str` |  |  |
| `key` | `str` |  |  |
| `recorded_at` | `str` |  |  |

## Class `Invocation`

One runner command for exactly one (runner, distribution) group (FEAT-709).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `distribution` | `str` |  |  |
| `argv` | `tuple[str, ...]` |  |  |
| `targets` | `tuple[TestTarget, ...]` |  |  |
| `runner` | `str` | `'pytest'` |  |
| `cwd` | `str` | `'.'` |  |
| `report_path` | `str` | `''` |  |
| `report_format` | `str` | `'junit'` |  |
| `timeout_s` | `int` | `0` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `distribution` | `str` |  |  |
| `argv` | `tuple[str, ...]` |  |  |
| `targets` | `tuple[TestTarget, ...]` |  |  |
| `runner` | `str` | `'pytest'` |  |
| `cwd` | `str` | `'.'` |  |
| `report_path` | `str` | `''` |  |
| `report_format` | `str` | `'junit'` |  |
| `timeout_s` | `int` | `0` |  |

## Class `LedgerEntry`

Last green escalated run for one distribution.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `distribution` | `str` |  |  |
| `core_blobs` | `dict[str, str]` |  |  |
| `impact_blobs` | `dict[str, str]` | `dict()` |  |
| `impacted_hash` | `str` | `''` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `distribution` | `str` |  |  |
| `core_blobs` | `dict[str, str]` |  |  |
| `impact_blobs` | `dict[str, str]` | `field(default_factory=dict)` |  |
| `impacted_hash` | `str` | `''` |  |

## Class `RunReport`

Normalized outcome of one Invocation, whatever its runner.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `runner` | `str` |  |  |
| `suite` | `str` |  |  |
| `tests` | `int` |  |  |
| `passed` | `int` |  |  |
| `failed` | `int` |  |  |
| `errors` | `int` |  |  |
| `skipped` | `int` |  |  |
| `duration_s` | `float` |  |  |
| `exit_code` | `int` |  |  |
| `status` | `str` |  |  |
| `nodes` | `tuple[tuple[str, str], ...]` | `()` |  |
| `failure_text` | `Mapping[str, str]` | `(lambda: MappingProxyType({}))()` |  |
| `unmapped` | `int` | `0` |  |
| `unmapped_outside_rootdir` | `int` | `0` |  |
| `diagnostic` | `str` | `''` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `runner` | `str` |  |  |
| `suite` | `str` |  |  |
| `tests` | `int` |  |  |
| `passed` | `int` |  |  |
| `failed` | `int` |  |  |
| `errors` | `int` |  |  |
| `skipped` | `int` |  |  |
| `duration_s` | `float` |  |  |
| `exit_code` | `int` |  |  |
| `status` | `str` |  |  |
| `nodes` | `tuple[tuple[str, str], ...]` | `()` |  |
| `failure_text` | `Mapping[str, str]` | `field(default_factory=lambda: MappingProxyType({}))` |  |
| `unmapped` | `int` | `0` |  |
| `unmapped_outside_rootdir` | `int` | `0` |  |
| `diagnostic` | `str` | `''` |  |

## Class `RunnerContract`

One runner block of a schema-2 Validation Contract (FEAT-709).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  |  |
| `targets` | `tuple[str, ...]` |  |  |
| `settings` | `Mapping[str, str]` | `(lambda: MappingProxyType({}))()` |  |
| `tiers` | `tuple[str, ...]` | `('task', 'merge', 'feature')` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  |  |
| `targets` | `tuple[str, ...]` |  |  |
| `settings` | `Mapping[str, str]` | `field(default_factory=lambda: MappingProxyType({}))` |  |
| `tiers` | `tuple[str, ...]` | `('task', 'merge', 'feature')` |  |

## Class `RunnerSummary`

Per-invocation counts inside a verdict.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `runner` | `str` |  |  |
| `suite` | `str` |  |  |
| `tests` | `int` |  |  |
| `passed` | `int` |  |  |
| `failed` | `int` |  |  |
| `errors` | `int` |  |  |
| `skipped` | `int` |  |  |
| `cached` | `int` |  |  |
| `duration_s` | `float` |  |  |
| `exit_code` | `int` |  |  |
| `status` | `str` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `runner` | `str` |  |  |
| `suite` | `str` |  |  |
| `tests` | `int` |  |  |
| `passed` | `int` |  |  |
| `failed` | `int` |  |  |
| `errors` | `int` |  |  |
| `skipped` | `int` |  |  |
| `cached` | `int` |  |  |
| `duration_s` | `float` |  |  |
| `exit_code` | `int` |  |  |
| `status` | `str` |  |  |

## Class `ScopePlan`

The per-tier selection result.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tier` | `str` |  |  |
| `invocations` | `tuple[Invocation, ...]` |  |  |
| `escalated` | `tuple[str, ...]` |  |  |
| `core_hits` | `tuple[CoreHit, ...]` |  |  |
| `skipped_escalations` | `tuple[str, ...]` |  |  |
| `notes` | `tuple[str, ...]` |  |  |
| `cap_hits` | `Mapping[str, tuple[str, ...]]` | `(lambda: MappingProxyType({}))()` |  |
| `cap_impacted` | `Mapping[str, str]` | `(lambda: MappingProxyType({}))()` |  |
| `mode` | `str` | `'fallback'` |  |
| `cached` | `tuple[str, ...]` | `()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tier` | `str` |  |  |
| `invocations` | `tuple[Invocation, ...]` |  |  |
| `escalated` | `tuple[str, ...]` |  |  |
| `core_hits` | `tuple[CoreHit, ...]` |  |  |
| `skipped_escalations` | `tuple[str, ...]` |  |  |
| `notes` | `tuple[str, ...]` |  |  |
| `cap_hits` | `Mapping[str, tuple[str, ...]]` | `field(default_factory=lambda: MappingProxyType({}))` |  |
| `cap_impacted` | `Mapping[str, str]` | `field(default_factory=lambda: MappingProxyType({}))` |  |
| `mode` | `str` | `'fallback'` |  |
| `cached` | `tuple[str, ...]` | `()` |  |

## Class `TestContract`

Normalized Validation Contract (index header ``test_contract``; schema 2, schema 1 lifted).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schema` | `int` |  |  |
| `runners` | `tuple[RunnerContract, ...] \| None` | `None` |  |
| `digest` | `str` | `''` |  |
| `tests` | `tuple[str, ...] \| None` | `None` |  |
| `markers` | `tuple[str, ...] \| None` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `schema` | `int` |  |  |
| `runners` | `tuple[RunnerContract, ...]` |  |  |
| `digest` | `str` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `pytest` | `RunnerContract \| None` | The pytest block, if any (green cache, planner markers, legacy consumers). |

## Class `TestTarget`

One pytest operand selected for a plan.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |
| `distribution` | `str` |  |  |
| `reason` | `str` |  |  |
| `runner` | `str` | `'pytest'` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |
| `distribution` | `str` |  |  |
| `reason` | `str` |  |  |
| `runner` | `str` | `'pytest'` |  |

## Class `ValidationVerdict`

The only validation payload a coder seat ever receives (FEAT-709).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schema` | `int` |  |  |
| `status` | `str` |  |  |
| `tier` | `str` |  |  |
| `runners` | `tuple[RunnerSummary, ...]` |  |  |
| `failures` | `tuple[Failure, ...]` |  |  |
| `cached` | `tuple[str, ...]` | `()` |  |
| `notes` | `tuple[str, ...]` | `()` |  |
| `evidence` | `tuple[str, ...]` | `()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `schema` | `int` |  |  |
| `status` | `str` |  |  |
| `tier` | `str` |  |  |
| `runners` | `tuple[RunnerSummary, ...]` |  |  |
| `failures` | `tuple[Failure, ...]` |  |  |
| `cached` | `tuple[str, ...]` | `()` |  |
| `notes` | `tuple[str, ...]` | `()` |  |
| `evidence` | `tuple[str, ...]` | `()` |  |
