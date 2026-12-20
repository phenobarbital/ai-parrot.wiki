# parrot.memory.dream.toolkit

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/memory/dream/toolkit.py)

BrainAdminToolkit — administrator-only inspection of an agent's brain (FEAT-889 M6).

Never registered on the agent's own ToolManager. The agent HTTP handler mounts it on the
session-scoped ToolManager only when PBAC allows the user (``tool:brain_admin_*`` is denied to
everyone outside ``superuser`` by ``policies/tools.yaml``).

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](API-Reference-parrot.tools.toolkit).

## Class `BrainAdminToolkit`

Administrator-only inspection of an agent's brain.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `BrainService` |  |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `read_tools` | `frozenset[str]` |  |

### Method `BrainAdminToolkit.search`

Search the brain of a tenant. Defaults to the tenant of the request.

`search(query: str, tenant_id: str | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `tenant_id` | `str \| None` | `None` |  |

Returns: `str`

### Method `BrainAdminToolkit.list_pages`

List the pages of a tenant's brain.

`list_pages(tenant_id: str | None = None, category: str | None = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str \| None` | `None` |  |
| `category` | `str \| None` | `None` |  |

Returns: `list[dict[str, Any]]`

### Method `BrainAdminToolkit.read_page`

Read one brain page in full.

`read_page(page_id: str, tenant_id: str | None = None) -> dict[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `page_id` | `str` |  |  |
| `tenant_id` | `str \| None` | `None` |  |

Returns: `dict[str, Any] | None`

### Method `BrainAdminToolkit.cycle_status`

Lease holder flag, each tenant's cycle state and its count of forgotten pages still to delete.

A forgotten page is never readable, but a count that stays above zero means its deletion keeps
failing or no process runs the scheduler. ``None`` means the count could not be read.

`cycle_status() -> dict[str, Any]`

Returns: `dict[str, Any]`

### Method `BrainAdminToolkit.run_cycle`

Trigger a dream cycle now and return its reports.

`run_cycle(tenant_id: str | None = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str \| None` | `None` |  |

Returns: `list[dict[str, Any]]`

## Alias `BrainService`

Re-exported from [`parrot.memory.dream.service.BrainService`](API-Reference-parrot.memory.dream.service).

## Alias `brain_admin_grant`

Re-exported from [`parrot.memory.dream.models.brain_admin_grant`](API-Reference-parrot.memory.dream.models).

## Alias `current_tenant`

Re-exported from [`parrot.observability.context.current_tenant`](API-Reference-parrot.observability.context).

## Alias `requires_permission`

Re-exported from [`parrot.tools.decorators.requires_permission`](API-Reference-parrot.tools.decorators).
