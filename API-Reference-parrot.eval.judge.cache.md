# parrot.eval.judge.cache

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/eval/judge/cache.py)

JudgeCache backends (FEAT-652, Module 4).

## Class `InMemoryJudgeCache`

Dict-backed cache for tests and local runs.

### Method `InMemoryJudgeCache.get`

Return the cached verdict for ``key`` or ``None``.

`get(key: str) -> JudgeVerdict | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |

Returns: `JudgeVerdict | None`

### Method `InMemoryJudgeCache.set`

Store the verdict for ``key``.

`set(key: str, verdict: JudgeVerdict, *, judge_model_version: str, rubric_version: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |
| `verdict` | `JudgeVerdict` |  |  |
| `judge_model_version` | `str` |  |  |
| `rubric_version` | `str` |  |  |

## Class `JudgeCache`

Async key -> verdict store.

### Method `JudgeCache.get`

Return the cached verdict for ``key`` or ``None``.

`get(key: str) -> JudgeVerdict | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |

Returns: `JudgeVerdict | None`

### Method `JudgeCache.set`

Store (or overwrite) the verdict for ``key``.

`set(key: str, verdict: JudgeVerdict, *, judge_model_version: str, rubric_version: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |
| `verdict` | `JudgeVerdict` |  |  |
| `judge_model_version` | `str` |  |  |
| `rubric_version` | `str` |  |  |

## Alias `JudgeVerdict`

Re-exported from [`parrot.eval.judge.models.JudgeVerdict`](API-Reference-parrot.eval.judge.models).

## Alias `PostgresEvalSink`

Re-exported from [`parrot.eval.sink.PostgresEvalSink`](API-Reference-parrot.eval.sink).

## Class `PostgresJudgeCache`

asyncpg-backed cache over the ``judge_cache`` table created by ``PostgresEvalSink._SCHEMA_DDL``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `str \| None` | `None` |  |

### Method `PostgresJudgeCache.get`

Return the cached verdict for ``key`` or ``None``.

`get(key: str) -> JudgeVerdict | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |

Returns: `JudgeVerdict | None`

### Method `PostgresJudgeCache.set`

Upsert the verdict for ``key``.

`set(key: str, verdict: JudgeVerdict, *, judge_model_version: str, rubric_version: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |
| `verdict` | `JudgeVerdict` |  |  |
| `judge_model_version` | `str` |  |  |
| `rubric_version` | `str` |  |  |

## Attribute `logger`
