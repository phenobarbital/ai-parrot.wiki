# parrot.handlers.dashboard_handler

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-server/src/parrot/handlers/dashboard_handler.py)

REST API Handler for Dashboard Persistence.

Provides CRUD endpoints for managing dashboards and dashboard tabs
using DocumentDB (MongoDB) as the persistence layer.

## Attribute `DASHBOARDS_COLLECTION`

## Class `DashboardHandler`

REST API Handler for Dashboard CRUD operations.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

### Method `DashboardHandler.get`

GET handler.

- ``/dashboards/{dashboard_id}`` → single dashboard with its tabs
- ``/dashboards?module_id=X`` → list dashboards filtered by module
- ``/dashboards`` → list all dashboards for current user

`get() -> web.Response`

Returns: `web.Response`

### Method `DashboardHandler.post`

Create a new dashboard.

Body: ``{"title": "...", "module_id": "...", "attributes": {...}}``

`post() -> web.Response`

Returns: `web.Response`

### Method `DashboardHandler.put`

Full update of an existing dashboard.

Body: full dashboard JSON (excluding dashboard_id which comes from URL).

`put() -> web.Response`

Returns: `web.Response`

### Method `DashboardHandler.patch`

Partially update fields on a dashboard.

Body: JSON with fields to merge (e.g. ``{"title": "New Title"}``).

`patch() -> web.Response`

Returns: `web.Response`

### Method `DashboardHandler.delete`

Delete a dashboard and all its tabs.

`delete() -> web.Response`

Returns: `web.Response`

## Class `DashboardTabHandler`

REST API Handler for Dashboard Tab CRUD operations.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

### Method `DashboardTabHandler.get`

GET handler.

- ``/dashboards/{dashboard_id}/tabs/{tab_id}`` → single tab
- ``/dashboards/{dashboard_id}/tabs`` → list all tabs for dashboard

`get() -> web.Response`

Returns: `web.Response`

### Method `DashboardTabHandler.post`

Create a new tab for a dashboard.

Body: ``{"title": "...", "layout_mode": "grid", "widgets": [...]}``

`post() -> web.Response`

Returns: `web.Response`

### Method `DashboardTabHandler.put`

Full update of an existing tab.

`put() -> web.Response`

Returns: `web.Response`

### Method `DashboardTabHandler.patch`

Partially update fields on a tab.

Body: JSON with fields to merge (e.g. ``{"title": "New Tab"}``).

`patch() -> web.Response`

Returns: `web.Response`

### Method `DashboardTabHandler.delete`

Delete a tab from a dashboard.

`delete() -> web.Response`

Returns: `web.Response`

## Alias `DocumentDb`

Re-exported from [`parrot.interfaces.documentdb.DocumentDb`](API-Reference-parrot.interfaces.documentdb).

## Attribute `TABS_COLLECTION`
