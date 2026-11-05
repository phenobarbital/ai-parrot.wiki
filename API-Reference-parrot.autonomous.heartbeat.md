# parrot.autonomous.heartbeat

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-server/src/parrot/autonomous/heartbeat.py)

Autonomous Agent Heartbeat.

Provides a per-agent async heartbeat loop that implements the
``wake → assess → maybe act`` cycle on top of
:class:`~parrot.autonomous.orchestrator.AutonomousOrchestrator`.

Heartbeat is **not** a cron scheduler: the :class:`HeartbeatStrategy`
assess step (``should_act``) decides whether the agent acts on each tick.
Persistence / replay across restarts is handled by the ledger (feature #4).
App wiring (``on_startup`` / ``on_shutdown``) is deferred to feature #6.

Usage example (manual wiring)::

    from parrot.autonomous.heartbeat import (
        HeartbeatConfig,
        HeartbeatManager,
        DefaultHeartbeatStrategy,
    )

    async def has_work():
        return queue.qsize() > 0

    strategy = DefaultHeartbeatStrategy(has_pending_work=has_work)
    manager = HeartbeatManager(orchestrator, strategy=strategy)
    manager.register(HeartbeatConfig(
        agent_name="my-agent",
        interval=60.0,
        jitter=5.0,
        mission="Check inbox and summarise new messages.",
    ))

    # In on_startup:
    await manager.start()

    # In on_shutdown:
    await manager.stop()

## Class `DefaultHeartbeatStrategy`

Acts when ``has_pending_work()`` returns True, or every *N* ticks.

This strategy provides two ways to trigger action:

- **Callable gate**: an optional async ``has_pending_work`` callable is
  called on every tick. If it returns True, the agent acts.
- **Fallback cadence**: if ``has_pending_work`` is not provided (or
  returns False), the agent acts every ``act_every_n_ticks`` ticks.

This keeps the heartbeat semantically distinct from a cron job: it
evaluates real signals and only fires when needed.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `has_pending_work` | `Optional[_HasPendingWork]` | `None` | Optional async callable with no arguments that returns ``True`` when the agent should act. |
| `act_every_n_ticks` | `int` | `10` | Fallback cadence. The agent acts when ``tick_count % act_every_n_ticks == 0 and tick_count > 0``. Defaults to 10. |

### Method `DefaultHeartbeatStrategy.build_context`

Return base context with config and current tick_count placeholder.

`build_context(cfg: HeartbeatConfig) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cfg` | `HeartbeatConfig` |  | The agent's heartbeat configuration. |

Returns: `dict[str, Any]` — Dict with ``config`` and ``tick_count`` keys. The ``HeartbeatManager`` enriches ``tick_count`` before calling meth:`should_act`.

### Method `DefaultHeartbeatStrategy.should_act`

Decide whether to act this tick.

Acts when ``has_pending_work()`` returns True, OR when
``tick_count % act_every_n_ticks == 0 and tick_count > 0``.

`should_act(ctx: dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `dict[str, Any]` |  | Context dict containing at least ``tick_count``. |

Returns: `bool` — True if the agent should call ``execute_agent`` this tick.

### Method `DefaultHeartbeatStrategy.build_prompt`

Return the mission from config, or a sensible default string.

`build_prompt(ctx: dict[str, Any]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `dict[str, Any]` |  | Context dict containing ``config`` (a :class:`HeartbeatConfig` instance). |

Returns: `str` — The ``mission`` field from config, or ``"Perform periodic agent review."`` as a fallback.

## Class `HeartbeatConfig`

Configuration for a single agent's heartbeat loop.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Name of the registered agent (must match orchestrator registry). |
| `interval` | `float` |  | Seconds between ticks. Must be > 0. |
| `jitter` | `float` |  | Maximum random seconds added to ``interval`` on each tick. Set to 0 to disable jitter. |
| `enabled` | `bool` | `True` | When False the agent is skipped during :meth:`HeartbeatManager.start`. |
| `max_consecutive_errors` | `int` |  | Number of back-to-back tick errors after which the agent's loop is paused automatically. |
| `mission` | `Optional[str]` | `None` | Default prompt seed forwarded to the act step. May be ``None`` if the strategy builds its own prompt. |
| `execution_timeout` | `float` |  | Seconds to wait for execute_agent before timing out. Must be > 0. |

## Class `HeartbeatManager`

Manages per-agent async heartbeat loops.

Each registered agent gets its own ``asyncio.Task`` running
:meth:`_heartbeat_loop`. The loop mirrors the ``_presence_loop``
pattern from
``parrot.autonomous.transport.filesystem.transport._presence_loop``
(transport.py:296).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `orchestrator` | `'AutonomousOrchestrator'` |  | The :class:`~parrot.autonomous.orchestrator. AutonomousOrchestrator` instance used for the act step. |
| `strategy` | `Optional[HeartbeatStrategy]` | `None` | Optional :class:`HeartbeatStrategy` to use for all agents. Defaults to :class:`DefaultHeartbeatStrategy`. |

### Method `HeartbeatManager.register`

Register an agent for heartbeat monitoring.

Calling ``register`` on an already-registered agent replaces the
config and resets state. If the manager is already running and the
agent is enabled, a heartbeat loop task is spawned immediately so
dynamically-added agents do not require a restart.

`register(cfg: HeartbeatConfig) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cfg` | `HeartbeatConfig` |  | The agent's heartbeat configuration. |

### Method `HeartbeatManager.start`

Spawn one heartbeat loop task per enabled registered agent.

Safe to call multiple times; already-running tasks are not
duplicated.

`start() -> None`

### Method `HeartbeatManager.stop`

Cancel all running heartbeat tasks and wait for them to finish.

Handles :exc:`asyncio.CancelledError` internally; does not raise.

`stop() -> None`

### Method `HeartbeatManager.get_state`

Return the current state for the given agent.

`get_state(agent_name: str) -> Optional[HeartbeatState]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | The agent identifier (matches :attr:`HeartbeatConfig.agent_name`). |

Returns: `Optional[HeartbeatState]` — class:`HeartbeatState` or ``None`` if the agent is not registered.

### Method `HeartbeatManager.get_all_states`

Return a list of state snapshots for all registered agents.

Returns a copy of each state so callers cannot accidentally mutate
internal manager state.

`get_all_states() -> list[HeartbeatState]`

Returns: `list[HeartbeatState]` — List of :class:`HeartbeatState` snapshots (one per registered agent).

## Class `HeartbeatState`

Runtime state for a single agent's heartbeat loop.

All fields are in-memory only; reset on restart.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Identifies the agent this state belongs to. |
| `running` | `bool` | `False` | True while the heartbeat loop task is active. |
| `tick_count` | `int` | `0` | Total number of completed ticks (sleep + assess cycle). |
| `action_count` | `int` | `0` | Number of ticks where ``execute_agent`` was called. |
| `last_tick_at` | `Optional[datetime]` | `None` | UTC timestamp of the most recent tick completion. |
| `last_action_at` | `Optional[datetime]` | `None` | UTC timestamp of the most recent act. |
| `consecutive_errors` | `int` | `0` | Current run of back-to-back errors; reset on success. |
| `last_error` | `Optional[str]` | `None` | String representation of the most recent caught exception, or ``None``. |

## Class `HeartbeatStrategy`

Pluggable assess step for the heartbeat loop.

Implementations define the ``wake → assess → maybe act`` decision:

1. :meth:`build_context` — gather signals (queue depth, memory, etc.)
   into a plain dict.
2. :meth:`should_act` — inspect context, return True if the agent
   should act this tick.
3. :meth:`build_prompt` — construct the mission/task string forwarded
   to ``execute_agent``.

### Method `HeartbeatStrategy.build_context`

Build a context dict for the current tick.

`build_context(cfg: HeartbeatConfig) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cfg` | `HeartbeatConfig` |  | The agent's heartbeat configuration. |

Returns: `dict[str, Any]` — A dict with at least ``{"tick_count": int, "config": HeartbeatConfig}``.

### Method `HeartbeatStrategy.should_act`

Decide whether to act this tick.

`should_act(ctx: dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `dict[str, Any]` |  | Context built by :meth:`build_context`. |

Returns: `bool` — True if ``execute_agent`` should be called.

### Method `HeartbeatStrategy.build_prompt`

Construct the task/prompt string for ``execute_agent``.

`build_prompt(ctx: dict[str, Any]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `dict[str, Any]` |  | Context built by :meth:`build_context`. |

Returns: `str` — A string suitable for ``AutonomousOrchestrator.execute_agent``'s ``task`` positional parameter.
