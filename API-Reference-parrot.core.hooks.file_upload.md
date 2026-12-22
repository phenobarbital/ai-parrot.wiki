# parrot.core.hooks.file_upload

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/core/hooks/file_upload.py)

File upload hook — HTTP POST/PUT endpoint for file ingestion.

## Class `FileUploadHook`

Exposes an HTTP POST/PUT endpoint that accepts file uploads.

Validates MIME types and file names, saves files to a temporary
directory, fires a HookEvent, then cleans up.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `FileUploadHookConfig` |  |  |
| `**kwargs` |  | `{}` |  |

### Method `FileUploadHook.start`

`start() -> None`

### Method `FileUploadHook.stop`

`stop() -> None`

### Method `FileUploadHook.setup_routes`

`setup_routes(app: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  |  |
