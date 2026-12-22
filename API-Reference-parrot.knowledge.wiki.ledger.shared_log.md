# parrot.knowledge.wiki.ledger.shared_log

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/ledger/shared_log.py)

Shared ledger event log: append-only export/import between a machine's log and git (FEAT-694).

## Attribute `ARCHIVE_FILENAME_FMT`

Type: `str`

## Attribute `ARCHIVE_REL_DIR`

Type: `Path`

## Alias `CODER_SUSPENSION_CATEGORY`

Re-exported from [`parrot.knowledge.wiki.ledger.coder_suspensions.CODER_SUSPENSION_CATEGORY`](API-Reference-parrot.knowledge.wiki.ledger.coder_suspensions).

## Class `ClaimConflict`

An imported ``issue.claimed`` that lost to a different local claimant.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `issue_id` | `str` |  |  |
| `local_claimed_by` | `str` |  |  |
| `foreign_claimed_by` | `str` |  |  |
| `foreign_event_id` | `str` |  |  |

## Attribute `LOCAL_ONLY_INSIGHT_CATEGORIES`

Type: `frozenset[str]`

## Alias `LedgerEvent`

Re-exported from [`parrot.knowledge.wiki.ledger.events.LedgerEvent`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `LedgerLog`

Re-exported from [`parrot.knowledge.wiki.ledger.log.LedgerLog`](API-Reference-parrot.knowledge.wiki.ledger.log).

## Attribute `MARKER_FILENAME`

Type: `str`

## Attribute `ROTATION_DAYS_DEFAULT`

Type: `int`

## Attribute `SHARED_LOG_REL_PATH`

Type: `Path`

## Attribute `SUPERSEDING_CLAIM_KINDS`

Type: `frozenset[str]`

## Class `SharedLogExportReport`

Result of appending local events to the committed shared log.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `dest` | `Path` |  |  |
| `created` | `bool` |  |  |
| `added` | `int` |  |  |
| `skipped_local_only` | `int` |  |  |
| `total_committed` | `int` |  |  |

## Class `SharedLogImportReport`

Result of importing committed shared events into a local log.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `files` | `list[Path]` |  |  |
| `fast_path` | `bool` |  |  |
| `added` | `int` |  |  |
| `skipped_known` | `int` |  |  |
| `skipped_unparseable` | `int` |  |  |
| `synced_events` | `int` |  |  |
| `index_busy` | `bool` |  |  |
| `claim_conflicts` | `list[ClaimConflict]` |  |  |

## Class `SharedLogRotateReport`

Result of rotating the committed shared event log.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `current` | `Path` |  |  |
| `moved` | `int` |  |  |
| `kept` | `int` |  |  |
| `archives_touched` | `list[Path]` |  |  |
| `cutoff` | `str` |  |  |

## Attribute `TERMINAL_ISSUE_STATUSES`

Type: `frozenset[str]`

## Function `digest_files`

Return a SHA-256 digest of ordered stable paths and file content digests.

`digest_files(files: list[Path], repo_root: Path | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `files` | `list[Path]` |  |  |
| `repo_root` | `Path \| None` | `None` |  |

Returns: `str`

## Function `export_events`

Append unknown, shareable local events to the committed log in local order.

`export_events(local: LedgerLog, repo_root: Path) -> SharedLogExportReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `local` | `LedgerLog` |  |  |
| `repo_root` | `Path` |  |  |

Returns: `SharedLogExportReport`

## Function `import_events`

Append committed unknown events to a local log, archives before the current log.

The returned claim list contains only live claims (:func:`live_claims`) — a claim
superseded within the same batch is never reported as a conflict.

`import_events(local: LedgerLog, repo_root: Path, marker: Path, *, force: bool = False) -> tuple[SharedLogImportReport, list[LedgerEvent]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `local` | `LedgerLog` |  |  |
| `repo_root` | `Path` |  |  |
| `marker` | `Path` |  |  |
| `force` | `bool` | `False` |  |

Returns: `tuple[SharedLogImportReport, list[LedgerEvent]]`

## Function `is_shareable`

Return whether an event belongs in the cross-machine shared log.

`is_shareable(event: LedgerEvent) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `LedgerEvent` |  |  |

Returns: `bool`

## Function `live_claims`

Return the ``issue.claimed`` events that still stand within ``events``.

Walks ``events`` in order, keeping at most one claim per subject — the most
recent one — and dropping a subject entirely when a kind in
:data:`SUPERSEDING_CLAIM_KINDS` for it follows its last claim. Pure: no I/O
and the input is never mutated.

This is the ONLY definition of a live claim. Both the import path
(:func:`import_events`) and the audit path
(:meth:`~parrot.knowledge.wiki.ledger.service.LedgerService._shared_log_audit`)
route through it so they can never disagree about what counts as a conflict.

`live_claims(events: Sequence[LedgerEvent]) -> list[LedgerEvent]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `events` | `Sequence[LedgerEvent]` |  | Ledger events in log order (archives before the current log). |

Returns: `list[LedgerEvent]` — The surviving ``issue.claimed`` events, in the order their claim events appeared in ``events``.

## Attribute `logger`

## Function `read_raw_events`

Return parseable raw event lines in file order, skipping malformed lines.

`read_raw_events(path: Path) -> list[tuple[str, LedgerEvent]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  |  |

Returns: `list[tuple[str, LedgerEvent]]`

## Function `read_shared_event_ids`

Return event IDs from every parseable shared-log line.

`read_shared_event_ids(files: list[Path]) -> set[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `files` | `list[Path]` |  |  |

Returns: `set[str]`

## Function `rotate_events`

Move old terminal lines of the committed log into monthly archive files (deterministic).

`rotate_events(repo_root: Path, *, older_than_days: int = ROTATION_DAYS_DEFAULT, now: datetime | None = None) -> SharedLogRotateReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repo_root` | `Path` |  |  |
| `older_than_days` | `int` | `ROTATION_DAYS_DEFAULT` |  |
| `now` | `datetime \| None` | `None` |  |

Returns: `SharedLogRotateReport`

## Function `shared_log_files`

Return existing archive files followed by the current shared log.

`shared_log_files(repo_root: Path) -> list[Path]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repo_root` | `Path` |  |  |

Returns: `list[Path]`
