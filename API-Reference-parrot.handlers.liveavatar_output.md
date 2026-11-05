# parrot.handlers.liveavatar_output

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-server/src/parrot/handlers/liveavatar_output.py)

Server-side wiring for the Redis structured-output transport (FEAT-249).

Structured outputs (charts/data/canvas/tool_calls) produced by any ai-parrot
worker process are published to a Redis pub/sub channel via
``RedisBroadcastForwarder``. This module runs the **consumer** side inside the
ai-parrot-server: a background task that re-broadcasts each envelope through the
app's ``UserSocketManager`` so it reaches the browser AgentChat UI on the channel
keyed by ``session_id``.

Opt-in (mirrors ``configure_job_manager``): call
:func:`configure_liveavatar_output_subscriber` during app assembly when the Redis
structured-output transport is enabled (``ENABLE_STRUCTURED_OUTPUT_TRANSPORT``).
The Redis URL and channel **must match** the publisher's ``RedisBroadcastForwarder``
(both default to ``parrot.conf.REDIS_URL`` and ``liveavatar:structured-outputs``).

## Function `configure_liveavatar_output_subscriber`

Register the LiveAvatar output subscriber on the aiohttp application.

On startup it builds a Redis client, looks up ``app['user_socket_manager']``
and launches a long-lived background task running
``run_output_subscriber``. On cleanup the task is cancelled and the Redis
client closed.

`configure_liveavatar_output_subscriber(app: web.Application, *, redis_url: Optional[str] = None, channel: Optional[str] = None) -> web.Application`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | The aiohttp Application. |
| `redis_url` | `Optional[str]` | `None` | Redis URL to subscribe on. Must match the worker's forwarder. Defaults to ``parrot.conf.REDIS_URL``. |
| `channel` | `Optional[str]` | `None` | Redis pub/sub channel. Defaults to the transport's ``DEFAULT_OUTPUT_CHANNEL``. |

Returns: `web.Application` — The same ``app`` (for chaining).
