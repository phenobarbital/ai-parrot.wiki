# parrot.e2e.screencast

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/e2e/screencast.py)

In-connection operational screencast recorder for E2E exploration (FEAT-762 M1).

Obscura isolates pages per CDP connection, so recording must use a CDPSession
opened on the SAME Playwright connection that owns the page (spike evidence:
sdd/state/FEAT-762/screencast-spike.md). Output is operational, never gate evidence.

## Class `AnomalyRecorder`

Async context manager starting capture at the first console error / HTTP 5xx.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `page` | `'Page'` |  |  |
| `out_dir` | `Path` |  |  |
| `run_id` | `str` |  |  |
| `max_frames` | `int` | `600` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `triggered` | `bool` |  |
| `path` | `Optional[Path]` |  |
| `error` | `Optional[E2EScreencastError]` |  |
| `recording` | `bool` | Return True once an anomaly-triggered capture has started successfully. |

### Method `AnomalyRecorder.wait_started`

Wait until a triggered capture attempt has finished starting.

`wait_started(timeout: float) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `timeout` | `float` |  | Maximum seconds to wait for a trigger and its start attempt. |

Returns: `bool` — True when capture is running, False when nothing triggered in time or the start failed (see :attr:`error`).

## Alias `E2EScreencastError`

Re-exported from [`parrot.e2e.errors.E2EScreencastError`](API-Reference-parrot.e2e.errors).

## Attribute `SCREENCAST_FILENAME`

## Class `ScreencastSession`

Runtime recorder handle owning capture state but not the caller's page.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `page` | `Any` |  |  |
| `cdp` | `Any` |  |  |
| `out_dir` | `Path` |  |  |
| `max_frames` | `int` |  |  |
| `frames` | `list[tuple[int, bytes]]` | `list()` |  |
| `ack_tasks` | `list[asyncio.Task[Any]]` | `list()` |  |
| `overflow` | `bool` | `False` |  |
| `result` | `Optional[Path]` | `None` |  |
| `error` | `Optional[E2EScreencastError]` | `None` |  |
| `stopped` | `bool` | `False` |  |
| `finished` | `asyncio.Event` | `asyncio.Event()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `page` | `Any` |  |  |
| `cdp` | `Any` |  |  |
| `out_dir` | `Path` |  |  |
| `max_frames` | `int` |  |  |
| `frames` | `list[tuple[int, bytes]]` | `field(default_factory=list)` |  |
| `ack_tasks` | `list[asyncio.Task[Any]]` | `field(default_factory=list)` |  |
| `overflow` | `bool` | `False` |  |
| `result` | `Optional[Path]` | `None` |  |
| `error` | `Optional[E2EScreencastError]` | `None` |  |
| `stopped` | `bool` | `False` |  |
| `finished` | `asyncio.Event` | `field(default_factory=asyncio.Event)` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `out_path` | `Path` | Return the final published WebM path. |

## Attribute `logger`

## Function `record_on_anomaly`

Return an :class:`AnomalyRecorder` for ``async with`` use (spec §2 Public contract).

`record_on_anomaly(page: 'Page', out_dir: Path, *, run_id: str, max_frames: int = 600) -> AnomalyRecorder`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `page` | `'Page'` |  |  |
| `out_dir` | `Path` |  |  |
| `run_id` | `str` |  |  |
| `max_frames` | `int` | `600` |  |

Returns: `AnomalyRecorder`

## Function `start_screencast`

Begin capture of the caller's existing page without changing its state.

`start_screencast(page: 'Page', out_dir: Path, *, max_frames: int = 600) -> ScreencastSession`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `page` | `'Page'` |  | Playwright page to record; it stays owned by the caller and is never closed. |
| `out_dir` | `Path` |  | Directory that will receive ``screencast.webm``; created when missing. |
| `max_frames` | `int` | `600` | Frame buffer capacity; exceeding it makes the stop fail with ``frame_overflow``. |

Returns: `ScreencastSession` — The running :class:`ScreencastSession` to pass to :func:`stop_screencast`.

Raises:

- `E2EScreencastError` — ``page_closed`` for a closed page, ``frame_overflow`` for a
non-positive ``max_frames``, ``output_exists`` when the output file already exists,
or ``capture_failed`` when the CDP session cannot be opened or started.

## Function `stop_screencast`

Stop, encode, validate, and atomically publish a page screencast.

The call is single-flight: a concurrent or later call waits for the first one to
finish and then returns its result or re-raises its error.

`stop_screencast(session: ScreencastSession) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `ScreencastSession` |  | Session returned by :func:`start_screencast`. |

Returns: `Path` — Path of the published ``screencast.webm``.

Raises:

- `E2EScreencastError` — ``capture_failed`` when CDP finalization fails with no buffered
frames or the stop is interrupted, ``frame_overflow`` when the buffer overflowed,
``invalid_output`` for an empty or undecodable recording, ``encoder_unavailable``
without the ``screencast`` extra, or ``output_exists`` when the output appeared
meanwhile.
