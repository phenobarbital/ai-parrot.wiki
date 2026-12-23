# parrot.knowledge.wiki.inbox.watcher

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/inbox/watcher.py)

Source-agnostic folder watcher for the wiki inbox (FEAT-715).

This module must stay importable without ``watchdog`` installed: it lives only in
the ``filesystem-transport-full`` extra, so it is imported lazily by
:func:`_require_watchdog`.

## Class `FileSample`

One stat observation of a candidate file.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `size` | `int` |  |
| `mtime_ns` | `int` |  |

## Alias `InboxConfig`

Re-exported from [`parrot.knowledge.wiki.project.InboxConfig`](API-Reference-parrot.knowledge.wiki.project).

## Alias `InboxLockBusy`

Re-exported from [`parrot.knowledge.wiki.inbox.processor.InboxLockBusy`](API-Reference-parrot.knowledge.wiki.inbox.processor).

## Alias `InboxProcessor`

Re-exported from [`parrot.knowledge.wiki.inbox.processor.InboxProcessor`](API-Reference-parrot.knowledge.wiki.inbox.processor).

## Alias `InboxRunReport`

Re-exported from [`parrot.knowledge.wiki.inbox.models.InboxRunReport`](API-Reference-parrot.knowledge.wiki.inbox.models).

## Alias `InboxRuntime`

Re-exported from [`parrot.knowledge.wiki.inbox.processor.InboxRuntime`](API-Reference-parrot.knowledge.wiki.inbox.processor).

## Class `InboxWatcher`

Source-agnostic folder watcher that serializes InboxProcessor runs.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `runtime` | `InboxRuntime` |  |  |
| `stats` | `WatcherStats \| None` | `None` |  |
| `probe` | `StabilityProbe \| None` | `None` |  |
| `debounce` | `float` | `0.5` |  |
| `lock_retry_delay` | `float` | `2.0` |  |
| `force` | `bool` | `False` |  |
| `archive` | `bool` | `True` |  |
| `observer_factory` | `Callable[[], Any] \| None` | `None` |  |
| `processor_factory` | `Callable[[Any], Any] \| None` | `None` |  |

### Method `InboxWatcher.start`

Begin observing the inbox and start the sole processor-owning worker.

`start() -> None`

### Method `InboxWatcher.stop`

Stop observing and either drain the worker or cancel it.

`stop(*, drain: bool = True) -> WatcherStats`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `drain` | `bool` | `True` |  |

Returns: `WatcherStats`

### Method `InboxWatcher.run_forever`

Run until stopped by the supplied event or coroutine cancellation.

`run_forever(*, stop_event: asyncio.Event | None = None) -> WatcherStats`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `stop_event` | `asyncio.Event \| None` | `None` |  |

Returns: `WatcherStats`

## Class `StabilityProbe`

Decide whether a file stopped changing, with injectable time and stat.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `window` | `float` |  |  |
| `poll_interval` | `float` |  |  |
| `stat` | `Callable[[Path], os.stat_result] \| None` | `None` |  |
| `sleep` | `Callable[[float], Awaitable[None]]` | `asyncio.sleep` |  |
| `clock` | `Callable[[], float]` | `time.monotonic` |  |

### Method `StabilityProbe.from_config`

Build from InboxConfig.stability_window / stability_poll_interval.

`from_config(config: InboxConfig, **overrides: Any) -> 'StabilityProbe'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `InboxConfig` |  |  |
| `**overrides` | `Any` | `{}` |  |

Returns: `'StabilityProbe'`

### Method `StabilityProbe.sample`

Return the current FileSample, or None when the file is gone.

`sample(path: Path) -> FileSample | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  |  |

Returns: `FileSample | None`

### Method `StabilityProbe.is_stable`

True iff >=2 samples spanning >= window seconds are all identical.

`is_stable(path: Path) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  |  |

Returns: `bool`

## Attribute `WATCHDOG_EXTRA`

## Class `WatcherStats`

Counters for one watcher lifetime; surfaced by the CLI on shutdown.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `events_seen` | `int` | `0` |  |
| `runs_started` | `int` | `0` |  |
| `documents_processed` | `int` | `0` |  |
| `lock_busy_retries` | `int` | `0` |  |

## Class `WatcherUnavailable`

Raised when the optional ``watchdog`` dependency is not installed.

## Function `is_candidate`

Whether ``path`` is something InboxProcessor.discover() would pick up.

`is_candidate(path: Path, inbox_dir: Path) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  |  |
| `inbox_dir` | `Path` |  |  |

Returns: `bool`

## Attribute `logger`

## Alias `validate_inbox_paths`

Re-exported from [`parrot.knowledge.wiki.project.validate_inbox_paths`](API-Reference-parrot.knowledge.wiki.project).
