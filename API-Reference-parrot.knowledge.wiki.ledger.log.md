# parrot.knowledge.wiki.ledger.log

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/ledger/log.py)

## Alias `LedgerEvent`

Re-exported from [`parrot.knowledge.wiki.ledger.events.LedgerEvent`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Class `LedgerLog`

Durable, append-only, single-line JSONL event log.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | Path to the events.jsonl file. |

### Method `LedgerLog.append`

Append a single event to the log atomically and durably.

The write itself is atomic and race-free across processes (a single
``os.write()`` under ``O_APPEND``, capped at 4 KiB — within the
kernel's atomic-append guarantee). The *reported* ``byte_offset``
is not: it is read via a separate ``lseek`` before the write, so a
concurrent process's own append can land in the gap between that
`lseek` and this `write`, making the returned offset earlier than
this line's true file position. Treat it as informational/
best-effort only — never as a precise cursor position under
concurrent writers. (``LedgerIndex.claim_issue`` deliberately does
not use it for exactly this reason; it re-derives the cursor by
scanning the log itself instead.)

The write is followed by ``os.fsync()`` before the fd is closed —
this is the "durable source of truth" plane (spec §2), so a caller
that already reported an event to a user/actor must survive not
just this process crashing, but the OS crashing or losing power
before the page cache would otherwise have flushed it.

`append(event: LedgerEvent) -> tuple[str, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `LedgerEvent` |  | The LedgerEvent to append. |

Returns: `tuple[str, int]` — A tuple of (event_id, byte_offset) — see the offset caveat above.

Raises:

- `ValueError` — If the serialized line exceeds 4 KiB (4096 bytes).

### Method `LedgerLog.append_line`

Append one already-serialized event line verbatim.

`append_line(line: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `line` | `str` |  | One JSON event line, with or without its trailing newline. |

Returns: `int` — The informational start byte offset of the append.

Raises:

- `ValueError` — If the encoded line exceeds 4 KiB (4096 bytes).

### Method `LedgerLog.probe_cursor`

Validate the exact cursor anchor and EOF with bounded read-only I/O.

The result is only an observation for ``LedgerIndex.sync``.  It never
grants ownership of the log: a caller must still re-read its cursor
before treating ``"current"`` as a no-op.

`probe_cursor(offset: int, last_event_id: str | None) -> Literal['current', 'replay', 'uncertain']`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `offset` | `int` |  | Byte offset of the last applied event's line. |
| `last_event_id` | `str \| None` |  | Identifier of the event at ``offset``, or ``None`` for an empty cursor. |

Returns: `Literal['current', 'replay', 'uncertain']` — ``"current"`` for a stable exact anchor at EOF, ``"replay"`` when a stable suffix exists, or ``"uncertain"`` when the cursor or file identity cannot be safely validated.

Raises:

- `OSError` — For real file I/O failures other than a missing log race.

### Method `LedgerLog.iter_events`

Stream events from the log starting at a given byte offset.

`iter_events(from_offset: int = 0) -> Iterator[tuple[LedgerEvent, int]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `from_offset` | `int` | `0` | Byte offset to start reading from. |

Returns: `Iterator[tuple[LedgerEvent, int]]`

## Function `append_durably`

Append ``event`` off-thread; drain a dispatched append and fsync before propagating cancellation.

:meth:`LedgerLog.append` is a blocking open/write/fsync sequence, so it runs in a worker thread, and
a thread cannot be cancelled. Without this guard a cancelled caller would see ``CancelledError``
while its line is still being written. Every ledger append made from async code goes through here
(FEAT-919): ``LedgerService.open_issue``/``acknowledge``, claim/close/unclaim via
``LedgerIndex._append_durably``, and the coder feedback, review and suspension stores.

`append_durably(log: LedgerLog, event: LedgerEvent) -> tuple[str, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `log` | `LedgerLog` |  | The ledger log to append to. |
| `event` | `LedgerEvent` |  | The event to durably append. |

Returns: `tuple[str, int]` — The event id and informational byte offset returned by :meth:`LedgerLog.append`.

Raises:

- `asyncio.CancelledError` — If the caller is cancelled after the append is dispatched. The append is
still drained before cancellation is re-raised; a failed drain is chained as its cause.

## Alias `emit_timing`

Re-exported from [`parrot.knowledge.wiki.timing.emit_timing`](API-Reference-parrot.knowledge.wiki.timing).

## Attribute `logger`

## Alias `timing_outcome`

Re-exported from [`parrot.knowledge.wiki.timing.timing_outcome`](API-Reference-parrot.knowledge.wiki.timing).
