# parrot.handlers.studio.exports

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-server/src/parrot/handlers/studio/exports.py)

``GET {prefix}/exports/{export_tenant}/{agent}/{export_id}/{filename}`` — download of a Studio export (PA-12).

An export is readable only by a caller of the tenant that owns its partition (the first key segment). Anything else —
another tenant, an unknown or expired export, a crafted key (``..``, separators), no store configured — is ONE
``404``: the route never says 403, so it cannot be used to find out what another tenant stored.

## Alias `InvalidExportKey`

Re-exported from [`parrot.storage.exports.InvalidExportKey`](ref:parrot.storage.exports).

## Alias `StudioBaseView`

Re-exported from [`parrot.handlers.studio._base.StudioBaseView`](ref:parrot.handlers.studio._base).

## Alias `StudioError`

Re-exported from [`parrot.handlers.studio.models.StudioError`](ref:parrot.handlers.studio.models).

## Class `StudioExportDownloadHandler`

Authorises the caller's tenant against the export's partition, then serves the file as an attachment.

### Method `StudioExportDownloadHandler.get`

`get()`

## Alias `StudioTenantRequired`

Re-exported from [`parrot.handlers.studio.access.StudioTenantRequired`](ref:parrot.handlers.studio.access).

## Alias `parse_export_key`

Re-exported from [`parrot.storage.exports.parse_export_key`](ref:parrot.storage.exports).

## Alias `safe_filename`

Re-exported from [`parrot.storage.exports.safe_filename`](ref:parrot.storage.exports).
