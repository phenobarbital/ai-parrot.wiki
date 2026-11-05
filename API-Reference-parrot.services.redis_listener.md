# parrot.services.redis_listener

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-server/src/parrot/services/redis_listener.py)

Redis Streams listener for IPC with the web server.

## Alias `AgentTask`

Re-exported from [`parrot.services.models.AgentTask`](API-Reference-parrot.services.models).

## Alias `DeliveryChannel`

Re-exported from [`parrot.services.models.DeliveryChannel`](API-Reference-parrot.services.models).

## Alias `DeliveryConfig`

Re-exported from [`parrot.services.models.DeliveryConfig`](API-Reference-parrot.services.models).

## Class `RedisTaskListener`

Listens for incoming tasks on a Redis Stream using consumer groups.

Uses ``XREADGROUP`` for reliable delivery and ``XACK`` for acknowledgement.
Also publishes results back on a response stream.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis_url` | `str` | `'redis://localhost:6379'` |  |
| `redis_db` | `int` | `0` |  |
| `task_stream` | `str` | `'parrot:agent_tasks'` |  |
| `result_stream` | `str` | `'parrot:agent_results'` |  |
| `consumer_group` | `str` | `'agent_service'` |  |
| `consumer_name` | `Optional[str]` | `None` |  |

### Method `RedisTaskListener.connect`

Connect to Redis and ensure consumer group exists.

`connect() -> None`

### Method `RedisTaskListener.disconnect`

Disconnect from Redis.

`disconnect() -> None`

### Method `RedisTaskListener.listen`

Yield AgentTask instances from the Redis Stream.

Uses ``XREADGROUP`` with blocking reads. Call ``ack()`` after
processing each task.

`listen() -> AsyncIterator[AgentTask]`

Returns: `AsyncIterator[AgentTask]`

### Method `RedisTaskListener.ack`

Acknowledge a processed message.

`ack(message_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message_id` | `str` |  |  |

### Method `RedisTaskListener.publish_result`

Publish a task result to the response stream.

`publish_result(result: TaskResult) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `TaskResult` |  |  |

Returns: `str` — The stream message ID.

### Method `RedisTaskListener.stop`

Signal the listener to stop.

`stop() -> None`

## Alias `TaskResult`

Re-exported from [`parrot.services.models.TaskResult`](API-Reference-parrot.services.models).
