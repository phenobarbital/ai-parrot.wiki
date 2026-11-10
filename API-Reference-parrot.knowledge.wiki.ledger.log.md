# parrot.knowledge.wiki.ledger.log

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/ledger/log.py)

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

### Method `LedgerLog.iter_events`

Stream events from the log starting at a given byte offset.

`iter_events(from_offset: int = 0) -> Iterator[tuple[LedgerEvent, int]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `from_offset` | `int` | `0` | Byte offset to start reading from. |

Returns: `Iterator[tuple[LedgerEvent, int]]`

## Attribute `logger`
