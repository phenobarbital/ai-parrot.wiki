# parrot.handlers.jobs.redis_store

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-server/src/parrot/handlers/jobs/redis_store.py)

Redis-backed persistence layer for Job objects.

Stores job state in Redis so that video-generation (and other background) jobs
survive server restarts and can be queried from any process.

Key schema
----------
Jobs are stored as Redis hashes under the key::

    {prefix}:{job_id}

An additional sorted-set keeps track of all known job IDs so that
``list_jobs()`` does not need to do a full key scan::

    {prefix}:_index   score=created_at_timestamp  member=job_id

TTL is applied to individual job hashes after they reach a terminal state
(completed, failed, cancelled).

## Alias `Job`

Re-exported from [`parrot.handlers.jobs.models.Job`](API-Reference-parrot.handlers.jobs.models).

## Alias `JobStatus`

Re-exported from [`parrot.handlers.jobs.models.JobStatus`](API-Reference-parrot.handlers.jobs.models).

## Class `RedisJobStore`

Async Redis-backed store for background Job objects.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis_url` | `Optional[str]` | `None` | Redis connection URL. Defaults to ``REDIS_SERVICES_URL``        from ``parrot.conf``. |
| `key_prefix` | `str` | `'parrot:jobs'` | Prefix for all Redis keys managed by this store. |
| `job_ttl` | `int` | `86400` | Seconds to keep a terminal job in Redis (default 24 h). |

### Method `RedisJobStore.connect`

Open the Redis connection (idempotent, concurrency-safe).

`connect() -> None`

### Method `RedisJobStore.close`

Close the Redis connection.

`close() -> None`

### Method `RedisJobStore.ping`

Return True if the Redis connection is alive.

`ping() -> bool`

Returns: `bool`

### Method `RedisJobStore.save`

Persist a Job to Redis.

Creates or overwrites the hash for ``job.job_id`` and updates the
sorted-set index.  Terminal jobs receive a TTL.

`save(job: Job) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `job` | `Job` |  | The Job instance to persist. |

### Method `RedisJobStore.get`

Return the Job for ``job_id``, or ``None`` if not found.

`get(job_id: str) -> Optional[Job]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `job_id` | `str` |  | The identifier of the job to retrieve. |

Returns: `Optional[Job]` — Deserialized Job or None.

### Method `RedisJobStore.delete`

Remove a job from Redis.

`delete(job_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `job_id` | `str` |  | The identifier of the job to delete. |

Returns: `bool` — True if the job existed and was deleted.

### Method `RedisJobStore.list_jobs`

Return jobs from Redis, optionally filtered.

Retrieves the most-recently-created ``limit`` jobs and applies
optional in-memory filtering.  For large stores you should add
a secondary index; for typical video-generation workloads this
is sufficient.

`list_jobs(obj_id: Optional[str] = None, status: Optional[JobStatus] = None, limit: int = 100) -> List[Job]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `obj_id` | `Optional[str]` | `None` | Filter by job object ID. |
| `status` | `Optional[JobStatus]` | `None` | Filter by job status. |
| `limit` | `int` | `100` | Maximum number of jobs to return (newest first). |

Returns: `List[Job]` — List of Job objects sorted by created_at descending.

### Method `RedisJobStore.exists`

Return True if a job with ``job_id`` is currently stored.

`exists(job_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `job_id` | `str` |  | The identifier to check. |

Returns: `bool`
