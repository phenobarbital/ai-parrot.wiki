# parrot.manager.studio_runtime

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-server/src/parrot/manager/studio_runtime.py)

Studio agent runtime (spec §2.6/§2.7/§2.7a). Instances live only in StudioRuntimeCache.

## Alias `StudioAgentBuilder`

Re-exported from [`parrot.manager.studio_builder.StudioAgentBuilder`](API-Reference-parrot.manager.studio_builder).

## Class `StudioAgentRuntime`

Revalidating, single-flight lookup of Studio agents over ``StudioRuntimeCache`` (spec §2.6/§2.7a).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager` | `'BotManager'` |  |  |
| `repos` | `StudioRepositories` |  |  |
| `builder` | `StudioAgentBuilder` |  |  |
| `revalidate_ttl` | `float` | `0.0` |  |
| `session_ttl` | `float` | `3600.0` |  |
| `idle_ttl` | `float` | `3600.0` |  |
| `retire_grace` | `float` | `300.0` |  |
| `sweep_interval` | `float` | `60.0` |  |
| `max_sessions` | `int` | `1000` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `app` | `Any` |  |

### Method `StudioAgentRuntime.get`

§2.6 steps 1–4: ``get_version`` → retire on missing/disabled → reuse on same ``(agent_id, version)`` →
single-flight rebuild. A policy-refused build raises ``StudioToolingRefused`` (the agent is not served).

`get(key: StudioAgentKey) -> 'AbstractBot | None'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `StudioAgentKey` |  |  |

Returns: `'AbstractBot | None'`

### Method `StudioAgentRuntime.get_session`

The session instance (test chat): reused while ``(agent_id, version)`` is current, else built fresh.

`get_session(key: StudioAgentKey, session_id: str) -> 'AbstractBot | None'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `StudioAgentKey` |  |  |
| `session_id` | `str` |  |  |

Returns: `'AbstractBot | None'`

### Method `StudioAgentRuntime.use`

Same lookup, holding a lease for the block so the instance cannot be cleaned under the caller.

PBAC runs before any build (the FEAT-153 ordering). Raises ``StudioNotFound`` for a missing/disabled agent.

`use(key: StudioAgentKey, *, session_id: str | None = None, request: 'Optional[web.Request]' = None) -> 'AsyncIterator[AbstractBot]'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `StudioAgentKey` |  |  |
| `session_id` | `str \| None` | `None` |  |
| `request` | `'Optional[web.Request]'` | `None` |  |

Returns: `'AsyncIterator[AbstractBot]'`

### Method `StudioAgentRuntime.reload`

Forced rebuild from the current row; the previous instance is retired (cleaned after the grace).

`reload(key: StudioAgentKey) -> ReloadResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `StudioAgentKey` |  |  |

Returns: `ReloadResult`

### Method `StudioAgentRuntime.evict`

Retire the agent's entries (base and sessions). Never cleans immediately: leases may be held.

`evict(key: StudioAgentKey) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `StudioAgentKey` |  |  |

### Method `StudioAgentRuntime.evict_session`

Retire ONE session entry (test chat teardown); the base entry and other sessions are untouched.

Never cleans immediately (a lease may be held). Returns whether a live session entry was retired.

`evict_session(key: StudioAgentKey, session_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `StudioAgentKey` |  |  |
| `session_id` | `str` |  |  |

Returns: `bool`

### Method `StudioAgentRuntime.trim_sessions`

Make room for ``current``: retire the least recently used unleased sessions of ``key`` whose id
``same_owner`` accepts, until at most ``keep`` of them stay live counting ``current``. Other sessions are
untouched, so one caller never pushes out another's.

Never cleans immediately (a lease may be held). Returns how many were retired.

`trim_sessions(key: StudioAgentKey, *, same_owner: Callable[[str], bool], keep: int, current: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `StudioAgentKey` |  |  |
| `same_owner` | `Callable[[str], bool]` |  |  |
| `keep` | `int` |  |  |
| `current` | `str` |  |  |

Returns: `int`

### Method `StudioAgentRuntime.start`

Create the runtime root directory and the sweep task.

`start() -> None`

### Method `StudioAgentRuntime.sweep`

One pass: clean sessions past TTL, retire idle base entries, clean retired entries past the grace
with no lease. Returns the number of entries cleaned.

`sweep(now: float | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `now` | `float \| None` | `None` |  |

Returns: `int`

### Method `StudioAgentRuntime.shutdown`

Stop the sweep, clean EVERY entry not yet cleaned (leases ignored) and remove ONLY the directories this
runtime created; the shared root goes away only when it is empty.

`shutdown() -> None`

## Alias `StudioCacheEntry`

Re-exported from [`parrot.manager.studio_cache.StudioCacheEntry`](API-Reference-parrot.manager.studio_cache).

## Alias `StudioRuntimeCache`

Re-exported from [`parrot.manager.studio_cache.StudioRuntimeCache`](API-Reference-parrot.manager.studio_cache).

## Function `add_studio_runtime_hooks`

Append the runtime start/stop hooks once per app (guard ``_astudio_runtime_hooks_installed``).

`add_studio_runtime_hooks(app: 'web.Application') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `'web.Application'` |  |  |

## Function `install_studio_runtime`

``on_startup``: resolve storage FIRST (X8); when it is ``database`` build and start the runtime.

`install_studio_runtime(app: 'web.Application') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `'web.Application'` |  |  |

## Function `shutdown_studio_runtime`

``on_cleanup``: stop and clean the runtime when one was installed. Needs no database.

`shutdown_studio_runtime(app: 'web.Application') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `'web.Application'` |  |  |
