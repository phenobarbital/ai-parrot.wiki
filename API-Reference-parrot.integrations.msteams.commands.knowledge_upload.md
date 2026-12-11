# parrot.integrations.msteams.commands.knowledge_upload

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/msteams/commands/knowledge_upload.py)

MS Teams commands for chat-driven knowledge upload (FEAT-647).

## Attribute `COMMANDS`

Type: `dict[str, UploadTargetKind]`

## Attribute `FILE_DOWNLOAD_INFO`

## Alias `KnowledgeUploadService`

Re-exported from [`parrot.integrations.knowledge_upload.service.KnowledgeUploadService`](API-Reference-parrot.integrations.knowledge_upload.service).

## Alias `MSTeamsCommandRouter`

Re-exported from [`parrot.integrations.msteams.commands.MSTeamsCommandRouter`](API-Reference-parrot.integrations.msteams.commands).

## Class `TeamsKnowledgeUpload`

Holds the lazily-built service and the two command handlers.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wrapper` | `Any` |  |  |
| `service` | `Optional[KnowledgeUploadService]` | `None` |  |

### Method `TeamsKnowledgeUpload.pick_attachment`

Return a Teams file attachment, preferring file download metadata.

`pick_attachment(activity: Activity) -> Optional[Attachment]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `activity` | `Activity` |  |  |

Returns: `Optional[Attachment]`

### Method `TeamsKnowledgeUpload.download`

Stream the file into memory within the configured size limit.

`download(turn_context: TurnContext, attachment: Attachment, max_bytes: int) -> Optional[bytes]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `TurnContext` |  |  |
| `attachment` | `Attachment` |  |  |
| `max_bytes` | `int` |  |  |

Returns: `Optional[bytes]`

### Method `TeamsKnowledgeUpload.resolve_email`

Return the member email or UPN, denying unverified identities.

`resolve_email(turn_context: TurnContext) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `TurnContext` |  |  |

Returns: `Optional[str]`

### Method `TeamsKnowledgeUpload.handle`

Validate, pre-authorize, download, submit, and arrange a proactive completion notice.

`handle(turn_context: TurnContext, target: UploadTargetKind) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `TurnContext` |  |  |
| `target` | `UploadTargetKind` |  |  |

## Alias `UploadOutcome`

Re-exported from [`parrot.integrations.knowledge_upload.models.UploadOutcome`](API-Reference-parrot.integrations.knowledge_upload.models).

## Alias `UploadRequest`

Re-exported from [`parrot.integrations.knowledge_upload.models.UploadRequest`](API-Reference-parrot.integrations.knowledge_upload.models).

## Alias `UploadTargetKind`

Re-exported from [`parrot.integrations.knowledge_upload.models.UploadTargetKind`](API-Reference-parrot.integrations.knowledge_upload.models).

## Alias `UploaderIdentity`

Re-exported from [`parrot.integrations.knowledge_upload.models.UploaderIdentity`](API-Reference-parrot.integrations.knowledge_upload.models).

## Function `register_knowledge_upload_commands`

Register configured upload commands and return their shared holder.

`register_knowledge_upload_commands(router: 'MSTeamsCommandRouter', wrapper: Any, service: Optional[KnowledgeUploadService] = None) -> TeamsKnowledgeUpload`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `router` | `'MSTeamsCommandRouter'` |  |  |
| `wrapper` | `Any` |  |  |
| `service` | `Optional[KnowledgeUploadService]` | `None` |  |

Returns: `TeamsKnowledgeUpload`
