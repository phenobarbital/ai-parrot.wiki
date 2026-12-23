# parrot.knowledge.wiki.ledger.integration

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/ledger/integration.py)

Canonical integration of sealed ledger batches into origin/dev (FEAT-758 Module 2).

## Attribute `ALLOWLIST`

Type: `tuple[str, ...]`

## Alias `ARCHIVE_REL_DIR`

Re-exported from [`parrot.knowledge.wiki.ledger.shared_log.ARCHIVE_REL_DIR`](API-Reference-parrot.knowledge.wiki.ledger.shared_log).

## Class `GitResult`

The decoded result of one bounded git subprocess.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `returncode` | `int` |  |  |
| `stdout` | `str` |  |  |
| `stderr` | `str` |  |  |

## Class `IntegrationError`

The local repository cannot safely perform a ledger delivery.

## Alias `LedgerBatch`

Re-exported from [`parrot.knowledge.wiki.ledger.outbox.LedgerBatch`](API-Reference-parrot.knowledge.wiki.ledger.outbox).

## Alias `LedgerDeliveryConflict`

Re-exported from [`parrot.knowledge.wiki.ledger.outbox.LedgerDeliveryConflict`](API-Reference-parrot.knowledge.wiki.ledger.outbox).

## Alias `LedgerDeliveryReport`

Re-exported from [`parrot.knowledge.wiki.ledger.outbox.LedgerDeliveryReport`](API-Reference-parrot.knowledge.wiki.ledger.outbox).

## Alias `LedgerEvent`

