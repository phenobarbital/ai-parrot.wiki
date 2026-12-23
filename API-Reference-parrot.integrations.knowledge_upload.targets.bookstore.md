# parrot.integrations.knowledge_upload.targets.bookstore

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-integrations/src/parrot/integrations/knowledge_upload/targets/bookstore.py)

Bookstore ingest target (``/ingest_book``).

## Class `BookstoreTarget`

Ingest uploads with ``Bookstore.add_book`` (same as ``bookstore add``).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `BookstoreTargetConfig` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `lock_key` | `Path` | Return the resolved library directory used for target locking. |
| `staging_dir` | `Path` | Return the stable private directory used to stage uploads. |

### Method `BookstoreTarget.available`

Initialize the Bookstore if a configured LLM adapter is available.

`available() -> tuple[bool, str]`

Returns: `tuple[bool, str]`

### Method `BookstoreTarget.ingest`

Ingest a staged document and return its user-facing Bookstore outcome.

`ingest(staged_path: Path, request: UploadRequest, job_id: str) -> UploadOutcome`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `staged_path` | `Path` |  |  |
| `request` | `UploadRequest` |  |  |
| `job_id` | `str` |  |  |

Returns: `UploadOutcome`

## Alias `BookstoreTargetConfig`

Re-exported from [`parrot.integrations.knowledge_upload.models.BookstoreTargetConfig`](API-Reference-parrot.integrations.knowledge_upload.models).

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
