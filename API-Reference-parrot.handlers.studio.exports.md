# parrot.handlers.studio.exports

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-server/src/parrot/handlers/studio/exports.py)

``GET {prefix}/exports/{export_tenant}/{agent}/{export_id}/{filename}`` — download of a Studio export (PA-12).

An export is readable only by a caller of the tenant that owns its partition (the first key segment). Anything else —
another tenant, an unknown or expired export, a crafted key (``..``, separators), no store configured — is ONE
``404``: the route never says 403, so it cannot be used to find out what another tenant stored.

## Alias `InvalidExportKey`

Re-exported from [`parrot.storage.exports.InvalidExportKey`](API-Reference-parrot.storage.exports).

## Alias `StudioBaseView`

Re-exported from [`parrot.handlers.studio._base.StudioBaseView`](API-Reference-parrot.handlers.studio._base).

## Alias `StudioError`

Re-exported from [`parrot.handlers.studio.models.StudioError`](API-Reference-parrot.handlers.studio.models).

## Class `StudioExportDownloadHandler`

Authorises the caller's tenant against the export's partition, then serves the file as an attachment.

### Method `StudioExportDownloadHandler.get`

`get()`

## Alias `StudioTenantRequired`

Re-exported from [`parrot.handlers.studio.access.StudioTenantRequired`](API-Reference-parrot.handlers.studio.access).

## Alias `parse_export_key`

Re-exported from [`parrot.storage.exports.parse_export_key`](API-Reference-parrot.storage.exports).

## Alias `safe_filename`

Re-exported from [`parrot.storage.exports.safe_filename`](API-Reference-parrot.storage.exports).
