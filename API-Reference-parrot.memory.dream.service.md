# parrot.memory.dream.service

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/memory/dream/service.py)

BrainService — the single object the memory integration layer builds (FEAT-889 M5).

Composes the per-tenant ``BrainRegistry``, the ``SchedulerLease`` and the ``DreamScheduler``. The
FEAT-892 ``AgentMemoryMixin`` constructs one per agent, calls ``start()`` / ``stop()``, and calls
``search(query, tenant_id)`` on the read path with the server-resolved tenant.

## Alias `BrainAdminToolkit`

Re-exported from [`parrot.memory.dream.toolkit.BrainAdminToolkit`](API-Reference-parrot.memory.dream.toolkit).

## Alias `BrainRegistry`

Re-exported from [`parrot.memory.dream.scope.BrainRegistry`](API-Reference-parrot.memory.dream.scope).

## Class `BrainService`

Tenant-scoped brain for one agent: search, dream cycles, derived-page forgetting.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  |  |
| `episodic_store` | `EpisodicMemoryStore` |  |  |
| `brain_root` | `Path \| None` | `None` |  |
| `llm_client` | `Any` | `None` |  |
| `interval_hours` | `float` | `24.0` |  |
| `config` | `DreamConfig \| None` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `registry` | `BrainRegistry` | Return the per-tenant store registry for read-only administrative use. |
| `scheduler` | `DreamScheduler` | Return the lease-guarded scheduler for read-only administrative use. |

### Method `BrainService.start`

Start the scheduler idempotently and warn once about a legacy brain.

`start() -> None`

### Method `BrainService.stop`

Stop the scheduler idempotently.

`stop() -> None`

### Method `BrainService.pending_forgotten_pages`

Return the pages derived from forgotten episodes that the drain has not removed yet.

Every read of the brain leaves these pages out, so a forget takes effect on the next read and
does not wait for the drain. A read must call this before it reads the pages: the drain clears
the pending mark only after the page is gone.

`pending_forgotten_pages(tenant_id: str) -> frozenset[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | The tenant scope to look in. |

Returns: `frozenset[str]` — The page ids still to be removed, without a limit.

Raises:

- `Exception` — Whatever the episodic store raises; a caller must not read the pages then.

### Method `BrainService.search`

Return packed pages for one scope, or an empty string on any read failure.

Pages derived from a forgotten episode are left out. If they cannot be listed, the search fails
closed and returns an empty string.

`search(query: str, tenant_id: str, max_tokens: int = 600) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `tenant_id` | `str` |  |  |
| `max_tokens` | `int` | `600` |  |

Returns: `str`

### Method `BrainService.list_pages`

List the pages of an existing scope, without the ones derived from a forgotten episode.

`list_pages(tenant_id: str, category: str | None = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | The tenant scope to read. An unknown one is not created. |
| `category` | `str \| None` | `None` | Optional category filter. |

Returns: `list[dict[str, Any]]` — Page stubs without bodies; empty when the scope does not exist.

Raises:

- `ValueError` — If the tenant id is invalid.

### Method `BrainService.read_page`

Read one page of an existing scope in full.

`read_page(tenant_id: str, page_id: str) -> dict[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | The tenant scope to read. An unknown one is not created. |
| `page_id` | `str` |  | The page to read. |

Returns: `dict[str, Any] | None` — The page, or ``None`` when it or its scope does not exist, or a forgotten episode produced it.

Raises:

- `ValueError` — If the tenant id is invalid.

### Method `BrainService.run_now`

Run a cycle now for one scope or all known scopes.

`run_now(tenant_id: str | None = None) -> list[DreamCycleReport]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str \| None` | `None` |  |

Returns: `list[DreamCycleReport]`

### Method `BrainService.forget_derived`

Delete finalized pages and every page an interrupted publication may have written.

Every page is attempted before a failure is reported, and repeating the call is safe.

`forget_derived(tenant_id: str, episodes: Sequence[EpisodicMemory]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | Tenant scope that owns the pages. |
| `episodes` | `Sequence[EpisodicMemory]` |  | Source episodes whose derived pages must go. |

Returns: `list[str]` — The page ids that no longer exist: deleted, or already absent.

Raises:

- `ValueError` — If the tenant id is invalid.
- `RuntimeError` — If any page could not be deleted; the message names the page ids left.

### Method `BrainService.drain_forgotten`

Delete the pages derived from episodes their users forgot (FEAT-889 R7). Never raises.

The user-memory forget only marks its source episodes ``forgotten``; this brain removes what they
were consolidated into. The scheduler calls it in the lease-holding process, under the cycle lock,
after every cycle and on every wake, so it never races a cycle that is writing a page from an
episode forgotten meanwhile. A page deleted or already absent is recorded on its episodes
(``forgotten_page_removed``); one whose deletion failed stays pending for the next drain. Each
tenant scope is drained on its own, so a scope whose store keeps failing never starves another.

`drain_forgotten(limit: int = 500) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `500` | Maximum number of forgotten episodes handled per tenant scope and drain. |

Returns: `list[str]` — The page ids removed (deleted, or found already absent).

### Method `BrainService.admin_toolkit`

The administrator toolkit for this brain (one cached instance). Never self-registered.

`admin_toolkit() -> 'BrainAdminToolkit'`

Returns: `'BrainAdminToolkit'`

## Alias `DreamConfig`

Re-exported from [`parrot.memory.dream.models.DreamConfig`](API-Reference-parrot.memory.dream.models).

## Alias `DreamCycleReport`

Re-exported from [`parrot.memory.dream.models.DreamCycleReport`](API-Reference-parrot.memory.dream.models).

## Alias `DreamCycleRunner`

Re-exported from [`parrot.memory.dream.runner.DreamCycleRunner`](API-Reference-parrot.memory.dream.runner).

## Alias `DreamScheduler`

Re-exported from [`parrot.memory.dream.scheduler.DreamScheduler`](API-Reference-parrot.memory.dream.scheduler).

## Alias `EpisodicMemory`

Re-exported from [`parrot.memory.episodic.models.EpisodicMemory`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodicMemoryStore`

Re-exported from [`parrot.memory.episodic.store.EpisodicMemoryStore`](API-Reference-parrot.memory.episodic.store).

## Alias `LOCK_FILENAME`

Re-exported from [`parrot.memory.dream.scope.LOCK_FILENAME`](API-Reference-parrot.memory.dream.scope).

## Alias `MemoryNamespace`

Re-exported from [`parrot.memory.episodic.models.MemoryNamespace`](API-Reference-parrot.memory.episodic.models).

## Alias `SchedulerLease`

Re-exported from [`parrot.memory.dream.lease.SchedulerLease`](API-Reference-parrot.memory.dream.lease).

## Alias `has_legacy_brain`

Re-exported from [`parrot.memory.dream.scope.has_legacy_brain`](API-Reference-parrot.memory.dream.scope).

## Alias `secure_path`

Re-exported from [`parrot.utils.paths.secure_path`](API-Reference-parrot.utils.paths).
