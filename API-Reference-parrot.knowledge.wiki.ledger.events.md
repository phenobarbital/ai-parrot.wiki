# parrot.knowledge.wiki.ledger.events

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/ledger/events.py)

## Class `InsightRecordedPayload`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `fact` | `str` |  |  |
| `title` | `str` |  |  |
| `category` | `str` | `'note'` |  |
| `derived_from` | `str` |  | Originating task, review, or spec id |
| `about` | `list[str]` |  | Related symbol or file ids |

## Class `IssueAcknowledgedPayload`

Explicit acceptance that an open critical issue must not block a merge.

Does NOT change `status`; the index sets `acknowledged=True` on the issue page.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `acknowledged_by` | `str` |  | Must be a human actor, e.g. human:jesus |
| `reason` | `str` |  |  |

## Class `IssueClaimedPayload`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `claimed_by` | `str` |  | Agent or task claiming work, e.g. task:TASK-3205 |

## Class `IssueClosedPayload`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `reason` | `str` |  |  |
| `closed_by` | `str` |  |  |
| `resolved_by` | `str \| None` | `None` |  |

## Attribute `IssueKind`

## Class `IssueLinkedPayload`

Link a ledger issue to its external tracker ticket (FEAT-986).

Carries ticket keys only. Never put a URL, a host or a credential here: the event
is committed to the shared log.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `system` | `Literal['jira']` | `'jira'` |  |
| `key` | `str` |  | External ticket key, e.g. NAV-1234 |
| `parent_key` | `str \| None` | `None` | Parent (Epic) key |
| `group` | `str` |  | Feature group: FEAT-<NNN> or 'unassigned' |
| `done` | `bool` | `False` | True once the ticket was finished in the tracker |

## Class `IssueOpenedPayload`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `str` |  |  |
| `body` | `str` |  |  |
| `kind` | `IssueKind` | `'bug'` |  |
| `severity` | `IssueSeverity` | `'minor'` |  |
| `discovered_from` | `str` |  | Source task/spec/review, e.g. task:TASK-3200, review:TASK-3200 |
| `about` | `list[str]` |  | Target code symbols/files, e.g. sym:pkg/mod.py#Func |
| `jira_auto_eligible` | `bool \| None` | `None` |  |

## Attribute `IssueSeverity`

## Attribute `IssueStatus`

## Class `IssueUnclaimedPayload`

Release a claim so the issue returns to the ready pool (FEAT-572).

Reduces ``claimed -> open`` and clears ``claimed_by``; a no-op on any
other status. Mirrors :class:`IssueClaimedPayload`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `unclaimed_by` | `str` |  | Actor releasing the claim, e.g. agent:sdd-fix |
| `reason` | `str` |  |  |

## Class `LedgerEvent`

Immutable single-line event serialized into events.jsonl.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `event_id` | `str` | `''` | SHA-1 hash hex digest (first 12 chars) |
| `kind` | `LedgerEventKind` |  |  |
| `subject` | `str` |  | Target identifier, e.g. issue:3f8a1c9e, task:TASK-1234, spec:FEAT-566 |
| `actor` | `str` |  | Author identifier, e.g. agent:codex, human:jesus |
| `ts` | `str` |  |  |
| `payload` | `dict[str, Any]` |  |  |

### Method `LedgerEvent.model_post_init`

Compute event_id if not provided.

`model_post_init(__context: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `Any` |  |  |

## Attribute `LedgerEventKind`

## Attribute `SEVERITY_ORDER`

Canonical severity order, most urgent first (FEAT-572, design research S6).

Defined HERE, beside the Literal it orders, so ``LedgerService.ready_work()``,
the fix planner, ``wikitoolkit ledger ready`` and the MCP ``ledger_ready`` tool
all share one key. Never redefine it in a consumer — import it.

Type: `Final[dict[IssueSeverity, int]]`

## Function `canonical_json_dumps`

Serialize an object to a canonical JSON string with sorted keys and no extra whitespace.

`canonical_json_dumps(obj: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `obj` | `Any` |  |  |

Returns: `str`

## Function `compute_event_id`

Compute a deterministic SHA-1 hash hex digest (first 12 chars) for an event.

`compute_event_id(kind: str, subject: str, actor: str, ts: str, payload: dict[str, Any]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  |  |
| `subject` | `str` |  |  |
| `actor` | `str` |  |  |
| `ts` | `str` |  |  |
| `payload` | `dict[str, Any]` |  |  |

Returns: `str`

## Function `compute_issue_id`

Compute a deterministic issue ID (first 12 chars of SHA-1) based on kind, title, and discovery source.

`compute_issue_id(kind: str, title: str, discovered_from: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  |  |
| `title` | `str` |  |  |
| `discovered_from` | `str` |  |  |

Returns: `str`
