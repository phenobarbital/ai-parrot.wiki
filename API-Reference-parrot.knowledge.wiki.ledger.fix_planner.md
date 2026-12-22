# parrot.knowledge.wiki.ledger.fix_planner

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/ledger/fix_planner.py)

Pure fix planner for the SDD work ledger (FEAT-572 Module 1).

No I/O, no async, no store access, no clock except an injectable ``generated_at``:
every filesystem fact reaches this module as an argument. Ordering, grouping and
lane rules live here and ONLY here — the ``/sdd-fix`` twins execute
``wikitoolkit ledger plan-fix --json`` and never re-implement them.

## Attribute `ALWAYS_SDD_KINDS`

Type: `Final[frozenset[str]]`

## Attribute `CODE_PATH_EXCLUDE_PREFIXES`

Type: `Final[tuple[str, ...]]`

## Attribute `Execution`

## Attribute `FAST_LANE_KINDS`

Type: `Final[frozenset[str]]`

## Attribute `FAST_LANE_MAX_FILES`

Type: `Final[int]`

## Attribute `FAST_LANE_SEVERITIES`

Type: `Final[frozenset[str]]`

## Class `FixGroup`

A connected component of issues sharing at least one code file.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `group_id` | `str` |  |  |
| `issues` | `list[FixIssue]` |  |  |
| `files` | `list[str]` |  |  |
| `max_severity` | `IssueSeverity` |  |  |
| `lane` | `Lane` | `'sdd'` |  |
| `lane_reason` | `str` | `''` |  |
| `execution` | `Execution` | `'delegated'` |  |
| `execution_reason` | `str` | `''` |  |
| `suggested_slug` | `str` | `''` |  |
| `parents` | `list[ParentFeature]` |  |  |

## Class `FixIssue`

One ledger issue as the planner sees it (a projection of ``_issue_dict``).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `issue_id` | `str` |  |  |
| `title` | `str` |  |  |
| `kind` | `IssueKind` |  |  |
| `severity` | `IssueSeverity` |  |  |
| `discovered_from` | `str \| None` | `None` |  |
| `about` | `list[str]` |  |  |
| `files` | `list[str]` |  |  |

## Class `FixPlan`

The full, ordered plan the twins render and execute (S2: ``groups`` is deterministic).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `planner_version` | `str` | `PLANNER_VERSION` |  |
| `generated_at` | `str` |  |  |
| `total_open` | `int` |  |  |
| `groups` | `list[FixGroup]` |  |  |
| `filters` | `dict[str, str \| None]` |  |  |

## Attribute `INLINE_KINDS`

Type: `Final[frozenset[str]]`

## Alias `IssueKind`

Re-exported from [`parrot.knowledge.wiki.ledger.events.IssueKind`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `IssueSeverity`

Re-exported from [`parrot.knowledge.wiki.ledger.events.IssueSeverity`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Attribute `Lane`

## Attribute `PLANNER_VERSION`

Type: `Final[str]`

## Class `ParentFeature`

A feature that discovered issues in this group, and whether it is still open.

``completed_at`` is the per-spec index's stamp, NOT the spec's ``**Status**``.
``open`` is exactly ``completed_at is None`` AND the parent was present in the
caller-supplied mapping — unknown is never treated as open.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `feature_id` | `str` |  |  |
| `completed_at` | `str \| None` | `None` |  |
| `open` | `bool` | `False` |  |

## Alias `SEVERITY_ORDER`

Re-exported from [`parrot.knowledge.wiki.ledger.events.SEVERITY_ORDER`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Function `decide_execution`

Return how the group's fix is built, plus a one-line reason (FEAT-965).

"inline" only when ``group.lane == "fast"`` AND every issue kind is in ``INLINE_KINDS``;
"delegated" otherwise (any SDD-lane group, any Fast-lane group holding a non-lint issue).
Pure; reads ``group.lane``, so it runs after ``decide_lane``.

`decide_execution(group: FixGroup) -> tuple[Execution, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `group` | `FixGroup` |  |  |

Returns: `tuple[Execution, str]`

## Function `decide_lane`

Return the lane for one group plus a one-line reason (spec §2 predicate on ``max_severity``).

``override`` short-circuits the heuristic ("forced by --lane") but is never a safety
bypass (S7): ``override == "fast"`` raises ``ValueError`` when ``max_severity`` is
``critical`` or any issue is a ``vulnerability``.

`decide_lane(group: FixGroup, *, override: Lane | None = None) -> tuple[Lane, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `group` | `FixGroup` |  |  |
| `override` | `Lane \| None` | `None` |  |

Returns: `tuple[Lane, str]`

## Function `files_for`

Extract sorted, de-duplicated repo-relative code paths from ``about`` symbol ids.

``sym:<path>#<qualname>`` → ``<path>``; bare ``sym:<path>`` → ``<path>``. Ids without
the ``sym:`` prefix are ignored; paths under ``CODE_PATH_EXCLUDE_PREFIXES`` are dropped
(a spec or doc is context, never a grouping edge). This is the ONLY grouping contract
(S1) — ``LedgerService.get_context()`` substring matching must never be used for it.

`files_for(about: Sequence[str]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `about` | `Sequence[str]` |  |  |

Returns: `list[str]`

## Function `group_issues`

Partition issues into connected components of the issue↔file graph.

Two issues share a component when they share at least one file, directly or
transitively. An issue with no files is its own singleton. Issues inside a group are
sorted by ``(SEVERITY_ORDER, issue_id)``; groups by
``(SEVERITY_ORDER[max_severity], -len(issues), group_id)``. ``lane``/``lane_reason``/
``suggested_slug`` are left at their defaults for ``decide_lane``/``suggest_slug``.

`group_issues(issues: Sequence[FixIssue]) -> list[FixGroup]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issues` | `Sequence[FixIssue]` |  |  |

Returns: `list[FixGroup]`

## Function `plan_fix_batch`

Build the ordered, lane-labelled plan from ``ready_work()`` rows (see spec §3 M1 for the full contract).

`plan_fix_batch(issues: Sequence[Mapping[str, Any]], *, kind: IssueKind | None = None, severity: IssueSeverity | None = None, lane_override: Lane | None = None, parent_index_status: Mapping[str, str | None] | None = None, generated_at: str | None = None) -> FixPlan`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issues` | `Sequence[Mapping[str, Any]]` |  |  |
| `kind` | `IssueKind \| None` | `None` |  |
| `severity` | `IssueSeverity \| None` | `None` |  |
| `lane_override` | `Lane \| None` | `None` |  |
| `parent_index_status` | `Mapping[str, str \| None] \| None` | `None` |  |
| `generated_at` | `str \| None` | `None` |  |

Returns: `FixPlan`

## Function `suggest_slug`

Deterministic kebab-case slug from the group's dominant file (pure; NOT unique — the CLI de-duplicates).

`suggest_slug(group: FixGroup) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `group` | `FixGroup` |  |  |

Returns: `str`
