# parrot.handlers.uploads

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/handlers/uploads.py)

Upload policy shared by HTTP handlers accepting untrusted filenames.

## Class `SafeUploadMixin`

Keep client filenames as metadata, never as temporary storage paths.

### Method `SafeUploadMixin.handle_upload`

Parse uploads using independently allocated temporary files.

`handle_upload(request: web.Request | None = None, form_key: str | None = None, ext: str = '.csv', preserve_filenames: bool = True) -> tuple[dict[str, list[dict[str, Any]]], dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request \| None` | `None` | Request to parse; defaults to the handler's request. |
| `form_key` | `str \| None` | `None` | Optional file field filter. |
| `ext` | `str` | `'.csv'` | Default suffix for a filename without an extension. |
| `preserve_filenames` | `bool` | `True` | Compatibility argument. Storage paths are always randomized; the original filename remains in ``file_name``. |

Returns: `tuple[dict[str, list[dict[str, Any]]], dict[str, Any]]` — Uploaded file metadata grouped by field, and textual form fields.
