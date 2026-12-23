# parrot_tools.odoo.fieldservice_activities

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-tools/src/parrot_tools/odoo/fieldservice_activities.py)

OCA field-service activities (FEAT-1044): probe, snapshot, refusal rules and approval text.

Private helpers of ``OdooFieldServiceToolkit``; no tools live here.

## Attribute `ACTIVITY_FIELDS`

## Alias `Execute`

Re-exported from [`parrot_tools.odoo.fieldservice_returns.Execute`](API-Reference-parrot_tools.odoo.fieldservice_returns).

## Alias `FsmActivity`

Re-exported from [`parrot_tools.odoo.models.fieldservice_entities.FsmActivity`](API-Reference-parrot_tools.odoo.models.fieldservice_entities).

## Alias `FsmActivityOutcome`

Re-exported from [`parrot_tools.odoo.models.fieldservice_envelopes.FsmActivityOutcome`](API-Reference-parrot_tools.odoo.models.fieldservice_envelopes).

## Attribute `NAME_MAX`

## Function `apply_activities`

§2.9. Never retries; always reads back after action_done; stops at the first error/unknown;
never calls action_cancel. Requested ids are processed in snapshot order.

`apply_activities(execute: Execute, activities: Sequence[FsmActivity], requested: Sequence[int], *, author_id: int | None, answered: Callable[[Exception], bool], user_message: Callable[[Exception], str | None]) -> list[FsmActivityOutcome]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `execute` | `Execute` |  |  |
| `activities` | `Sequence[FsmActivity]` |  |  |
| `requested` | `Sequence[int]` |  |  |
| `author_id` | `int \| None` |  |  |
| `answered` | `Callable[[Exception], bool]` |  |  |
| `user_message` | `Callable[[Exception], str \| None]` |  |  |

Returns: `list[FsmActivityOutcome]`

## Function `changed_after_approval`

Exactly §2.7 (the only definition).

``after`` None (unreadable) → True; a requested id missing, its clean_name changed or not ``todo`` → True;
``compare_required`` (complete_fso only) and the ``(id, state)`` set of required activities differs → True.
Unrequested optional activities are ignored.

`changed_after_approval(before: Sequence[FsmActivity], after: Sequence[FsmActivity] | None, requested: Sequence[int], *, compare_required: bool) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `before` | `Sequence[FsmActivity]` |  |  |
| `after` | `Sequence[FsmActivity] \| None` |  |  |
| `requested` | `Sequence[int]` |  |  |
| `compare_required` | `bool` |  |  |

Returns: `bool`

## Function `clean_name`

Strip control characters, collapse whitespace, cut to NAME_MAX with "…"; "" when nothing is left.

`clean_name(name: str | None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str \| None` |  |  |

Returns: `str`

## Function `pending_required`

Required activities in state ``todo``, snapshot order.

`pending_required(activities: Sequence[FsmActivity]) -> list[FsmActivity]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `activities` | `Sequence[FsmActivity]` |  |  |

Returns: `list[FsmActivity]`

## Function `read_activities`

ONE unpaginated search_read of the order's activities, ordered ``sequence, id``.

Raises ``ValueError`` when a row does not validate (e.g. unknown state) so the caller reports "unreadable".

`read_activities(execute: Execute, order_id: int) -> list[FsmActivity]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `execute` | `Execute` |  |  |
| `order_id` | `int` |  |  |

Returns: `list[FsmActivity]`

## Function `refuse_activities`

§2.4 rules in order; None = may proceed, else ``(status, warnings, detail)``.

not in snapshot → ("conflict", ["activity_not_in_order:<id>"]); not todo → ("conflict", ["activity_not_todo:<id>"]);
clean_name empty → ("conflict", ["activity_unreadable:<id>"]); require_all_required and a required todo
activity not requested → ("blocked", ["activities_pending"], "Pending required activities: <names>") with the
detail cut to 200 chars. Atomic: the first failing rule decides, nothing is partly accepted.

`refuse_activities(activities: Sequence[FsmActivity], requested: Sequence[int], *, require_all_required: bool) -> tuple[str, list[str], str | None] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `activities` | `Sequence[FsmActivity]` |  |  |
| `requested` | `Sequence[int]` |  |  |
| `require_all_required` | `bool` |  |  |

Returns: `tuple[str, list[str], str | None] | None`

## Function `representative_user`

``(user_id, display name, warning)`` for the order's fsm.person (§2.8).

fsm.person.partner_id → res.users [("partner_id", "=", partner), ("share", "=", False)] (active by default).
Exactly one → that user; zero/several or no partner → (None, None, "completed_by_unresolved");
any read exception → (None, None, "completed_by_unreadable").

`representative_user(execute: Execute, person_id: int) -> tuple[int | None, str | None, str | None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `execute` | `Execute` |  |  |
| `person_id` | `int` |  |  |

Returns: `tuple[int | None, str | None, str | None]`

## Function `summary_items`

``"<a> (#<id>); <b> (#<id>)"`` — clean names in snapshot order, each with its id (§2.6).

`summary_items(activities: Sequence[FsmActivity], requested: Sequence[int]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `activities` | `Sequence[FsmActivity]` |  |  |
| `requested` | `Sequence[int]` |  |  |

Returns: `str`

## Function `support_status`

Classify the ``fields_get('fsm.activity')`` outcome (§2.1).

An exception → "unreadable" (never cached by the caller); a mapping missing any ACTIVITY_FIELDS (including an
empty or non-mapping answer) → "unsupported"; otherwise "supported".

`support_status(metadata: Mapping[str, Any] | Exception) -> Literal['supported', 'unsupported', 'unreadable']`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metadata` | `Mapping[str, Any] \| Exception` |  |  |

Returns: `Literal['supported', 'unsupported', 'unreadable']`

## Function `to_activity`

Normalize one wire row: Odoo ``False`` → None for _NULLABLE; drop ``fsm_order_id``; keep other extras.

`to_activity(row: Mapping[str, Any]) -> FsmActivity`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `row` | `Mapping[str, Any]` |  |  |

Returns: `FsmActivity`
