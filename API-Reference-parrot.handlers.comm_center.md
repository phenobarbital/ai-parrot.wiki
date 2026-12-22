# parrot.handlers.comm_center

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/handlers/comm_center.py)

CommCenterHandler — bulk notification sender, Jinja2 template CRUD, and
the placeholder catalog (spec §2, §3 Module 7).

An **instantiable** ``navigator.views.BaseHandler`` subclass registering
every CommCenter route via :meth:`setup`. The handler stays intentionally
thin: it owns auth, content-type dispatch, request/response models, and
HTTP error mapping. All rendering, validation, and publishing logic is
delegated to :mod:`parrot.services.comm_center` (Modules 4-6) — this
handler must never touch Jinja2, Redis, or pandas directly.

Templates CRUD (``list_templates``/``get_template``/``create_template``/
``update_template``/``delete_template``) is hand-written on this same
class per spec §8 — not a ``ModelView`` — backed by the
``NotificationTemplate`` model (TASK-2153).

``post_message`` (spec G13 / Module 8) is a thin arity-1 caller over the
same shared :func:`~parrot.services.comm_center.render.prepare` the bulk
endpoint uses, publishing synchronously via
:func:`~parrot.services.comm_center.dispatch.publish_one` — no background
task for a single ``xadd``.

## Class `CommCenterHandler`

Bulk notification sender + Jinja2 template CRUD + placeholder catalog.

