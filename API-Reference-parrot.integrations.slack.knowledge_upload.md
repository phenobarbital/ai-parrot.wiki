# parrot.integrations.slack.knowledge_upload

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-integrations/src/parrot/integrations/slack/knowledge_upload.py)

Slack adapter for chat-driven knowledge upload (FEAT-647, spec §3 Module 10).

## Attribute `COMMANDS`

Type: `Dict[str, UploadTargetKind]`

## Alias `KnowledgeUploadService`

Re-exported from [`parrot.integrations.knowledge_upload.service.KnowledgeUploadService`](API-Reference-parrot.integrations.knowledge_upload.service).

## Alias `SlackAgentWrapper`

Re-exported from [`parrot.integrations.slack.wrapper.SlackAgentWrapper`](API-Reference-parrot.integrations.slack.wrapper).

## Class `SlackKnowledgeUpload`

Register Slack commands and intercept file messages for knowledge upload.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wrapper` | `'SlackAgentWrapper'` |  |  |
| `service` | `KnowledgeUploadService` |  |  |

### Method `SlackKnowledgeUpload.register`

Register available slash commands and the file-message interceptor.

`register() -> None`

### Method `SlackKnowledgeUpload.on_command`

Arm a one-shot pending window for the command's channel and user.

`on_command(target: UploadTargetKind, payload: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `UploadTargetKind` |  |  |
| `payload` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

### Method `SlackKnowledgeUpload.intercept`

Consume a command-addressed file or a file from a live pending window.

`intercept(event: Dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `Dict[str, Any]` |  |  |

Returns: `bool`

## Attribute `USAGE`

## Alias `UploadOutcome`

Re-exported from [`parrot.integrations.knowledge_upload.models.UploadOutcome`](API-Reference-parrot.integrations.knowledge_upload.models).

## Alias `UploadRequest`

Re-exported from [`parrot.integrations.knowledge_upload.models.UploadRequest`](API-Reference-parrot.integrations.knowledge_upload.models).

## Alias `UploadStatus`

Re-exported from [`parrot.integrations.knowledge_upload.models.UploadStatus`](API-Reference-parrot.integrations.knowledge_upload.models).

## Alias `UploadTargetKind`

Re-exported from [`parrot.integrations.knowledge_upload.models.UploadTargetKind`](API-Reference-parrot.integrations.knowledge_upload.models).

## Alias `UploaderIdentity`

Re-exported from [`parrot.integrations.knowledge_upload.models.UploaderIdentity`](API-Reference-parrot.integrations.knowledge_upload.models).
