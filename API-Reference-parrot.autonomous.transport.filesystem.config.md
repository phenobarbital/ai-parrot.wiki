# parrot.autonomous.transport.filesystem.config

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-server/src/parrot/autonomous/transport/filesystem/config.py)

Configuration model for FilesystemTransport.

## Class `FilesystemTransportConfig`

Pydantic v2 configuration for the FilesystemTransport.

All transport settings with sensible defaults. The ``root_dir`` is
automatically resolved to an absolute path via a field validator.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `root_dir` | `Path` | `Path('.parrot'` | Root directory for transport data (registry, inbox, feed, channels, reservations). |
| `presence_interval` | `float` | `10.0` | Heartbeat interval in seconds. |
| `stale_threshold` | `float` | `60.0` | Seconds before an agent is considered dead. |
| `scope_to_cwd` | `bool` | `False` | Only see agents with the same working directory. |
| `poll_interval` | `float` | `0.5` | Polling fallback interval in seconds. |
| `use_inotify` | `bool` | `True` | Use watchdog/inotify if available for sub-50ms latency. |
| `message_ttl` | `float` | `3600.0` | Message time-to-live in seconds (0 = no expiration). |
| `keep_processed` | `bool` | `True` | Move processed messages to .processed/ instead of deleting. |
| `feed_retention` | `int` | `500` | Maximum events in the activity feed before rotation. |
| `default_channels` | `List[str]` |  | Channels created automatically on transport start. |
| `reservation_timeout` | `float` | `300.0` | Reservation expiry in seconds. |
| `routes` | `Optional[List[Dict[str, Any]]]` | `None` | Optional routing rules for message dispatch. |

### Method `FilesystemTransportConfig.resolve_root_dir`

Resolve root_dir to an absolute path.

`resolve_root_dir() -> 'FilesystemTransportConfig'`

Returns: `'FilesystemTransportConfig'`
