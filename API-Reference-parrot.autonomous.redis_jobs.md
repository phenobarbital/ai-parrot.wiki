# parrot.autonomous.redis_jobs

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/autonomous/redis_jobs.py)

## Class `RedisJobInjector`

Permite inyectar jobs dinámicamente desde cualquier proceso.

Usa Redis como canal de comunicación para agregar jobs al scheduler
sin necesidad de acceso directo al proceso del scheduler.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis_url` | `str` | `'redis://localhost:6379'` |  |
| `db` | `int` | `0` |  |

### Method `RedisJobInjector.connect`

Establece conexión con Redis.

`connect()`

### Method `RedisJobInjector.close`

Cierra conexiones.

`close()`

### Method `RedisJobInjector.inject_job`

Inyecta un job para ser ejecutado por el scheduler.

Puede ser llamado desde cualquier proceso que tenga acceso a Redis.

`inject_job(agent_name: str, prompt: str, *, priority: int = 5, schedule_at: Optional[datetime] = None, metadata: Optional[Dict[str, Any]] = None, crew_name: Optional[str] = None, method_name: Optional[str] = None, callback_url: Optional[str] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |
| `prompt` | `str` |  |  |
| `priority` | `int` | `5` |  |
| `schedule_at` | `Optional[datetime]` | `None` |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |
| `crew_name` | `Optional[str]` | `None` |  |
| `method_name` | `Optional[str]` | `None` |  |
| `callback_url` | `Optional[str]` | `None` |  |

Returns: `str` — ID único del job inyectado

### Method `RedisJobInjector.get_job_status`

Obtiene el estado de un job.

`get_job_status(job_id: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `job_id` | `str` |  |  |

Returns: `Optional[Dict[str, Any]]`

### Method `RedisJobInjector.start_listening`

Inicia el listener para procesar jobs de la cola.

`start_listening(job_handler: Callable[[Dict[str, Any]], Any])`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `job_handler` | `Callable[[Dict[str, Any]], Any]` |  | Función async que recibe el job_data y lo procesa |
