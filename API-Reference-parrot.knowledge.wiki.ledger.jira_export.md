# parrot.knowledge.wiki.ledger.jira_export

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/ledger/jira_export.py)

Ledger -> Jira sync (FEAT-986): one Epic per feature group, one Task per ledger issue.

## Alias `IssueLinkedPayload`

Re-exported from [`parrot.knowledge.wiki.ledger.events.IssueLinkedPayload`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `JiraSyncSettings`

Re-exported from [`parrot.sdd.config.JiraSyncSettings`](API-Reference-parrot.sdd.config).

## Class `JiraSyncUnavailable`

ai-parrot-tools / the ``jira`` package is not installed, or the JIRA_* credentials are rejected.

## Class `JiraToolkitWriter`

``JiraWriter`` backed by ``parrot_tools.jiratoolkit.JiraToolkit`` (service-account JIRA_* settings).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `toolkit` | `Any` |  |  |
| `settings` | `JiraSyncSettings` |  |  |

### Method `JiraToolkitWriter.find_by_label`

Return the keys of the project's issues carrying ``label``.

`find_by_label(label: str) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `str` |  |  |

Returns: `list[str]`

Raises:

- `JiraSyncUnavailable` — Jira rejected the credentials.
- `RuntimeError` — The search itself failed (never treated as "no match").

### Method `JiraToolkitWriter.create`

Create an issue and return its key; the parent goes in ``parent`` or in ``settings.parent_field``.

`create(*, issue_type: str, summary: str, description: str, labels: list[str], parent_key: str | None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issue_type` | `str` |  |  |
| `summary` | `str` |  |  |
| `description` | `str` |  |  |
| `labels` | `list[str]` |  |  |
| `parent_key` | `str \| None` |  |  |

Returns: `str`

### Method `JiraToolkitWriter.finish`

Try each status in order; comment the issue only once one is reached. Return that status, or ``None``.

A ``ValueError`` (no path to the status) or a client error with HTTP 400 (e.g. the transition screen
requires a field) moves on to the next status. Nothing is commented when no status is reached, so a Task
that cannot be finished is not commented again on every push.

`finish(key: str, statuses: Sequence[str], comment: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |
| `statuses` | `Sequence[str]` |  |  |
| `comment` | `str` |  |  |

Returns: `str | None`

Raises:

- `JiraSyncUnavailable` — Jira rejected the credentials.

## Class `JiraWriter`

The Jira writes the exporter needs. Tests inject a fake; production uses ``JiraToolkitWriter``.

### Method `JiraWriter.find_by_label`

Return the keys of the project's issues carrying ``label`` (empty when none).

`find_by_label(label: str) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `str` |  |  |

Returns: `list[str]`

### Method `JiraWriter.create`

Create an issue and return its key.

`create(*, issue_type: str, summary: str, description: str, labels: list[str], parent_key: str | None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issue_type` | `str` |  |  |
| `summary` | `str` |  |  |
| `description` | `str` |  |  |
| `labels` | `list[str]` |  |  |
| `parent_key` | `str \| None` |  |  |

Returns: `str`

### Method `JiraWriter.finish`

Try each status in order; comment once one is reached. Return that status, or ``None``.

`finish(key: str, statuses: Sequence[str], comment: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |
| `statuses` | `Sequence[str]` |  |  |
| `comment` | `str` |  |  |

Returns: `str | None`

## Alias `LedgerService`

Re-exported from [`parrot.knowledge.wiki.ledger.service.LedgerService`](API-Reference-parrot.knowledge.wiki.ledger.service).

## Class `PushOutcome`

What happened to one ledger issue during a push.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `issue_id` | `str` |  |  |
| `group` | `str` |  |  |
| `outcome` | `Literal['created', 'linked-existing', 'finished', 'would-create', 'would-finish', 'skipped', 'error']` |  |  |
| `jira_key` | `str \| None` | `None` |  |
| `detail` | `str` | `''` |  |

## Class `PushReport`

The result of one ``ledger jira push``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `project` | `str` |  |  |
| `dry_run` | `bool` |  |  |
| `epics` | `dict[str, str]` |  |  |
| `epics_to_create` | `list[str]` |  |  |
| `outcomes` | `list[PushOutcome]` |  |  |

## Class `SyncAction`

What one push would do with one ledger issue.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `issue_id` | `str` |  |  |
| `group` | `str` |  |  |
| `action` | `Literal['create', 'finish', 'none']` |  |  |
| `status` | `str` |  |  |
| `jira_key` | `str \| None` | `None` |  |
| `parent_key` | `str \| None` | `None` |  |

## Attribute `UNASSIGNED_GROUP`

Type: `Final[str]`

## Function `build_writer`

Import ``JiraToolkit`` lazily and build the writer for ``settings.project``.

`build_writer(settings: JiraSyncSettings) -> JiraWriter`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `settings` | `JiraSyncSettings` |  |  |

Returns: `JiraWriter`

Raises:

- `JiraSyncUnavailable` — ai-parrot-tools or the ``jira`` package is missing, the JIRA_* credentials
are missing or rejected, or the Jira client cannot be built. The message names the cause.

## Function `group_label`

Return ``<prefix>-feature-<FEAT-ID>``, or ``<prefix>-unassigned`` for the unassigned group.

`group_label(prefix: str, group: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prefix` | `str` |  |  |
| `group` | `str` |  |  |

Returns: `str`

## Function `issue_label`

Return ``<prefix>-issue-<12 hex>`` (the ``issue:`` prefix stripped).

`issue_label(prefix: str, issue_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prefix` | `str` |  |  |
| `issue_id` | `str` |  |  |

Returns: `str`

## Attribute `logger`

## Function `plan_sync`

Decide, without any I/O, what a push would do with each issue row.

`plan_sync(rows: Sequence[Mapping[str, Any]], *, features: Collection[str] = (), issue_ids: Collection[str] = (), close_only: bool = False) -> list[SyncAction]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rows` | `Sequence[Mapping[str, Any]]` |  | Issue rows as returned by ``LedgerService.list_issues`` (any status). |
| `features` | `Collection[str]` | `()` | Keep only these groups (``FEAT-<NNN>`` or ``"unassigned"``); empty keeps all. |
| `issue_ids` | `Collection[str]` | `()` | Keep only these canonical issue ids; empty keeps all. |
| `close_only` | `bool` | `False` | Never plan a ``create``. |

Returns: `list[SyncAction]` — One action per kept row, in input order: ``create`` for an open/claimed row with no ``jira`` link, ``finish`` for a closed/superseded row that is linked and not ``done``, else ``none``.

## Function `push`

Create missing Epics/Tasks and finish the Tasks of closed issues; never raises for a Jira or ledger error.

`push(service: LedgerService, writer: JiraWriter | None, settings: JiraSyncSettings, *, features: Collection[str] = (), issue_ids: Collection[str] = (), close_only: bool = False, dry_run: bool = False, actor: str = 'agent:ledger-jira') -> PushReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `LedgerService` |  | The ledger to read issues from and record links in. |
| `writer` | `JiraWriter \| None` |  | The Jira writer; may be ``None`` only when ``dry_run`` is true. |
| `settings` | `JiraSyncSettings` |  | The ``jira`` block of ``sdd/config.json``. |
| `features` | `Collection[str]` | `()` | Limit the run to these groups. |
| `issue_ids` | `Collection[str]` | `()` | Limit the run to these canonical issue ids. |
| `close_only` | `bool` | `False` | Only finish Tasks; create nothing. |
| `dry_run` | `bool` | `False` | Report ``would-create`` / ``would-finish`` and call neither Jira nor the ledger writer. |
| `actor` | `str` | `'agent:ledger-jira'` | Ledger actor recorded on the link events. |

Returns: `PushReport` — The per-issue report. Issues that need no action are not listed.
