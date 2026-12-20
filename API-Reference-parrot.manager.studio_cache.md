# parrot.manager.studio_cache

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-server/src/parrot/manager/studio_cache.py)

Studio runtime cache (spec §2.7/§2.7a). Private to StudioAgentRuntime; never BotManager._bots.

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Class `StudioCacheEntry`

One built Studio instance. ``session_id`` is None for the base entry of an agent.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `qualified` | `str` |  |  |
| `session_id` | `str \| None` |  |  |
| `agent_id` | `UUID` |  |  |
| `version` | `int` |  |  |
| `bot` | `'AbstractBot'` |  |  |
| `asset_dir` | `Path \| None` |  |  |
| `leases` | `int` | `0` |  |
| `expires_at` | `float \| None` | `None` |  |
| `last_used` | `float` | `0.0` |  |
| `retired_at` | `float \| None` | `None` |  |
| `cleaned` | `bool` | `False` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `qualified` | `str` |  |  |
| `session_id` | `str \| None` |  |  |
| `agent_id` | `UUID` |  |  |
| `version` | `int` |  |  |
| `bot` | `'AbstractBot'` |  |  |
| `asset_dir` | `Path \| None` |  |  |
| `leases` | `int` | `0` |  |
| `expires_at` | `float \| None` | `None` |  |
| `last_used` | `float` | `0.0` |  |
| `retired_at` | `float \| None` | `None` |  |
| `cleaned` | `bool` | `False` |  |

## Class `StudioRuntimeCache`

Pure, synchronous bookkeeping: it decides what is reclaimable, the runtime does the cleaning.

Rules (§2.7a): a session past its TTL with no lease is reclaimable; a base entry idle past ``idle_ttl`` with no
lease is retired; a retired entry is reclaimable once it has no lease AND ``grace`` seconds passed since it was
retired. ``cleaned`` is the identity guard: an entry marked cleaned is never returned again.

### Method `StudioRuntimeCache.current`

The live base entry of an agent, or None.

`current(qualified: str) -> StudioCacheEntry | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `qualified` | `str` |  |  |

Returns: `StudioCacheEntry | None`

### Method `StudioRuntimeCache.session`

The live session entry, or None.

`session(qualified: str, session_id: str) -> StudioCacheEntry | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `qualified` | `str` |  |  |
| `session_id` | `str` |  |  |

Returns: `StudioCacheEntry | None`

### Method `StudioRuntimeCache.all_entries`

Every entry not yet cleaned (base, session and retired) — what shutdown must clean.

`all_entries() -> list[StudioCacheEntry]`

Returns: `list[StudioCacheEntry]`

### Method `StudioRuntimeCache.install`

Install as the base (or session) entry; return the replaced entry, now retired at ``entry.last_used``.

`install(entry: StudioCacheEntry) -> StudioCacheEntry | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `StudioCacheEntry` |  |  |

Returns: `StudioCacheEntry | None`

### Method `StudioRuntimeCache.retire`

Take ``entry`` out of the live maps and keep it until it is reclaimable. Idempotent.

`retire(entry: StudioCacheEntry, *, now: float) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `StudioCacheEntry` |  |  |
| `now` | `float` |  |  |

### Method `StudioRuntimeCache.mark_cleaned`

Record that ``entry`` was cleaned: it leaves every structure and is never returned again.

`mark_cleaned(entry: StudioCacheEntry) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `StudioCacheEntry` |  |  |

### Method `StudioRuntimeCache.reclaimable`

Retire idle base entries, then list what may be cleaned now (sessions past TTL, retired past grace).

`reclaimable(*, now: float, grace: float, session_ttl: float, idle_ttl: float) -> list[StudioCacheEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `now` | `float` |  |  |
| `grace` | `float` |  |  |
| `session_ttl` | `float` |  |  |
| `idle_ttl` | `float` |  |  |

Returns: `list[StudioCacheEntry]`

### Method `StudioRuntimeCache.live_sessions`

Session entries still installed (not retired), oldest ``last_used`` first.

`live_sessions() -> list[StudioCacheEntry]`

Returns: `list[StudioCacheEntry]`

### Method `StudioRuntimeCache.acquire_dir`

Add a user of the ``(agent_id, version)`` asset directory; returns the new count.

`acquire_dir(agent_id: UUID, version: int) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `UUID` |  |  |
| `version` | `int` |  |  |

Returns: `int`

### Method `StudioRuntimeCache.release_dir`

Drop one user; True when it was the last one (the directory may be removed). Unknown keys → False.

`release_dir(agent_id: UUID, version: int) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `UUID` |  |  |
| `version` | `int` |  |  |

Returns: `bool`
