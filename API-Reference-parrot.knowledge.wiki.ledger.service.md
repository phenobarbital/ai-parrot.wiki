# parrot.knowledge.wiki.ledger.service

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/ledger/service.py)

LedgerService — application facade for the SDD work ledger (spec §3 Module 6).

Coordinates :class:`~parrot.knowledge.wiki.ledger.log.LedgerLog`,
:class:`~parrot.knowledge.wiki.ledger.index.LedgerIndex`, and
:class:`~parrot.knowledge.wiki.ledger.store.LedgerStore` behind the single API
surface SDD commands, MCP tools, and CLI subcommands (Modules 8/9/12) call
into. Never issues SQLite connections or transactions of its own — reads go
through ``LedgerStore._read()`` (the same protected-but-in-package pattern
``LedgerIndex`` uses internally), writes go through ``LedgerIndex``/``LedgerLog``.

## Alias `IssueKind`

Re-exported from [`parrot.knowledge.wiki.ledger.events.IssueKind`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `IssueLinkedPayload`

Re-exported from [`parrot.knowledge.wiki.ledger.events.IssueLinkedPayload`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `IssueOpenedPayload`

Re-exported from [`parrot.knowledge.wiki.ledger.events.IssueOpenedPayload`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `IssueSeverity`

Re-exported from [`parrot.knowledge.wiki.ledger.events.IssueSeverity`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `LedgerCursorInvalid`

Re-exported from [`parrot.knowledge.wiki.ledger.store.LedgerCursorInvalid`](API-Reference-parrot.knowledge.wiki.ledger.store).

## Alias `LedgerEvent`

Re-exported from [`parrot.knowledge.wiki.ledger.events.LedgerEvent`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `LedgerIndex`

Re-exported from [`parrot.knowledge.wiki.ledger.index.LedgerIndex`](API-Reference-parrot.knowledge.wiki.ledger.index).

## Alias `LedgerLog`

Re-exported from [`parrot.knowledge.wiki.ledger.log.LedgerLog`](API-Reference-parrot.knowledge.wiki.ledger.log).

## Class `LedgerService`

High-level, application-facing service coordinating the SDD work ledger.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `index` | `LedgerIndex` |  | Materialized query view over the event log. |
| `store` | `LedgerStore` |  | Ledger's ``SQLiteWikiStore`` specialisation. |
| `log` | `LedgerLog` |  | Append-only event log. |
| `shared_root` | `Path` |  | Main checkout root this ledger is shared across. |

### Method `LedgerService.from_root`

Initialize a service pointing at ``find_shared_root(root)``.

Opens ``LedgerStore(<shared>/.parrot/ledger/ledger.db,
sqlite_policy=sqlite_policy_from_config(config))`` using the shared
root's ``WikiProjectConfig`` (spec §3 Module 2 §2.1) — no
ledger-specific SQLite settings are ever introduced here.

`from_root(root: Path | None = None) -> 'LedgerService'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path \| None` | `None` | Starting directory to resolve the shared root from (defaults to CWD); works from inside a linked worktree. |

Returns: `'LedgerService'` — A ready-to-use ``LedgerService``.

### Method `LedgerService.from_dir`

Open (creating if needed) a ledger at an explicit directory — no git root required (FEAT-569).

Used by ``wikitoolkit serve``: the server host has no checkout, so the
ledger location is configuration, not discovery. ``shared_root`` is
derived as ``ledger_dir.parent.parent`` (mirroring ``<root>/.parrot/ledger``);
:meth:`merge_blockers` therefore finds no per-spec index there and
returns ``[]`` — the merge gate keeps running on the shared checkout.

`from_dir(ledger_dir: Path, *, sqlite_policy: SQLitePragmaPolicy | None = None) -> 'LedgerService'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ledger_dir` | `Path` |  | Directory holding ``ledger.db`` and ``events.jsonl``. |
| `sqlite_policy` | `SQLitePragmaPolicy \| None` | `None` | Connection policy for the ledger's SQLite plane. |

Returns: `'LedgerService'` — A ready-to-use ``LedgerService``.

### Method `LedgerService.open_issue`

Record a new issue in the log and (best-effort) the index.

Per Module 2 §2.2, the event is appended BEFORE the index write is
attempted: a busy index is a soft success — the issue is durable and
will be materialized by the next ``sync()``.

`open_issue(title: str, body: str, kind: IssueKind = 'bug', severity: str = 'minor', discovered_from: str = '', about: list[str] | None = None, actor: str = 'agent:sdd') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `str` |  |  |
| `body` | `str` |  |  |
| `kind` | `IssueKind` | `'bug'` |  |
| `severity` | `str` | `'minor'` |  |
| `discovered_from` | `str` | `''` |  |
| `about` | `list[str] \| None` | `None` |  |
| `actor` | `str` | `'agent:sdd'` |  |

Returns: `str` — The deterministic ``issue:<hash>`` id.

### Method `LedgerService.ready_work`

Return unclaimed, open issues sorted by ``(SEVERITY_ORDER, issue_id)``.

The filter predicate is unchanged; only the ordering is new (FEAT-572 S6).
``ledger ready``, ``/sdd-next`` and the MCP ``ledger_ready`` tool inherit it.

`ready_work(kind: IssueKind | None = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `IssueKind \| None` | `None` |  |

Returns: `list[dict[str, Any]]`

### Method `LedgerService.active_issues`

Return every ``open`` or ``claimed`` issue (used for dedupe by lint routing).

`active_issues() -> list[dict[str, Any]]`

Returns: `list[dict[str, Any]]`

### Method `LedgerService.list_issues`

Return filtered issue rows with group and source feature identifiers.

`list_issues(statuses: Sequence[str] = ('open', 'claimed'), *, kind: IssueKind | None = None, severity: IssueSeverity | None = None, about_prefix: str | None = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `statuses` | `Sequence[str]` | `('open', 'claimed')` | Issue statuses to include (default open and claimed). |
| `kind` | `IssueKind \| None` | `None` | Restrict to one issue kind when given. |
| `severity` | `IssueSeverity \| None` | `None` | Restrict to one severity when given. |
| `about_prefix` | `str \| None` | `None` | Keep issues having any ``about`` entry starting with this prefix. |

Returns: `list[dict[str, Any]]` — Public issue dicts with listing-only metadata, sorted by ``(SEVERITY_ORDER, issue_id)``.

### Method `LedgerService.get_issue`

Return one issue's public dict plus its ``body``; ``None`` when unknown.

`get_issue(issue_id: str) -> dict[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issue_id` | `str` |  | Issue id, with or without the ``issue:`` prefix. |

Returns: `dict[str, Any] | None` — func:`_issue_dict` shape with an added ``"body"`` key, or ``None``.

### Method `LedgerService.issue_history`

Return the events whose ``subject`` is this issue, in log order.

`issue_history(issue_id: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issue_id` | `str` |  | Issue id, with or without the ``issue:`` prefix. |

Returns: `list[dict[str, Any]]` — ``{"event_id", "kind", "actor", "ts", "payload"}`` dicts; ``[]`` for an unknown id.

### Method `LedgerService.claim`

Import the committed shared log first (FEAT-694 G8), then :meth:`LedgerIndex.claim_issue`.

`claim(issue_id: str, actor: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issue_id` | `str` |  |  |
| `actor` | `str` |  |  |

Returns: `bool`

### Method `LedgerService.acknowledge`

Record ``issue.acknowledged``. Rejects non-human actors.

`acknowledge(issue_id: str, reason: str, actor: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issue_id` | `str` |  |  |
| `reason` | `str` |  |  |
| `actor` | `str` |  |  |

Returns: `bool` — ``False`` without appending anything when ``actor`` does not start with ``"human:"`` — acknowledging a critical is a human decision (Module 8).

### Method `LedgerService.close_issue`

Delegate to :meth:`LedgerIndex.close_issue` (atomic transaction; claimant-only unless ``force``).

`close_issue(issue_id: str, reason: str, actor: str, resolved_by: str | None = None, force: bool = False) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issue_id` | `str` |  |  |
| `reason` | `str` |  |  |
| `actor` | `str` |  |  |
| `resolved_by` | `str \| None` | `None` |  |
| `force` | `bool` | `False` |  |

Returns: `bool`

### Method `LedgerService.unclaim`

Delegate to :meth:`LedgerIndex.unclaim_issue` (atomic transaction; claimant-only unless ``force``).

`unclaim(issue_id: str, reason: str, actor: str, force: bool = False) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issue_id` | `str` |  |  |
| `reason` | `str` |  |  |
| `actor` | `str` |  |  |
| `force` | `bool` | `False` |  |

Returns: `bool`

### Method `LedgerService.link_issue`

Record ``issue.linked`` for an existing issue (FEAT-986).

`link_issue(issue_id: str, link: IssueLinkedPayload, actor: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issue_id` | `str` |  | Canonical issue id, e.g. ``issue:3f8a1c9e0b12``. |
| `link` | `IssueLinkedPayload` |  | The external-tracker link to record. |
| `actor` | `str` |  | Actor writing the link, e.g. ``agent:ledger-jira``. |

Returns: `bool` — ``True`` when the event was appended; ``False``, appending nothing, when the issue does not exist.

### Method `LedgerService.get_context`

Return a token-budgeted rendering of open issues touching ``file_paths``.

`get_context(file_paths: list[str], max_tokens: int = 3000) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `file_paths` | `list[str]` |  | Symbol/file ids or plain paths to scope the search to. |
| `max_tokens` | `int` | `3000` | Soft budget; lines are appended while under budget. |

Returns: `str` — A newline-joined, human-readable context block (empty string when nothing matches).

### Method `LedgerService.merge_blockers`

Return open/claimed, unacknowledged, critical issues discovered by ``feature_id``.

Scopes to ``spec:<feature_id>``, ``task:<TASK-NNN>``, and
``review:<TASK-NNN>`` for every task owned by ``feature_id``'s
per-spec index — critical issues discovered by OTHER features never
block this feature's merge.

`merge_blockers(feature_id: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `feature_id` | `str` |  | e.g. ``"FEAT-566"``. |

Returns: `list[dict[str, Any]]` — Matching issue dicts (empty when the feature's index cannot be found, or nothing blocks it).

### Method `LedgerService.feature_index_status`

Map each ``FEAT-<NNN>`` to its per-spec index ``completed_at`` (``None`` = still open).

A feature with no index file is ABSENT from the result — the caller distinguishes
"open" (present, ``None``) from "unknown" (absent). Scans the directory once.

`feature_index_status(feature_ids: Collection[str]) -> dict[str, str | None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `feature_ids` | `Collection[str]` |  |  |

Returns: `dict[str, str | None]`

### Method `LedgerService.export_snapshot`

Write ``sdd/ledger/issues.jsonl`` deterministically, reconciling against ``dest``.

One JSON object per issue with status ``open``, ``claimed``, or closed/superseded but
not yet compacted — keys sorted, rows sorted by ``issue_id``, no volatile fields, so
regenerating from the same ledger state and the same ``dest`` is byte-identical.
Insights are excluded.

Local state is authoritative for every issue this ledger has recorded. With
``reconcile=True`` (default) every row already in ``dest`` whose ``issue_id`` is
unknown to this ledger is carried forward unchanged, so an export from a machine whose
event log is behind never drops another machine's issues (FEAT-671).
``reconcile=False`` rebuilds the snapshot from the local view only — destructive,
explicit opt-in.

`export_snapshot(dest: Path, *, reconcile: bool = True) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dest` | `Path` |  | Destination path (created, with parents, if missing). |
| `reconcile` | `bool` | `True` | Carry forward rows for issues unknown to this ledger. |

Returns: `bool` — ``True`` if the written content differs from what was already on disk (or the file did not exist yet).

### Method `LedgerService.export_shared_log`

Append this machine's shareable events to the committed shared log.

`export_shared_log(repo_root: Path | None = None) -> 'SharedLogExportReport'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repo_root` | `Path \| None` | `None` | Checkout containing the shared ``sdd/ledger`` directory. |

Returns: `'SharedLogExportReport'` — The append-only export report.

### Method `LedgerService.import_shared_log`

Append unknown committed events, incrementally sync, and report claim conflicts.

`import_shared_log(repo_root: Path | None = None, *, force: bool = False) -> 'SharedLogImportReport'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repo_root` | `Path \| None` | `None` | Checkout containing the shared ``sdd/ledger`` directory. |
| `force` | `bool` | `False` | Whether to bypass the digest-marker fast path. |

Returns: `'SharedLogImportReport'` — Import details, including a soft index-busy result when applicable.

### Method `LedgerService.rotate_shared_log`

Rotate the committed log (``/sdd-done`` 9.1 only). Never touches the local log or index.

`rotate_shared_log(repo_root: Path | None = None, *, older_than_days: int = 30, now: datetime | None = None) -> SharedLogRotateReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repo_root` | `Path \| None` | `None` |  |
| `older_than_days` | `int` | `30` |  |
| `now` | `datetime \| None` | `None` |  |

Returns: `SharedLogRotateReport`

### Method `LedgerService.compact`

Delegate to :meth:`LedgerIndex.compact`.

`compact(older_than_days: int = 30) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `older_than_days` | `int` | `30` |  |

Returns: `int`

### Method `LedgerService.audit`

Return log size, per-kind event counts, cursor state and lag, broken edges, and SQLite settings.

An invalid persisted cursor (partial, non-integer, negative, or an empty event id) is reported,
never raised: ``cursor_valid`` is ``False``, ``cursor_error`` carries the reason, and every event
counts as lag because the next locked sync rebuilds the index from the log. Real database errors
still propagate.

`audit() -> dict[str, Any]`

Returns: `dict[str, Any]`

## Alias `LedgerStore`

Re-exported from [`parrot.knowledge.wiki.ledger.store.LedgerStore`](API-Reference-parrot.knowledge.wiki.ledger.store).

## Alias `SEVERITY_ORDER`

Re-exported from [`parrot.knowledge.wiki.ledger.events.SEVERITY_ORDER`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `SQLitePragmaPolicy`

Re-exported from [`parrot.knowledge.wiki.store.SQLitePragmaPolicy`](API-Reference-parrot.knowledge.wiki.store).

## Alias `SharedLogExportReport`

Re-exported from [`parrot.knowledge.wiki.ledger.shared_log.SharedLogExportReport`](API-Reference-parrot.knowledge.wiki.ledger.shared_log).

## Alias `SharedLogImportReport`

Re-exported from [`parrot.knowledge.wiki.ledger.shared_log.SharedLogImportReport`](API-Reference-parrot.knowledge.wiki.ledger.shared_log).

## Alias `SharedLogRotateReport`

Re-exported from [`parrot.knowledge.wiki.ledger.shared_log.SharedLogRotateReport`](API-Reference-parrot.knowledge.wiki.ledger.shared_log).

## Alias `WikiStoreBusy`

Re-exported from [`parrot.knowledge.wiki.store.WikiStoreBusy`](API-Reference-parrot.knowledge.wiki.store).

## Alias `append_durably`

Re-exported from [`parrot.knowledge.wiki.ledger.log.append_durably`](API-Reference-parrot.knowledge.wiki.ledger.log).

## Alias `compute_issue_id`

Re-exported from [`parrot.knowledge.wiki.ledger.events.compute_issue_id`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `enrich_issue_listing`

Re-exported from [`parrot.knowledge.wiki.ledger.listing.enrich_issue_listing`](API-Reference-parrot.knowledge.wiki.ledger.listing).

## Alias `estimate_tokens`

Re-exported from [`parrot.knowledge.wiki.store.estimate_tokens`](API-Reference-parrot.knowledge.wiki.store).

## Alias `find_shared_root`

Re-exported from [`parrot.knowledge.wiki.project.find_shared_root`](API-Reference-parrot.knowledge.wiki.project).

## Alias `load_effective_config`

Re-exported from [`parrot.knowledge.wiki.project.load_effective_config`](API-Reference-parrot.knowledge.wiki.project).

## Attribute `logger`

## Function `normalize_issue_id`

Return ``raw`` prefixed with ``issue:`` unless it already is; strips whitespace.

`normalize_issue_id(raw: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw` | `str` |  | An issue id as typed by a user or agent (``a9514c9232ad`` or ``issue:a9514c9232ad``). |

Returns: `str` — The canonical ``issue:<hex>`` id.

## Alias `sqlite_policy_from_config`

Re-exported from [`parrot.knowledge.wiki.project.sqlite_policy_from_config`](API-Reference-parrot.knowledge.wiki.project).
