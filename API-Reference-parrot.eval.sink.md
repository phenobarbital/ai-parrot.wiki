# parrot.eval.sink

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/eval/sink.py)

Persistence sinks for the Generic Agent Evaluation Harness.

FEAT-217 — Module 10.

``EvalReportSink``
    Abstract base that ``EvalRunner`` optionally calls after a run to
    persist the report.  Returns a ``run_id`` string.

``PostgresEvalSink``
    Writes ``eval_runs`` + ``eval_results`` rows using asyncpg and JSONB.
    Idempotent ``CREATE TABLE IF NOT EXISTS`` DDL so the sink self-provisions
    on first use.  Also creates ``eval_baselines`` and ``judge_cache`` tables
    for future use (schema reserved; population deferred).

The DSN is read from ``navconfig`` (``EVAL_DB_DSN`` key) or passed
explicitly to ``PostgresEvalSink.__init__``.

## Class `EvalReportSink`

Abstract persistence sink for ``EvalReport`` objects.

``EvalRunner`` calls ``sink.persist(report)`` after a run completes
if a sink is configured.  The sink returns a ``run_id`` string that
is written back into the report.

### Method `EvalReportSink.persist`

Persist *report* and return the assigned run identifier.

`persist(report: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `report` | `Any` |  | An ``EvalReport`` instance. |

Returns: `str` — A ``run_id`` string (UUID or database-generated).

## Class `PostgresEvalSink`

Persist ``EvalReport`` objects to Postgres via asyncpg.

DDL is idempotent (``CREATE TABLE IF NOT EXISTS``) so the sink
self-provisions on first use.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `str \| None` | `None` | asyncpg-compatible connection string.  Falls back to ``EVAL_DB_DSN`` from ``navconfig`` if not provided. |

### Method `PostgresEvalSink.persist`

Write *report* to ``eval_runs`` + ``eval_results``.

`persist(report: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `report` | `Any` |  | ``EvalReport`` Pydantic model. |

Returns: `str` — The ``run_id`` assigned to this run.

Raises:

- `RuntimeError` — If no DSN is configured.
- `asyncpg.PostgresError` — On database errors.

## Attribute `logger`