Re-exported from [`parrot.knowledge.wiki.ledger.events.LedgerEvent`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Class `LedgerIntegrator`

Deliver immutable batches to the configured ledger branch without touching active checkouts.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repo_root` | `Path` |  |  |
| `outbox` | `LedgerOutbox` |  |  |
| `remote` | `str` | `'origin'` |  |

### Method `LedgerIntegrator.remote_event_ids`

Fetch origin/dev and return every event id in its archives and current log.

`remote_event_ids() -> set[str]`

Returns: `set[str]`

### Method `LedgerIntegrator.integrate`

Recompute after rejected pushes; acknowledge only matching remote event content.

`integrate(batch: LedgerBatch, *, max_attempts: int = 3) -> LedgerDeliveryReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `batch` | `LedgerBatch` |  |  |
| `max_attempts` | `int` | `3` |  |

Returns: `LedgerDeliveryReport`

### Method `LedgerIntegrator.check_feature_diff`

List canonical ledger paths changed since merge-base with origin/dev; never edit them.

`check_feature_diff(feature_ref: str) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `feature_ref` | `str` |  |  |

Returns: `list[str]`

## Alias `LedgerOutbox`

Re-exported from [`parrot.knowledge.wiki.ledger.outbox.LedgerOutbox`](API-Reference-parrot.knowledge.wiki.ledger.outbox).

## Alias `LedgerService`

Re-exported from [`parrot.knowledge.wiki.ledger.service.LedgerService`](API-Reference-parrot.knowledge.wiki.ledger.service).

## Class `MergePlan`

Events to append to the destination log, in captured order.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `new_lines` | `list[bytes]` |  |  |
| `new_events` | `list[LedgerEvent]` |  |  |
| `duplicates` | `int` | `0` |  |
| `redundant_closes` | `list[str]` |  |  |
| `redundant_unclaims` | `list[str]` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `skipped_event_ids` | `list[str]` | Return every event deliberately set aside: redundant closes, then redundant unclaims. |

## Alias `SHARED_LOG_REL_PATH`

Re-exported from [`parrot.knowledge.wiki.ledger.shared_log.SHARED_LOG_REL_PATH`](API-Reference-parrot.knowledge.wiki.ledger.shared_log).

## Alias `StrictLedgerReadError`

Re-exported from [`parrot.knowledge.wiki.ledger.outbox.StrictLedgerReadError`](API-Reference-parrot.knowledge.wiki.ledger.outbox).

## Attribute `TERMINAL`

## Alias `WikiStoreBusy`

Re-exported from [`parrot.knowledge.wiki.store.WikiStoreBusy`](API-Reference-parrot.knowledge.wiki.store).

## Function `build_scratch_snapshot`

Replay ``merged`` raw lines in an isolated ledger and export ``dest``.

`build_scratch_snapshot(merged: Sequence[bytes], *, scratch_dir: Path, dest: Path) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `merged` | `Sequence[bytes]` |  |  |
| `scratch_dir` | `Path` |  |  |
| `dest` | `Path` |  |  |

Returns: `bool`

## Alias `canonical_json_dumps`

Re-exported from [`parrot.knowledge.wiki.ledger.events.canonical_json_dumps`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `dispatch`

Re-exported from [`parrot.sdd.jira_auto.dispatch`](API-Reference-parrot.sdd.jira_auto).

## Function `drop_redundant_closes`

Set aside ``issue.closed`` and ``issue.unclaimed`` events whose issue is already terminal.

The first close on the destination wins: closing a closed (or superseded)
issue changes no state, and appending it would let the reducer overwrite
the recorded resolution. Such events are listed in ``redundant_closes``
instead of being appended, so they never reach the conflict check. A
second close of the same issue within ``plan`` is redundant too.

An unclaim of a terminal issue is equally a no-op — the reducer ignores it —
and it is routine: a session working from a stale local ledger claims an
issue another session already closed, then releases it. Left in the plan it
is an ``unclaim-terminal`` conflict that blocks the whole batch, so it is
listed in ``redundant_unclaims`` instead. The matching claim is kept, as
before: it is not a conflict and the reducer ignores it too.

`drop_redundant_closes(remote: Sequence[LedgerEvent], plan: MergePlan) -> MergePlan`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `remote` | `Sequence[LedgerEvent]` |  | Events already on the destination log, in log order. |
| `plan` | `MergePlan` |  | The merge plan produced by :func:`merge_batch`. |

Returns: `MergePlan` — A new plan holding only the events to append, with the set-aside ids.

## Alias `enrich_issue_listing`

Re-exported from [`parrot.knowledge.wiki.ledger.listing.enrich_issue_listing`](API-Reference-parrot.knowledge.wiki.ledger.listing).

## Function `find_transition_conflicts`

Replay ``remote`` then check each ``new`` issue event against its preceding state.

`find_transition_conflicts(remote: Sequence[LedgerEvent], new: Sequence[LedgerEvent]) -> list[LedgerDeliveryConflict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `remote` | `Sequence[LedgerEvent]` |  |  |
| `new` | `Sequence[LedgerEvent]` |  |  |

Returns: `list[LedgerDeliveryConflict]`

## Alias `load_sdd_config`

Re-exported from [`parrot.sdd.config.load_sdd_config`](API-Reference-parrot.sdd.config).

## Attribute `logger`

## Function `merge_batch`

Return batch events absent from ``remote``; reject equal ids with different content.

`merge_batch(remote: Sequence[tuple[bytes, LedgerEvent]], batch: Sequence[tuple[bytes, LedgerEvent]]) -> MergePlan`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `remote` | `Sequence[tuple[bytes, LedgerEvent]]` |  |  |
| `batch` | `Sequence[tuple[bytes, LedgerEvent]]` |  |  |

Returns: `MergePlan`

## Function `read_logical_log`

Strictly read archives and current log in ``shared_log_files`` order.

`read_logical_log(repo_root: Path) -> list[tuple[bytes, LedgerEvent]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repo_root` | `Path` |  |  |

Returns: `list[tuple[bytes, LedgerEvent]]`

## Alias `read_strict_events`

Re-exported from [`parrot.knowledge.wiki.ledger.outbox.read_strict_events`](API-Reference-parrot.knowledge.wiki.ledger.outbox).

## Alias `shared_log_files`

Re-exported from [`parrot.knowledge.wiki.ledger.shared_log.shared_log_files`](API-Reference-parrot.knowledge.wiki.ledger.shared_log).

## Alias `worktree_root`

Re-exported from [`parrot.sdd.config.worktree_root`](API-Reference-parrot.sdd.config).
