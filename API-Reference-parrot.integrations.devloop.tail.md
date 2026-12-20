# parrot.integrations.devloop.tail

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-integrations/src/parrot/integrations/devloop/tail.py)

``flow:{run_id}:actions`` → :class:`RunEvent` (spec §3 Module 7).

## Alias `FlowStreamMultiplexer`

Re-exported from [`parrot.flows.dev_loop.streaming.FlowStreamMultiplexer`](API-Reference-parrot.flows.dev_loop.streaming).

## Alias `GateView`

Re-exported from [`parrot.integrations.devloop.models.GateView`](API-Reference-parrot.integrations.devloop.models).

## Alias `RunEvent`

Re-exported from [`parrot.integrations.devloop.models.RunEvent`](API-Reference-parrot.integrations.devloop.models).

## Class `RunStateTail`

Replay + live tail of one run's state stream with bounded reconnects.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis` | `Any` |  |  |
| `run_id` | `str` |  |  |

### Method `RunStateTail.events`

Yield ``RunEvent``s until a terminal one, or :meth:`close`.

Reconnects on any Redis error with exponential backoff (1→30s),
always resuming via a fresh ``state_replay(last_seen=...)`` — a
bare ``state_tail()`` on a NEW multiplexer instance starts at
``"$"`` and would silently drop everything published during the
outage (spec §7 "Redis outage while tailing").

`events(*, last_seen: Optional[int] = None) -> AsyncIterator[RunEvent]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `last_seen` | `Optional[int]` | `None` | The last ``server_seq`` already delivered, or ``None`` to also receive the initial snapshot. |

Returns: `AsyncIterator[RunEvent]`

### Method `RunStateTail.close`

Stop the tail; safe to call multiple times.

`close() -> None`
