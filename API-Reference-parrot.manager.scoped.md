# parrot.manager.scoped

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/manager/scoped.py)

Scoped AgentTalk bot instances (FEAT-969): synchronous lease bookkeeping.

The cache decides what exists and what is reclaimable; ``BotManager`` builds and cleans.
Nothing here awaits or calls ``cleanup()``.

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Class `BotScope`

Identity of one scoped instance. ``tenant`` None is the global scope; ``user_id`` is never empty.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `str` |  |  |
| `tenant` | `str \| None` |  |  |
| `user_id` | `str` |  |  |
| `session_id` | `str \| None` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `str` |  |  |
| `tenant` | `str \| None` |  |  |
| `user_id` | `str` |  |  |
| `session_id` | `str \| None` |  |  |

## Class `ScopedBotCache`

Decides what exists and what is reclaimable; the manager builds and cleans.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `idle_ttl` | `float` |  |  |
| `max_per_user` | `int` |  |  |
| `clock` | `Callable[[], float]` | `time.monotonic` |  |

### Method `ScopedBotCache.lease`

Return the live entry of ``scope`` with one more lease and a fresh ``last_used``, or None.

`lease(scope: BotScope) -> ScopedBotEntry | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `BotScope` |  |  |

Returns: `ScopedBotEntry | None`

### Method `ScopedBotCache.pending`

The in-flight build of ``scope``, so a concurrent request awaits it instead of building twice.

`pending(scope: BotScope) -> 'asyncio.Future[ScopedBotEntry] | None'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `BotScope` |  |  |

Returns: `'asyncio.Future[ScopedBotEntry] | None'`

### Method `ScopedBotCache.reserve`

Register an in-flight build and return the entries evicted to make room.

Evicts the least-recently-used unleased entries of the same ``(tenant, user_id)`` until the user
is under ``max_per_user``. Raises ``ScopedBotLimitError`` when the user is at the cap and every
entry is leased; nothing is reserved in that case. ``retry_after`` is the idle TTL rounded up and
capped at 60 seconds (at least 1).

`reserve(scope: BotScope) -> tuple['asyncio.Future[ScopedBotEntry]', list[ScopedBotEntry]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `BotScope` |  |  |

Returns: `tuple['asyncio.Future[ScopedBotEntry]', list[ScopedBotEntry]]`

### Method `ScopedBotCache.install`

Store the built instance with one lease, resolve the pending future and return the entry.

`install(scope: BotScope, bot: 'AbstractBot') -> ScopedBotEntry`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `BotScope` |  |  |
| `bot` | `'AbstractBot'` |  |  |

Returns: `ScopedBotEntry`

### Method `ScopedBotCache.fail`

Drop the reservation of a failed build and propagate ``exc`` to its waiters.

`fail(scope: BotScope, exc: BaseException) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `BotScope` |  |  |
| `exc` | `BaseException` |  |  |

### Method `ScopedBotCache.release`

Drop one lease. Returns True when the entry is retired and now has no lease (clean it now).

`release(entry: ScopedBotEntry) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `ScopedBotEntry` |  |  |

Returns: `bool`

### Method `ScopedBotCache.retire_agent`

Detach every entry of ``agent`` so new requests build anew; return those with no lease.

`retire_agent(agent: str) -> list[ScopedBotEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `str` |  |  |

Returns: `list[ScopedBotEntry]`

### Method `ScopedBotCache.reclaimable`

Detach and return unleased entries idle past ``idle_ttl`` and unleased retired entries.

`reclaimable() -> list[ScopedBotEntry]`

Returns: `list[ScopedBotEntry]`

### Method `ScopedBotCache.all_entries`

Every entry not yet cleaned (live and retired) — what shutdown must clean.

`all_entries() -> list[ScopedBotEntry]`

Returns: `list[ScopedBotEntry]`

## Class `ScopedBotEntry`

One built scoped instance. ``cleaned`` is the identity guard: a cleaned entry is never returned.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `BotScope` |  |  |
| `bot` | `'AbstractBot'` |  |  |
| `leases` | `int` | `0` |  |
| `last_used` | `float` | `0.0` |  |
| `retired` | `bool` | `False` |  |
| `cleaned` | `bool` | `False` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `BotScope` |  |  |
| `bot` | `'AbstractBot'` |  |  |
| `leases` | `int` | `0` |  |
| `last_used` | `float` | `0.0` |  |
| `retired` | `bool` | `False` |  |
| `cleaned` | `bool` | `False` |  |

## Class `ScopedBotLimitError`

The user holds ``max_per_user`` scoped instances and all of them are in use.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `retry_after` | `int` |  |  |
