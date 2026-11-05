# parrot.autonomous.transport.filesystem.inbox

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-server/src/parrot/autonomous/transport/filesystem/inbox.py)

InboxManager — point-to-point message delivery via filesystem.

## Alias `FilesystemTransportConfig`

Re-exported from [`parrot.autonomous.transport.filesystem.config.FilesystemTransportConfig`](API-Reference-parrot.autonomous.transport.filesystem.config).

## Class `InboxManager`

Point-to-point message delivery between agents using the filesystem.

Messages are delivered atomically via write-then-rename. Processing
uses exactly-once semantics by moving messages to ``.processed/``
before yielding them. Optional watchdog/inotify integration provides
sub-50ms notification latency with automatic fallback to polling.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `inbox_dir` | `Path` |  | Path to the inbox root directory. |
| `agent_id` | `str` |  | The agent ID whose inbox this manager owns. |
| `config` | `FilesystemTransportConfig` |  | Transport configuration. |

### Method `InboxManager.setup`

Create inbox directories for this agent.

`setup() -> None`

### Method `InboxManager.deliver`

Deliver a message to an agent's inbox atomically.

Uses write-then-rename for POSIX atomicity: the message is first
written to a temporary file, then renamed to its final path.

`deliver(from_agent: str, from_name: str, to_agent: str, content: str, msg_type: str = 'message', payload: Optional[Dict[str, Any]] = None, reply_to: Optional[str] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `from_agent` | `str` |  | Sender agent ID. |
| `from_name` | `str` |  | Sender human-readable name. |
| `to_agent` | `str` |  | Recipient agent ID. |
| `content` | `str` |  | Message content. |
| `msg_type` | `str` | `'message'` | Message type (e.g. "message", "command"). |
| `payload` | `Optional[Dict[str, Any]]` | `None` | Optional structured payload. |
| `reply_to` | `Optional[str]` | `None` | Optional message ID this replies to. |

Returns: `str` — The generated message ID.

### Method `InboxManager.poll`

Poll the inbox for new messages.

Yields messages in chronological order (by mtime). Each message
is moved to ``.processed/`` (or deleted if ``keep_processed`` is
False) before being yielded, ensuring exactly-once delivery.

If watchdog/inotify is enabled, waits for filesystem events
instead of sleeping between polls.

`poll() -> AsyncGenerator[Dict[str, Any], None]`

Returns: `AsyncGenerator[Dict[str, Any], None]`

### Method `InboxManager.stop_watcher`

Stop the watchdog observer if running.

`stop_watcher() -> None`

## Attribute `logger`
