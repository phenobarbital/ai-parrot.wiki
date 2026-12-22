# parrot.observability.attribution

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/observability/attribution.py)

UsageAttribution — immutable SDD identity for one dispatched unit of work (FEAT-783 M1).

## Class `UsageAttribution`

Immutable SDD attribution for one dispatched unit of work.

"Seat" is deliberately split into three fields: the codebase gives the word two
incompatible meanings (roster label ``"a"`` vs accounting seat ``"development.w1"``).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `feat_id` | `Optional[str]` | `None` |  |
| `task_id` | `Optional[str]` | `None` |  |
| `attempt_uid` | `Optional[str]` | `None` |  |
| `execution_id` | `Optional[str]` | `None` |  |
| `dispatch_kind` | `Optional[str]` | `None` |  |
| `roster_seat` | `Optional[str]` | `None` |  |
| `accounting_seat` | `Optional[str]` | `None` |  |
