# parrot.integrations.knowledge_upload.targets.wiki

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-integrations/src/parrot/integrations/knowledge_upload/targets/wiki.py)

LLM-wiki ingest target (``/ingest_wiki``) — FEAT-402 triage, admit-only.

## Alias `IngestTarget`

Re-exported from [`parrot.integrations.knowledge_upload.targets.base.IngestTarget`](API-Reference-parrot.integrations.knowledge_upload.targets.base).

## Alias `UploadOutcome`

Re-exported from [`parrot.integrations.knowledge_upload.models.UploadOutcome`](API-Reference-parrot.integrations.knowledge_upload.models).

## Alias `UploadRequest`

Re-exported from [`parrot.integrations.knowledge_upload.models.UploadRequest`](API-Reference-parrot.integrations.knowledge_upload.models).

## Alias `UploadStatus`

Re-exported from [`parrot.integrations.knowledge_upload.models.UploadStatus`](API-Reference-parrot.integrations.knowledge_upload.models).

## Alias `UploadTargetKind`

Re-exported from [`parrot.integrations.knowledge_upload.models.UploadTargetKind`](API-Reference-parrot.integrations.knowledge_upload.models).

## Class `WikiTarget`

Triage with the wiki's charter, ingest only ``admit`` documents.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `WikiTargetConfig` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `lock_key` | `Path` | Return the resolved wiki root used for job serialization. |
| `staging_dir` | `Path` | Return the upload staging directory excluded from vault scans. |

### Method `WikiTarget.available`

Return whether the charter and supervised runtime are available.

`available() -> tuple[bool, str]`

Returns: `tuple[bool, str]`

### Method `WikiTarget.ingest`

Acquire, triage, admit, ingest, and checkpoint one staged document.

`ingest(staged_path: Path, request: UploadRequest, job_id: str) -> UploadOutcome`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `staged_path` | `Path` |  |  |
| `request` | `UploadRequest` |  |  |
| `job_id` | `str` |  |  |

Returns: `UploadOutcome`

## Alias `WikiTargetConfig`

Re-exported from [`parrot.integrations.knowledge_upload.models.WikiTargetConfig`](API-Reference-parrot.integrations.knowledge_upload.models).
