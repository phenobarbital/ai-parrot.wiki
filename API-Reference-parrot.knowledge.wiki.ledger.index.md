# parrot.knowledge.wiki.ledger.index

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/ledger/index.py)

LedgerIndex — materialized query view over ``events.jsonl`` backed by ``LedgerStore``.

Reduces durable ledger events into ``WikiPageRecord`` rows and edges (spec §3
Module 5), persists a sync cursor so ``sync()`` resumes from the tail instead
of rescanning the whole log, and implements the one atomic writer-side
guarantee the ledger needs: "first claim in log order wins".

All SQLite transaction/busy-timeout handling is delegated to
:class:`~parrot.knowledge.wiki.ledger.store.LedgerStore` (FEAT-557 policy);
this module never issues ``BEGIN``/``COMMIT``/``ROLLBACK`` itself.

## Class `ClaimHeldByOther`

A close/unclaim was refused because another actor holds the issue's claim.

Raised by :meth:`LedgerIndex.close_issue` and :meth:`LedgerIndex.unclaim_issue`
when the issue is ``claimed`` by an actor other than the caller and ``force``
was not passed — so one session can no longer close or release an issue a
parallel session claimed (issue:5439a91953a4).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issue_id` | `str` |  |  |
| `claimed_by` | `str` |  |  |
| `actor` | `str` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `issue_id` |  | The issue whose claim is held. |
| `claimed_by` |  | The actor holding the claim. |
| `actor` |  | The actor whose close/unclaim was refused. |

## Alias `IssueAcknowledgedPayload`

Re-exported from [`parrot.knowledge.wiki.ledger.events.IssueAcknowledgedPayload`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `IssueClaimedPayload`

Re-exported from [`parrot.knowledge.wiki.ledger.events.IssueClaimedPayload`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `IssueClosedPayload`

Re-exported from [`parrot.knowledge.wiki.ledger.events.IssueClosedPayload`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `IssueLinkedPayload`

Re-exported from [`parrot.knowledge.wiki.ledger.events.IssueLinkedPayload`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `IssueOpenedPayload`

Re-exported from [`parrot.knowledge.wiki.ledger.events.IssueOpenedPayload`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `IssueUnclaimedPayload`

Re-exported from [`parrot.knowledge.wiki.ledger.events.IssueUnclaimedPayload`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `LedgerCursorInvalid`

Re-exported from [`parrot.knowledge.wiki.ledger.store.LedgerCursorInvalid`](API-Reference-parrot.knowledge.wiki.ledger.store).

## Alias `LedgerEvent`

Re-exported from [`parrot.knowledge.wiki.ledger.events.LedgerEvent`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Class `LedgerIndex`

Materialized query view over the event log backed by ``LedgerStore``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `'LedgerStore'` |  | ``LedgerStore`` instance opened against ``ledger.db``. |
| `log` | `LedgerLog` |  | ``LedgerLog`` instance opened against ``events.jsonl``. |

### Method `LedgerIndex.apply_event`

Apply one event's reduction rule inside an existing connection/transaction.

`apply_event(event: LedgerEvent, conn: 'aiosqlite.Connection') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `LedgerEvent` |  | Event to reduce. |
| `conn` | `'aiosqlite.Connection'` |  | Connection inside an open ``LedgerStore`` write transaction. |

### Method `LedgerIndex.sync`

Skip writer acquisition only for a validated standalone no-op.