Method-based handler (mirrors ``ScrapingInfoHandler`` — every endpoint
is a named ``async def (self, request) -> web.Response``, registered
individually via :meth:`setup`, not aiohttp's ``web.View`` dispatch).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

### Method `CommCenterHandler.post_sender`

``POST /api/v1/comm_center/sender`` — bulk notification send.

Accepts recipients via any of three transports (inline JSON,
``multipart/form-data``, base64), resolves the template, renders
and validates via :func:`prepare`, persists one tracking row per
recipient, and backgrounds the fan-out. Returns ``202`` before any
publishing has necessarily completed.

`post_sender(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

### Method `CommCenterHandler.get_batch`

``GET /api/v1/comm_center/sender/{batch_id}`` — batch progress.

Query params: ``details`` (bool, default ``false``), ``status``
(filter), ``limit`` (default 100, clamped to 1000), ``offset``.

`get_batch(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

### Method `CommCenterHandler.retry_batch`

``POST /api/v1/comm_center/sender/{batch_id}/retry``.

Query param: ``force`` (bool, default ``false``) — also
re-publishes rows stuck in ``publishing``.

Named ``retry_batch`` per spec §2 New Public Interfaces; the
module-level function of the same name from
:mod:`parrot.services.comm_center.dispatch` is imported aliased as
``dispatch_retry_batch`` purely for readability at the call site
below — Python resolves the unqualified name via module globals,
not the enclosing class, so there is no actual name collision.

`retry_batch(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

### Method `CommCenterHandler.get_batches`

``GET /api/v1/comm_center/sender`` — paginated batch list (FEAT-445 TASK-2319).

The tracking table (``navigator.notification_batch_recipients``) is
flat — one row per recipient, ``batch_id`` repeated — so batch-level
metadata (totals, timestamps, status breakdown) is derived by
aggregation, mirroring :func:`aggregate_batch_status`'s single-batch
query but grouped across every batch.

Query params: ``limit`` (default 25, clamped to 100), ``offset``
(default 0), ``status`` (batches with at least one row in this
status), ``provider`` (batches with at least one row for this
provider), ``created_after`` / ``created_before`` (batches with at
least one row whose ``created_at`` falls in this ISO-8601 range).
All four filters select whole *batches* via a
``batch_id IN (SELECT ...)`` predicate rather than filtering rows
directly, so a matching batch's own aggregate counts always
reflect every row in that batch — never just the rows that
happened to match the filter (code-review fix: the date filters
originally filtered rows before ``GROUP BY``, which could silently
truncate a batch's own counts if its rows did not share an
identical ``created_at``).

`get_batches(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

### Method `CommCenterHandler.get_placeholders`

``GET /api/v1/comm_center/placeholders`` — the cached catalog.

`get_placeholders(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

### Method `CommCenterHandler.post_message`

``POST /api/v1/comm_center/message`` — single-recipient send.

A thin arity-1 caller over the shared :func:`prepare` — it does
**not** re-implement template resolution, rendering, provider
resolution, or validation (spec §2 "Shared-core requirement").
Publishes synchronously via :func:`publish_one` (no background
task — a single ``xadd`` does not justify one) and persists
exactly one tracking row, so ``GET /sender/{batch_id}`` and
``POST /sender/{batch_id}/retry`` work identically for it.

Deliberate divergence from the bulk endpoint (spec §3 Module 8):
an invalid recipient or a publish failure returns an error status
directly (``400``/``502``) instead of a `202` with a `skipped`/
`publish_failed` row — with one recipient there is no "rest of the
batch" to protect, so failing loudly is correct.

`post_message(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

### Method `CommCenterHandler.list_templates`

``GET /api/v1/comm_center/templates``.

Optional filters: ``is_active`` (bool), ``tags`` (comma-separated,
any-overlap match), ``name`` (case-insensitive substring match).

`list_templates(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

### Method `CommCenterHandler.get_template`

``GET /api/v1/comm_center/templates/{template_id}`` — one row, or 404.

`get_template(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

### Method `CommCenterHandler.create_template`

``POST /api/v1/comm_center/templates`` — create; ``409`` on duplicate name.

`create_template(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

### Method `CommCenterHandler.update_template`

``PUT``/``PATCH /api/v1/comm_center/templates/{template_id}``.

``PUT`` is treated as a full update, ``PATCH`` as partial — both
are routed to this same method (spec §2 routes table). ``updated_at``
is never set here; the DB trigger (TASK-2153's DDL) owns it.

`update_template(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

### Method `CommCenterHandler.delete_template`

``DELETE /api/v1/comm_center/templates/{template_id}`` — or 404.

`delete_template(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

### Method `CommCenterHandler.setup`

Register every CommCenter route (spec §2). Repo convention, not inherited.

`setup(app: web.Application) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  |  |

## Alias `FileTooLargeError`

Re-exported from [`parrot.services.comm_center.ingest.FileTooLargeError`](API-Reference-parrot.services.comm_center.ingest).

## Alias `IngestionError`

Re-exported from [`parrot.services.comm_center.ingest.IngestionError`](API-Reference-parrot.services.comm_center.ingest).

## Alias `MAX_FILE_SIZE`

Re-exported from [`parrot.services.comm_center.ingest.MAX_FILE_SIZE`](API-Reference-parrot.services.comm_center.ingest).

## Alias `NotificationBatchRecipient`

Re-exported from [`parrot.handlers.models.NotificationBatchRecipient`](API-Reference-parrot.handlers.models).

## Alias `NotificationTemplate`

Re-exported from [`parrot.handlers.models.NotificationTemplate`](API-Reference-parrot.handlers.models).

## Alias `PARROT_SCHEMA`

Re-exported from [`parrot.conf.PARROT_SCHEMA`](API-Reference-parrot.conf).

## Alias `RecipientIn`

Re-exported from [`parrot.services.comm_center.models.RecipientIn`](API-Reference-parrot.services.comm_center.models).

## Alias `RenderError`

Re-exported from [`parrot.services.comm_center.render.RenderError`](API-Reference-parrot.services.comm_center.render).

## Alias `SafeUploadMixin`

Re-exported from [`parrot.handlers.uploads.SafeUploadMixin`](API-Reference-parrot.handlers.uploads).

## Alias `SenderRequest`

Re-exported from [`parrot.services.comm_center.models.SenderRequest`](API-Reference-parrot.services.comm_center.models).

## Alias `SenderResponse`

Re-exported from [`parrot.services.comm_center.models.SenderResponse`](API-Reference-parrot.services.comm_center.models).

## Alias `SingleMessageRequest`

Re-exported from [`parrot.services.comm_center.models.SingleMessageRequest`](API-Reference-parrot.services.comm_center.models).

## Alias `SingleMessageResponse`

Re-exported from [`parrot.services.comm_center.models.SingleMessageResponse`](API-Reference-parrot.services.comm_center.models).

## Class `TemplateNotFoundError`

Raised when ``template_id``/``template_name``/``template_file`` resolve to nothing.

A dedicated subclass rather than bare ``LookupError`` — Python's
built-in ``KeyError``/``IndexError`` are themselves ``LookupError``
subclasses, so mapping on bare ``LookupError`` in :meth:`CommCenterHandler._map_error`
would silently turn an unrelated ``KeyError`` bug into a misleading
``404`` instead of surfacing it.

## Alias `aggregate_batch_status`

Re-exported from [`parrot.services.comm_center.dispatch.aggregate_batch_status`](API-Reference-parrot.services.comm_center.dispatch).

## Alias `build_catalog`

Re-exported from [`parrot.handlers.comm_center_placeholders.build_catalog`](API-Reference-parrot.handlers.comm_center_placeholders).

## Alias `default_dsn`

Re-exported from [`parrot.conf.default_dsn`](API-Reference-parrot.conf).

## Alias `dispatch_retry_batch`

Re-exported from [`parrot.services.comm_center.dispatch.retry_batch`](API-Reference-parrot.services.comm_center.dispatch).

## Alias `ingest_recipients`

Re-exported from [`parrot.services.comm_center.ingest.ingest_recipients`](API-Reference-parrot.services.comm_center.ingest).

## Alias `launch_fan_out`

Re-exported from [`parrot.services.comm_center.dispatch.launch_fan_out`](API-Reference-parrot.services.comm_center.dispatch).

## Alias `prepare`

Re-exported from [`parrot.services.comm_center.render.prepare`](API-Reference-parrot.services.comm_center.render).

## Alias `publish_one`

Re-exported from [`parrot.services.comm_center.dispatch.publish_one`](API-Reference-parrot.services.comm_center.dispatch).
