# parrot.integrations.knowledge_upload.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-integrations/src/parrot/integrations/knowledge_upload/models.py)

Data models for chat-driven knowledge uploads (FEAT-647).

## Class `BookstoreTargetConfig`

Bookstore target settings; ``library_dir`` may contain env vars.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `library_dir` | `str` |  |  |
| `llm` | `str` | `'google:gemini-3.5-flash-lite'` |  |

## Class `KnowledgeUploadConfig`

Per-bot ``knowledge_upload`` block (one global allow-list per bot).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` | `False` |  |
| `allowed_usernames` | `list[str]` | `[]` |  |
| `allowed_groups` | `list[str]` | `[]` |  |
| `max_size_mb` | `int` |  |  |
| `allowed_extensions` | `list[str]` | `['.pdf', '.docx', '.md', '.markdown']` |  |
| `max_concurrent_jobs` | `int` |  |  |
| `slack_pending_window_s` | `int` |  |  |
| `bookstore` | `BookstoreTargetConfig \| None` | `None` |  |
| `wiki` | `WikiTargetConfig \| None` | `None` |  |

## Class `UploadOutcome`

Result reported to the user (``message``) and to the audit log.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `job_id` | `str` |  |  |
| `status` | `UploadStatus` |  |  |
| `target` | `UploadTargetKind` |  |  |
| `filename` | `str` |  |  |
| `message` | `str` |  |  |
| `detail` | `dict[str, Any]` | `{}` |  |

## Class `UploadRequest`

One upload, bytes held in memory (<= max_size_mb).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `UploadTargetKind` |  |  |
| `identity` | `UploaderIdentity` |  |  |
| `filename` | `str` |  |  |
| `data` | `bytes` |  |  |
| `force` | `bool` | `False` |  |
| `title` | `str \| None` | `None` |  |
| `authors` | `list[str]` | `[]` |  |
| `topics` | `list[str]` | `[]` |  |

## Class `UploadStatus`

Outcome status of an upload request or job.

## Class `UploadTargetKind`

Where an uploaded document is ingested.

## Class `UploaderIdentity`

Who is uploading, as seen by the platform adapter.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `platform` | `Literal['telegram', 'msteams', 'slack']` |  |  |
| `platform_user_id` | `str` |  |  |
| `nav_user_id` | `str \| None` | `None` |  |
| `email` | `str \| None` | `None` |  |

## Class `WikiTargetConfig`

LLM-wiki target settings; ``wiki_root`` holds ``.parrot/wiki.json``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `wiki_root` | `str` |  |  |
| `charter_path` | `str \| None` | `None` |  |
| `llm` | `str` | `'google:gemini-3.5-flash-lite'` |  |
