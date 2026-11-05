# parrot.core.events.lifecycle.turn_scope

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/core/events/lifecycle/turn_scope.py)

Per-turn correlation for lifecycle events via a ``ContextVar`` (FEAT-573 M3).

``EventRegistry.emit_nowait`` and the global-registry forwarder schedule dispatch with
``loop.create_task``, which copies the emitter's ``contextvars.Context``. Setting
``TURN_SCOPE`` around a turn therefore lets a ``where=`` predicate isolate exactly the
tool events that turn caused — in the CLI and in a multi-tenant server alike.

## Attribute `TURN_SCOPE`

Type: `ContextVar[Optional[str]]`

## Function `in_turn_scope`

Predicate for ``EventRegistry.subscribe(where=...)``.

Returns True when the *emitting* context's ``TURN_SCOPE`` equals ``turn_id``. The value
is read at dispatch time, never captured at subscription time.

`in_turn_scope(turn_id: str) -> Callable[[LifecycleEvent], bool]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_id` | `str` |  |  |

Returns: `Callable[[LifecycleEvent], bool]`

## Function `turn_scope`

Set ``TURN_SCOPE`` to ``turn_id`` for the body; always reset on exit.

`turn_scope(turn_id: str) -> Iterator[None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_id` | `str` |  |  |

Returns: `Iterator[None]`