`sync(conn: 'aiosqlite.Connection | None' = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `'aiosqlite.Connection \| None'` | `None` | An already-open write connection (reused by ``claim_issue``); when ``None``, a dedicated ``ledger.sync`` transaction is opened. |

Returns: `int` — Number of events applied.

### Method `LedgerIndex.rebuild`

Wipe pages/edges/ledger_state and replay the entire event log from offset 0.

`rebuild() -> int`

Returns: `int` — Number of events applied.

### Method `LedgerIndex.claim_issue`

Atomically claim an open issue.

Runs entirely under one ``store.ledger_transaction("ledger.claim")``:

1. ``sync(conn)`` — catch up with events other writers appended
   since our last read.
2. Check ``status == "open"`` — otherwise return ``False`` without
   appending anything (first claim in log order wins).
3. Append ``issue.claimed`` to the log.
4. Apply forward from where step 1 stopped, all the way to
   whatever is now the log tip, and advance the cursor to that —
   never to just this event's own reported offset (see note below)
   — then commit.

A ``WikiStoreBusy`` raised while acquiring the transaction propagates
unchanged and unwinds before step 3 — a busy claim appends nothing.

Step 4 deliberately does not trust ``LedgerLog.append()``'s own
returned offset as the new cursor position. That offset is computed
via a separate ``lseek`` then ``write``, which is not atomic across
processes — a concurrent writer's own append can land in between,
so this event's *reported* offset can be earlier than another
event's *actual* file position. Setting the cursor from a single
event's self-reported offset could then jump the cursor past that
concurrent event without ever applying it. Re-scanning forward from
step 1's stopping point to the tip instead means "the tip" is
whatever is physically in the file when we look, including any
such concurrent append — nothing is skipped.

`claim_issue(issue_id: str, claimed_by: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issue_id` | `str` |  | Issue to claim, e.g. ``issue:3f8a1c9e``. |
| `claimed_by` | `str` |  | Claimant identifier, e.g. ``task:TASK-3205``. |

Returns: `bool` — ``True`` if this call claimed the issue, ``False`` if it was already claimed or closed/superseded.

### Method `LedgerIndex.close_issue`

Atomically close an open or claimed issue.

Same atomic pattern as :meth:`claim_issue`: sync, check, append,
re-apply — all under one ``ledger_transaction``, so a busy sync
cannot leave the read stale. A ``claimed`` issue closes only for its
claimant unless ``force`` is set; the check runs inside the same
transaction, so it cannot race a concurrent claim.

`close_issue(issue_id: str, actor: str, reason: str, resolved_by: str | None = None, force: bool = False) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issue_id` | `str` |  | Issue to close, e.g. ``issue:3f8a1c9e``. |
| `actor` | `str` |  | Actor closing the issue, e.g. ``agent:sdd-fix``. |
| `reason` | `str` |  | Reason for closing. |
| `resolved_by` | `str \| None` | `None` | Evidence ref, e.g. ``commit:<sha>`` or ``task:TASK-<NNN>``. |
| `force` | `bool` | `False` | Close even when another actor holds the claim (deliberate hand-off, e.g. ``/sdd-done`` closing an issue a ``/sdd-fix`` session claimed). |

Returns: `bool` — ``True`` if this call closed the issue, ``False`` if it was missing, already closed, or superseded.

Raises:

- `ClaimHeldByOther` — The issue is claimed by another actor and ``force`` is false.

### Method `LedgerIndex.unclaim_issue`

Atomically unclaim a claimed issue, returning it to the ready pool.

Same atomic pattern as :meth:`claim_issue`/:meth:`close_issue`. Only the
claimant may release a claim unless ``force`` is set.

`unclaim_issue(issue_id: str, actor: str, reason: str, force: bool = False) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issue_id` | `str` |  | Issue to unclaim, e.g. ``issue:3f8a1c9e``. |
| `actor` | `str` |  | Actor releasing the claim. |
| `reason` | `str` |  | Reason for unclaiming. |
| `force` | `bool` | `False` | Release even when another actor holds the claim (e.g. a stale claim). |

Returns: `bool` — ``True`` if this call unclaimed the issue, ``False`` if it was not in ``claimed`` status.

Raises:

- `ClaimHeldByOther` — The issue is claimed by another actor and ``force`` is false.

### Method `LedgerIndex.compact`

Fold closed/superseded issues older than ``older_than_days`` into summary pages.

Never rewrites or truncates ``events.jsonl`` — compaction only
shrinks the materialized index's ``body`` payload for old, resolved
issues; the durable log remains the full source of truth.

`compact(older_than_days: int = 30) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `older_than_days` | `int` | `30` | Age threshold, compared against the issue page's ``updated_at``. |

Returns: `int` — Number of issue pages folded.

## Alias `LedgerLog`

Re-exported from [`parrot.knowledge.wiki.ledger.log.LedgerLog`](API-Reference-parrot.knowledge.wiki.ledger.log).

## Alias `LedgerStore`

Re-exported from [`parrot.knowledge.wiki.ledger.store.LedgerStore`](API-Reference-parrot.knowledge.wiki.ledger.store).

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Alias `append_durably`

Re-exported from [`parrot.knowledge.wiki.ledger.log.append_durably`](API-Reference-parrot.knowledge.wiki.ledger.log).

## Alias `emit_timing`

Re-exported from [`parrot.knowledge.wiki.timing.emit_timing`](API-Reference-parrot.knowledge.wiki.timing).

## Attribute `logger`

## Alias `timing_outcome`

Re-exported from [`parrot.knowledge.wiki.timing.timing_outcome`](API-Reference-parrot.knowledge.wiki.timing).
