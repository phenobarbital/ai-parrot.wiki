# parrot.tools.repl_worker.registry

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/tools/repl_worker/registry.py)

Process-wide REPL worker admission, session identities and leases (FEAT-1046 stage B).

## Class `ReplPoolRegistry`

Own app-loop pools, stable executors and revocable session assignments.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `clock` | `Callable[[], float]` | `time.monotonic` |  |

### Method `ReplPoolRegistry.register`

Register compatible trusted settings once. Reject conflicting live configurations.

`register(agent: str, config: WorkerConfig, repl_kwargs: Optional[dict[str, Any]] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `str` |  | Stable logical agent ID. |
| `config` | `WorkerConfig` |  | Trusted worker settings; shared spares are clamped to one. |
| `repl_kwargs` | `Optional[dict[str, Any]]` | `None` | Trusted ``PythonREPLTool`` settings (``setup_code``) every worker mirrors. |

Raises:

- `RuntimeError` — The registry is shut down, the host has no Linux Landlock (agent scope needs it), or a
confined worker could still read the application root.
- `ValueError` — Invalid settings, a conflicting live registration, or no
private output area can be created (the caller stays on turn scope).

### Method `ReplPoolRegistry.ticket`

Order a turn against later revocations. Take it when the turn is authenticated.

`ticket() -> int`

Returns: `int`

### Method `ReplPoolRegistry.lease`

Serialize one authorized turn, reset safely and retire on invalidation or uncertainty.

Exiting with an exception marks the turn uncertain and retires its worker.

`lease(key: ReplSessionKey, access_revision: str, ticket: Optional[int] = None) -> AsyncContextManager[WorkerHandle]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `ReplSessionKey` |  | The verified session identity. |
| `access_revision` | `str` |  | Digest of what authorizes this turn. |
| `ticket` | `Optional[int]` | `None` | :meth:`ticket` taken when the turn was authenticated; a logout after it refuses the lease. Defaults to now. |

Returns: `AsyncContextManager[WorkerHandle]`

### Method `ReplPoolRegistry.invalidate`

Fence and cancel all matching turns across conversations and agents, then reap.

`invalidate(tenant: str, principal: str, login: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str` |  | Tenant of the revoked identity. |
| `principal` | `str` |  | Authenticated principal. |
| `login` | `str` |  | Trusted login identity. |

### Method `ReplPoolRegistry.schedule_expiry`

Invalidate ``key``'s session when it expires; a renewed expiry replaces the timer.

`schedule_expiry(key: ReplSessionKey, expires_at: float) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `ReplSessionKey` |  | A verified session identity. |
| `expires_at` | `float` |  | Trusted expiry as epoch seconds. A past value is ignored: the turn was just authenticated, so the idle TTL covers it. |

### Method `ReplPoolRegistry.retire`

Drain a fenced generation without affecting its replacement.

Never call this from inside one of the same agent's leases.

`retire(agent: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `str` |  |  |

### Method `ReplPoolRegistry.shutdown`

Close all generations and join tracked retirements, including after partial startup.

`shutdown() -> None`

## Class `ReplSessionKey`

Validated nonempty server identity. Never serialize into telemetry or worker messages.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `str` |  |  |
| `tenant` | `str` |  |  |
| `principal` | `str` |  |  |
| `login` | `str` |  |  |
| `conversation` | `str` |  |  |

## Class `ReplWorkerBudget`

Process-local nonblocking admission. Retiring workers retain their slots.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `in_use` | `int` | Reservations currently held (starting, virgin, assigned or retiring). |

### Method `ReplWorkerBudget.reserve`

Reserve atomically or raise WorkerPoolExhaustedError immediately.

`reserve(limit: int) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` |  |  |

### Method `ReplWorkerBudget.release`

Return one reservation after confirmed exit or failed creation.

`release() -> None`

## Alias `WorkerConfig`

Re-exported from [`parrot.tools.repl_worker.protocol.WorkerConfig`](API-Reference-parrot.tools.repl_worker.protocol).

## Alias `WorkerHandle`

Re-exported from [`parrot.tools.repl_worker.handle.WorkerHandle`](API-Reference-parrot.tools.repl_worker.handle).

## Alias `WorkerPool`

Re-exported from [`parrot.tools.repl_worker.pool.WorkerPool`](API-Reference-parrot.tools.repl_worker.pool).

## Alias `WorkerPoolExhaustedError`

Re-exported from [`parrot.tools.repl_worker.pool.WorkerPoolExhaustedError`](API-Reference-parrot.tools.repl_worker.pool).

## Alias `fs_isolation`

Re-exported from [`parrot.tools.repl_worker.fs_isolation`](API-Reference-parrot.tools.repl_worker).

## Attribute `logger`
