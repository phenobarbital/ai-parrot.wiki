# parrot.handlers.jobs.worker

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/handlers/jobs/worker.py)

Worker / startup helpers for JobManager configuration.

Provides convenience functions to wire up a ``JobManager`` (with or without
Redis persistence) into an aiohttp ``Application``.

## Alias `JobManager`

Re-exported from [`parrot.handlers.jobs.job.JobManager`](API-Reference-parrot.handlers.jobs.job).

## Function `configure_job_manager`

Configure and register a JobManager on the aiohttp Application.

Example::

    # Simple in-memory (default)
    configure_job_manager(app)

    # Redis-backed (persistent across restarts)
    configure_job_manager(app, use_redis=True)

`configure_job_manager(app: web.Application, *, use_redis: bool = False, redis_url: Optional[str] = None, key_prefix: str = 'parrot:jobs', job_ttl: int = 86400) -> JobManager`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | The aiohttp Application instance. |
| `use_redis` | `bool` | `False` | When True, attach a RedisJobStore for durable persistence. |
| `redis_url` | `Optional[str]` | `None` | Override Redis connection URL.  Defaults to ``REDIS_SERVICES_URL`` from ``parrot.conf``. |
| `key_prefix` | `str` | `'parrot:jobs'` | Redis key prefix for all job hashes. |
| `job_ttl` | `int` | `86400` | TTL in seconds for completed/failed jobs in Redis. |

Returns: `JobManager` — The configured JobManager (also stored in ``app['job_manager']``).
