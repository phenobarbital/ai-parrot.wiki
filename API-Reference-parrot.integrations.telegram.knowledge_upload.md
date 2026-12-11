# parrot.integrations.telegram.knowledge_upload

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/telegram/knowledge_upload.py)

Telegram commands for chat-driven knowledge upload (FEAT-647).

## Attribute `COMMANDS`

Type: `dict[str, UploadTargetKind]`

## Alias `KnowledgeUploadService`

Re-exported from [`parrot.integrations.knowledge_upload.service.KnowledgeUploadService`](API-Reference-parrot.integrations.knowledge_upload.service).

## Attribute `TELEGRAM_MAX_DOWNLOAD_MB`

## Alias `TelegramAgentWrapper`

Re-exported from [`parrot.integrations.telegram.wrapper.TelegramAgentWrapper`](API-Reference-parrot.integrations.telegram.wrapper).

## Class `TelegramKnowledgeUpload`

Registers /ingest_book and /ingest_wiki on the wrapper's router.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wrapper` | `'TelegramAgentWrapper'` |  |  |
| `service` | `Optional[KnowledgeUploadService]` | `None` |  |

### Method `TelegramKnowledgeUpload.configured_commands`

Commands whose target block is present in the config.

`configured_commands() -> dict[str, UploadTargetKind]`

Returns: `dict[str, UploadTargetKind]`

### Method `TelegramKnowledgeUpload.register`

Register handlers (private chats) and return menu entries for _add_platform_commands.

`register(router: Router) -> list[tuple[str, str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `router` | `Router` |  |  |

Returns: `list[tuple[str, str]]`

### Method `TelegramKnowledgeUpload.handle`

Pre-authorize, download into memory and submit; never touches the default document path.

`handle(message: Message, target: UploadTargetKind, document: Any, args_text: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Message` |  |  |
| `target` | `UploadTargetKind` |  |  |
| `document` | `Any` |  |  |
| `args_text` | `str` |  |  |

### Method `TelegramKnowledgeUpload.shutdown`

Cancel running upload jobs (no-op when the service was never built).

`shutdown() -> None`

## Alias `UploadOutcome`

Re-exported from [`parrot.integrations.knowledge_upload.models.UploadOutcome`](API-Reference-parrot.integrations.knowledge_upload.models).

## Alias `UploadRequest`

Re-exported from [`parrot.integrations.knowledge_upload.models.UploadRequest`](API-Reference-parrot.integrations.knowledge_upload.models).

## Alias `UploadTargetKind`

Re-exported from [`parrot.integrations.knowledge_upload.models.UploadTargetKind`](API-Reference-parrot.integrations.knowledge_upload.models).

## Alias `UploaderIdentity`

Re-exported from [`parrot.integrations.knowledge_upload.models.UploaderIdentity`](API-Reference-parrot.integrations.knowledge_upload.models).

## Function `parse_ingest_args`

Parse ``--force``, ``--title``, repeatable ``--author`` / ``--topic``.

`parse_ingest_args(text: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Raw argument text after the command (shlex quoting supported). |

Returns: `dict[str, Any]` — Dict with ``force``, ``title``, ``authors`` and ``topics`` keys. Unknown tokens (and unparseable quoting) are ignored.
