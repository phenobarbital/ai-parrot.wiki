# parrot.autonomous.transport.filesystem.feed

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/autonomous/transport/filesystem/feed.py)

ActivityFeed — global append-only JSONL event log.

## Class `ActivityFeed`

Global append-only JSONL event log for the FilesystemTransport.

Every system event (agent join/leave, message delivery, broadcast,
reservation) is recorded as a single JSON line. The feed auto-rotates
when it exceeds ``feed_retention`` lines, keeping only the most recent
entries.

All writes are serialized via an ``asyncio.Lock`` to prevent
interleaved output from concurrent coroutines.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `feed_path` | `Path` |  | Path to the JSONL feed file. |
| `config` | `FilesystemTransportConfig` |  | Transport configuration. |

### Method `ActivityFeed.emit`

Append an event to the activity feed.

`emit(event: str, data: Dict[str, Any] | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `str` |  | Event type string (e.g. "agent_joined", "message_sent"). |
| `data` | `Dict[str, Any] \| None` | `None` | Optional dict of event-specific data merged into the entry. |

### Method `ActivityFeed.tail`

Read the last *n* events from the feed.

`tail(n: int = 50) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `n` | `int` | `50` | Maximum number of events to return. |

Returns: `List[Dict[str, Any]]` — List of event dicts, oldest first. Empty list if the feed file does not exist.

## Alias `FilesystemTransportConfig`

Re-exported from [`parrot.autonomous.transport.filesystem.config.FilesystemTransportConfig`](API-Reference-parrot.autonomous.transport.filesystem.config).

## Attribute `logger`
