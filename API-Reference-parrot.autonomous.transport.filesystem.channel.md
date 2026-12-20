# parrot.autonomous.transport.filesystem.channel

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-server/src/parrot/autonomous/transport/filesystem/channel.py)

ChannelManager — broadcast channels via JSONL files.

## Class `ChannelManager`

Broadcast channels using JSONL append-only files.

Each channel is a separate ``.jsonl`` file in the channels directory.
Agents publish messages (append) and poll from a caller-managed offset.
No subscription state is maintained server-side.

All writes are serialized via an ``asyncio.Lock`` to prevent
interleaved output from concurrent coroutines.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channels_dir` | `Path` |  | Path to the channels directory. |
| `config` | `FilesystemTransportConfig` |  | Transport configuration. |

### Method `ChannelManager.publish`

Publish a message to a broadcast channel.

Appends a single JSON line to the channel's JSONL file.

`publish(channel: str, from_agent: str, from_name: str, content: str, payload: Optional[Dict[str, Any]] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  | Channel name. |
| `from_agent` | `str` |  | Sender agent ID. |
| `from_name` | `str` |  | Sender human-readable name. |
| `content` | `str` |  | Message content. |
| `payload` | `Optional[Dict[str, Any]]` | `None` | Optional structured payload. |

### Method `ChannelManager.poll`

Poll messages from a channel starting at a given offset.

Yields messages from line ``since_offset`` onwards. The offset
is 0-based (line number in the JSONL file). Callers track the
offset themselves.

`poll(channel: str, since_offset: int = 0) -> AsyncGenerator[Dict[str, Any], None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  | Channel name. |
| `since_offset` | `int` | `0` | 0-based line number to start reading from. |

Returns: `AsyncGenerator[Dict[str, Any], None]`

### Method `ChannelManager.list_channels`

List available channel names.

`list_channels() -> List[str]`

Returns: `List[str]` — Sorted list of channel names (without ``.jsonl`` extension).

## Alias `FilesystemTransportConfig`

Re-exported from [`parrot.autonomous.transport.filesystem.config.FilesystemTransportConfig`](API-Reference-parrot.autonomous.transport.filesystem.config).

## Attribute `logger`
