# parrot.knowledge.wiki.ledger.operations

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/ledger/operations.py)

Framework-free ledger operations (FEAT-540 M3).

The ledger tools in :mod:`parrot.knowledge.wiki.tools` are thin adapters over the
``op_ledger_*`` coroutines defined here. Nothing in this module imports
the tool framework; the schemas mirror the ``wikitoolkit ledger`` CLI options one
for one so an agent filing through MCP cannot persist a kind or severity the CLI
would have rejected.

## Alias `IssueKind`

Re-exported from [`parrot.knowledge.wiki.ledger.events.IssueKind`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `IssueSeverity`

Re-exported from [`parrot.knowledge.wiki.ledger.events.IssueSeverity`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `IssueStatus`

Re-exported from [`parrot.knowledge.wiki.ledger.events.IssueStatus`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Class `LedgerClaimInput`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `issue_id` | `str` |  | Issue ID to claim |
| `actor` | `str \| None` | `None` | Actor claiming the issue, e.g. agent:sdd-fix (default: the request actor) |

## Class `LedgerCloseInput`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `issue_id` | `str` |  | Issue ID to close |
| `reason` | `str` |  | Reason for closing |
| `actor` | `str \| None` | `None` | Actor closing the issue, e.g. agent:sdd-fix (default: the request actor) |
| `resolved_by` | `str \| None` | `None` | Evidence that resolved the issue, e.g. commit:<sha> or task:TASK-<NNN> (FEAT-572 S4) |

## Class `LedgerContextInput`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `file_paths` | `list[str]` |  | File paths to scope context to |
| `max_tokens` | `int` | `3000` | Maximum tokens in response |

## Class `LedgerListInput`

Schema mirrors `wikitoolkit ledger list` options one for one.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `statuses` | `list[IssueStatus] \| None` | `None` | Statuses to include (default open+claimed) |
| `all_statuses` | `bool` | `False` | Include every status; overrides statuses |
| `kind` | `IssueKind \| None` | `None` | Filter by issue kind |
| `severity` | `IssueSeverity \| None` | `None` | Filter by severity |
| `about_prefix` | `str \| None` | `None` | Keep issues with an about entry starting with this prefix |

## Class `LedgerOpenInput`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `str` |  | One-line issue title |
| `body` | `str` |  | What is wrong, where (file + symbol), why it matters, suggested fix |
| `kind` | `IssueKind` | `'bug'` | Issue kind: bug\|tech_debt\|feature_gap\|vulnerability\|lint |
| `severity` | `IssueSeverity` | `'minor'` | Issue severity: critical\|major\|minor\|low |
| `discovered_from` | `str` |  | Source: spec:<FEAT-ID>, task:<TASK-ID> or review:<TASK-ID> |
| `about` | `list[str] \| None` | `None` | Affected symbols/files, repo-relative, e.g. sym:pkg/mod.py#Func |

## Class `LedgerReadyInput`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `IssueKind \| None` | `None` | Filter by issue kind: bug\|tech_debt\|feature_gap\|vulnerability\|lint |

## Alias `LedgerService`

Re-exported from [`parrot.knowledge.wiki.ledger.service.LedgerService`](API-Reference-parrot.knowledge.wiki.ledger.service).

## Class `LedgerShowInput`

Schema mirrors `wikitoolkit ledger show` one for one.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `issue_id` | `str` |  | Issue id, with or without the issue: prefix |
| `include_history` | `bool` | `True` | Include the issue's event history |

## Alias `OperationResult`

Re-exported from [`parrot.knowledge.wiki.operations.OperationResult`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `current_actor`

Re-exported from [`parrot.knowledge.wiki.actor.current_actor`](API-Reference-parrot.knowledge.wiki.actor).

## Attribute `logger`

## Function `op_ledger_claim`

ledger_claim — claim an issue; the scoped actor wins over the argument.

`op_ledger_claim(service: LedgerService, params: LedgerClaimInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `LedgerService` |  |  |
| `params` | `LedgerClaimInput` |  |  |
| `**context` | `Any` | `{}` |  |

Returns: `OperationResult`

## Function `op_ledger_close`

ledger_close — close an issue, carrying the evidence reference and actor through.

`op_ledger_close(service: LedgerService, params: LedgerCloseInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `LedgerService` |  |  |
| `params` | `LedgerCloseInput` |  |  |
| `**context` | `Any` | `{}` |  |

Returns: `OperationResult`

## Function `op_ledger_context`

ledger_context — ledger context scoped to ``params.file_paths``.

`op_ledger_context(service: LedgerService, params: LedgerContextInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `LedgerService` |  |  |
| `params` | `LedgerContextInput` |  |  |
| `**context` | `Any` | `{}` |  |

Returns: `OperationResult`

## Function `op_ledger_list`

Return enriched ledger issues as consistent human text and structured data.

`op_ledger_list(service: LedgerService, params: LedgerListInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `LedgerService` |  | Ledger service used to retrieve the filtered issue rows. |
| `params` | `LedgerListInput` |  | Validated list filters matching the CLI options. |
| `**context` | `Any` | `{}` | Transport context accepted for operation compatibility. |

Returns: `OperationResult` — Rendered issue text alongside the structured ``{"issues": ...}`` payload.

## Function `op_ledger_open`

ledger_open — open a new issue, attributed to the request actor.

`op_ledger_open(service: LedgerService, params: LedgerOpenInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `LedgerService` |  |  |
| `params` | `LedgerOpenInput` |  |  |
| `**context` | `Any` | `{}` |  |

Returns: `OperationResult`

## Function `op_ledger_ready`

ledger_ready — list ready (unclaimed) work, optionally filtered by kind.

`op_ledger_ready(service: LedgerService, params: LedgerReadyInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `LedgerService` |  |  |
| `params` | `LedgerReadyInput` |  |  |
| `**context` | `Any` | `{}` |  |

Returns: `OperationResult`

## Function `op_ledger_show`

ledger_show — one issue with body (+ history) → data={"issue":…, "history":[…]}; is_error when unknown.

`op_ledger_show(service: LedgerService, params: LedgerShowInput, **context: Any) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `LedgerService` |  |  |
| `params` | `LedgerShowInput` |  |  |
| `**context` | `Any` | `{}` |  |

Returns: `OperationResult`

## Alias `render_issue_listing`

Re-exported from [`parrot.knowledge.wiki.ledger.listing.render_issue_listing`](API-Reference-parrot.knowledge.wiki.ledger.listing).

## Alias `scoped_actor`

Re-exported from [`parrot.knowledge.wiki.actor.scoped_actor`](API-Reference-parrot.knowledge.wiki.actor).
