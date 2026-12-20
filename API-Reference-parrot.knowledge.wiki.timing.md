# parrot.knowledge.wiki.timing

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/timing.py)

Opt-in phase timing records for the wiki and ledger planes (FEAT-902).

Every SQLite connection emits two timing records and every write transaction three more, so a
busy process produces hundreds of them. They are diagnostics for measurement runs, not routine
logs, and are therefore off unless explicitly enabled. A DEBUG root logger (navconfig with
``DEBUG=true``) does **not** enable them. Enable them in one of two ways:

* set ``PARROT_WIKI_SQLITE_TIMING=1`` (also ``true``/``yes``/``on``) in the environment before the
  process first imports this module, or
* give the :data:`TIMING_LOGGER_NAME` logger an explicit DEBUG level
  (``logging.getLogger(TIMING_LOGGER_NAME).setLevel(logging.DEBUG)``), as the FEAT-902 benchmark does.

Only the timing logger's **own** level counts. A logging configuration that later resets it to
``NOTSET`` (``dictConfig`` does that to the existing children of every logger it configures) turns
the records off instead of letting them inherit a DEBUG ancestor.

Records are emitted at DEBUG level on that logger and propagate normally, so a handler further up
must accept DEBUG to show them. Each record carries the structured fields in ``extra``
(``event``, ``operation``, ``phase``, ``duration_ms``, ``outcome``, ``pid``, ``db_name`` and any
phase-specific counts such as ``fast_path`` or ``applied_events``) and repeats them in its
message, so plain-text handlers are readable too. No SQL text, path or ledger content is logged.

## Attribute `TIMING_ENV_VAR`

## Attribute `TIMING_EVENT`

## Attribute `TIMING_LOGGER_NAME`

## Function `emit_timing`

Emit one phase timing record when timing records are enabled.

The level check runs first, so a disabled logger costs two attribute reads and one cached
lookup. A failing handler never reaches the caller: telemetry must not change a transaction or
append outcome. That includes a handler raising :class:`asyncio.CancelledError` (this function
never awaits, so a real task cancellation cannot arrive inside it), but not
:class:`KeyboardInterrupt` or :class:`SystemExit`, which still propagate.

`emit_timing(operation: str, phase: str, started: float, outcome: str, *, db_name: str, **counts: int | bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `operation` | `str` |  | The timed operation (for example ``ledger.sync`` or ``upsert_pages``). |
| `phase` | `str` |  | The phase within the operation (for example ``begin_wait`` or ``log_fsync``). |
| `started` | `float` |  | The phase's start, from :func:`time.perf_counter`. |
| `outcome` | `str` |  | ``success``, ``error`` or ``cancelled``. |
| `db_name` | `str` |  | The basename of the database or log file, never its full path. |
| `**counts` | `int \| bool` | `{}` | Phase-specific counts such as ``fast_path`` or ``applied_events``. |

## Function `env_opt_in`

Return whether a ``PARROT_WIKI_SQLITE_TIMING`` value enables timing records.

`env_opt_in(value: str | None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `str \| None` |  | The raw environment value, or ``None`` when unset. |

Returns: `bool` — ``True`` for ``1``, ``true``, ``yes`` or ``on`` (case and surrounding space ignored).

## Attribute `timing_logger`

## Function `timing_outcome`

Classify an exception for a timing record.

`timing_outcome(exc: BaseException) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `exc` | `BaseException` |  | The exception that ended the timed phase. |

Returns: `str` — ``"cancelled"`` for :class:`asyncio.CancelledError`, otherwise ``"error"``.
