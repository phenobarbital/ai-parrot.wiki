# parrot.handlers.dashboard_store

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/handlers/dashboard_store.py)

Dashboard persistence (FEAT-878): DocumentDB and Redis dashboard stores.

## Alias `DASHBOARDS`

Re-exported from [`parrot.userstore.collections.DASHBOARDS`](API-Reference-parrot.userstore.collections).

## Attribute `DASHBOARDS_COLLECTION`

## Alias `DASHBOARD_TABS`

Re-exported from [`parrot.userstore.collections.DASHBOARD_TABS`](API-Reference-parrot.userstore.collections).

## Class `DashboardStore`

Persistence operations used by dashboard handlers without MongoDB ``_id`` values.

### Method `DashboardStore.ensure_indexes`

`ensure_indexes() -> None`

### Method `DashboardStore.get_dashboard`

`get_dashboard(dashboard_id: str) -> dict[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |

Returns: `dict[str, Any] | None`

### Method `DashboardStore.list_dashboards`

`list_dashboards(*, module_id: str | None = None, user_id: str | None = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `module_id` | `str \| None` | `None` |  |
| `user_id` | `str \| None` | `None` |  |

Returns: `list[dict[str, Any]]`

### Method `DashboardStore.create_dashboard`

`create_dashboard(doc: dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc` | `dict[str, Any]` |  |  |

Returns: `bool`

### Method `DashboardStore.dashboard_exists`

`dashboard_exists(dashboard_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |

Returns: `bool`

### Method `DashboardStore.update_dashboard`

`update_dashboard(dashboard_id: str, fields: dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |
| `fields` | `dict[str, Any]` |  |  |

Returns: `bool`

### Method `DashboardStore.delete_dashboard`

`delete_dashboard(dashboard_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |

Returns: `bool`

### Method `DashboardStore.get_tab`

`get_tab(dashboard_id: str, tab_id: str) -> dict[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |
| `tab_id` | `str` |  |  |

Returns: `dict[str, Any] | None`

### Method `DashboardStore.list_tabs`

`list_tabs(dashboard_id: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |

Returns: `list[dict[str, Any]]`

### Method `DashboardStore.create_tab`

`create_tab(doc: dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc` | `dict[str, Any]` |  |  |

Returns: `bool`

### Method `DashboardStore.tab_exists`

`tab_exists(dashboard_id: str, tab_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |
| `tab_id` | `str` |  |  |

Returns: `bool`

### Method `DashboardStore.update_tab`

`update_tab(dashboard_id: str, tab_id: str, fields: dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |
| `tab_id` | `str` |  |  |
| `fields` | `dict[str, Any]` |  |  |

Returns: `bool`

### Method `DashboardStore.delete_tab`

`delete_tab(dashboard_id: str, tab_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |
| `tab_id` | `str` |  |  |

Returns: `bool`

## Alias `DocumentDb`

Re-exported from [`parrot.interfaces.documentdb.DocumentDb`](API-Reference-parrot.interfaces.documentdb).

## Class `DocumentDbDashboardStore`

Today's dashboard handler DocumentDB queries, moved without changing their behavior.

### Method `DocumentDbDashboardStore.ensure_indexes`

Create the dashboard indexes used by the legacy handler.

`ensure_indexes() -> None`

### Method `DocumentDbDashboardStore.get_dashboard`

Return one dashboard without its DocumentDB internal identifier.

`get_dashboard(dashboard_id: str) -> dict[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |

Returns: `dict[str, Any] | None`

### Method `DocumentDbDashboardStore.list_dashboards`

List dashboards in reverse creation order, optionally filtered by module and user.

`list_dashboards(*, module_id: str | None = None, user_id: str | None = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `module_id` | `str \| None` | `None` |  |
| `user_id` | `str \| None` | `None` |  |

Returns: `list[dict[str, Any]]`

### Method `DocumentDbDashboardStore.create_dashboard`

Create a dashboard only when its identifier is absent.

`create_dashboard(doc: dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc` | `dict[str, Any]` |  |  |

Returns: `bool`

### Method `DocumentDbDashboardStore.dashboard_exists`

Return whether a dashboard exists.

`dashboard_exists(dashboard_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |

Returns: `bool`

### Method `DocumentDbDashboardStore.update_dashboard`

Update an existing dashboard without creating a missing one.

`update_dashboard(dashboard_id: str, fields: dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |
| `fields` | `dict[str, Any]` |  |  |

Returns: `bool`

### Method `DocumentDbDashboardStore.delete_dashboard`

Delete an existing dashboard after deleting all of its tabs.

`delete_dashboard(dashboard_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |

Returns: `bool`

### Method `DocumentDbDashboardStore.get_tab`

Return one tab without its DocumentDB internal identifier.

`get_tab(dashboard_id: str, tab_id: str) -> dict[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |
| `tab_id` | `str` |  |  |

Returns: `dict[str, Any] | None`

### Method `DocumentDbDashboardStore.list_tabs`

List a dashboard's tabs in ascending index order.

`list_tabs(dashboard_id: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |

Returns: `list[dict[str, Any]]`

### Method `DocumentDbDashboardStore.create_tab`

Create a tab only when its dashboard/tab key is absent.

`create_tab(doc: dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc` | `dict[str, Any]` |  |  |

Returns: `bool`

### Method `DocumentDbDashboardStore.tab_exists`

Return whether a tab exists for the requested dashboard.

`tab_exists(dashboard_id: str, tab_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |
| `tab_id` | `str` |  |  |

Returns: `bool`

### Method `DocumentDbDashboardStore.update_tab`

Update an existing tab without creating a missing one.

`update_tab(dashboard_id: str, tab_id: str, fields: dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |
| `tab_id` | `str` |  |  |
| `fields` | `dict[str, Any]` |  |  |

Returns: `bool`

### Method `DocumentDbDashboardStore.delete_tab`

Delete one tab when it exists.

`delete_tab(dashboard_id: str, tab_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |
| `tab_id` | `str` |  |  |

Returns: `bool`

## Class `RedisDashboardStore`

Dashboards and tabs stored in Redis key/index structures.

### Method `RedisDashboardStore.ensure_indexes`

Do nothing because Redis indexes are maintained by the key layout.

`ensure_indexes() -> None`

### Method `RedisDashboardStore.get_dashboard`

Return one dashboard by identifier.

`get_dashboard(dashboard_id: str) -> dict[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |

Returns: `dict[str, Any] | None`

### Method `RedisDashboardStore.list_dashboards`

List dashboards in reverse creation order, optionally filtered by module and user.

`list_dashboards(*, module_id: str | None = None, user_id: str | None = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `module_id` | `str \| None` | `None` |  |
| `user_id` | `str \| None` | `None` |  |

Returns: `list[dict[str, Any]]`

### Method `RedisDashboardStore.create_dashboard`

Create a dashboard only when its identifier is absent.

`create_dashboard(doc: dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc` | `dict[str, Any]` |  |  |

Returns: `bool`

### Method `RedisDashboardStore.dashboard_exists`

Return whether a dashboard exists.

`dashboard_exists(dashboard_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |

Returns: `bool`

### Method `RedisDashboardStore.update_dashboard`

Update an existing dashboard without creating a missing one.

`update_dashboard(dashboard_id: str, fields: dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |
| `fields` | `dict[str, Any]` |  |  |

Returns: `bool`

### Method `RedisDashboardStore.delete_dashboard`

Delete a dashboard and its tabs.

Tabs are swept before and after the dashboard document so a tab created concurrently with the
delete is not left orphaned.

`delete_dashboard(dashboard_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |

Returns: `bool`

### Method `RedisDashboardStore.get_tab`

Return one tab by its compound dashboard/tab key.

`get_tab(dashboard_id: str, tab_id: str) -> dict[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |
| `tab_id` | `str` |  |  |

Returns: `dict[str, Any] | None`

### Method `RedisDashboardStore.list_tabs`

List dashboard tabs with indexed tabs first and null indexes last.

`list_tabs(dashboard_id: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |

Returns: `list[dict[str, Any]]`

### Method `RedisDashboardStore.create_tab`

Create a tab only when its dashboard/tab key is absent.

`create_tab(doc: dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc` | `dict[str, Any]` |  |  |

Returns: `bool`

### Method `RedisDashboardStore.tab_exists`

Return whether a tab exists for the requested dashboard.

`tab_exists(dashboard_id: str, tab_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |
| `tab_id` | `str` |  |  |

Returns: `bool`

### Method `RedisDashboardStore.update_tab`

Update an existing tab without creating a missing one.

`update_tab(dashboard_id: str, tab_id: str, fields: dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |
| `tab_id` | `str` |  |  |
| `fields` | `dict[str, Any]` |  |  |

Returns: `bool`

### Method `RedisDashboardStore.delete_tab`

Delete one tab when it exists.

`delete_tab(dashboard_id: str, tab_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dashboard_id` | `str` |  |  |
| `tab_id` | `str` |  |  |

Returns: `bool`

## Alias `RedisDocumentStore`

Re-exported from [`parrot.userstore.RedisDocumentStore`](API-Reference-parrot.userstore).

## Attribute `TABS_COLLECTION`

## Function `get_dashboard_store`

Return the call-time configured dashboard persistence backend.

`get_dashboard_store() -> DashboardStore`

Returns: `DashboardStore`

## Attribute `logger`
