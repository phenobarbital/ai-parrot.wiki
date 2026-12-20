# parrot_formdesigner.audio.recordings

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/parrot-formdesigner/src/parrot_formdesigner/audio/recordings.py)

Blob persistence for spoken-answer recordings (FEAT-649, Module 6).

## Alias `AbstractBlobStorage`

Re-exported from [`parrot_formdesigner.services.blob_storage.AbstractBlobStorage`](API-Reference-parrot_formdesigner.services.blob_storage).

## Alias `BlobMetadata`

Re-exported from [`parrot_formdesigner.services.blob_storage.BlobMetadata`](API-Reference-parrot_formdesigner.services.blob_storage).

## Alias `FormField`

Re-exported from [`parrot_formdesigner.core.schema.FormField`](API-Reference-parrot_formdesigner.core.schema).

## Alias `FormSchema`

Re-exported from [`parrot_formdesigner.core.schema.FormSchema`](API-Reference-parrot_formdesigner.core.schema).

## Function `delete_recording`

Delete a stored recording; idempotent, never raises for a missing blob.

`delete_recording(storage: AbstractBlobStorage, blob_ref: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `storage` | `AbstractBlobStorage` |  |  |
| `blob_ref` | `str` |  |  |

## Attribute `logger`

## Function `recording_blob_id`

``f"voice-{session_id}-{field_uid}"`` — matches BlobMetadata.blob_id regex (services/blob_storage.py:93).

`recording_blob_id(session_id: str, field_uid: uuid.UUID) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `field_uid` | `uuid.UUID` |  |  |

Returns: `str`

## Function `store_recording`

storage.put(<one-chunk async stream>, metadata=BlobMetadata(...)) → blob_ref; same session+field overwrites.

`store_recording(storage: AbstractBlobStorage, *, audio: bytes, mime: str, form: FormSchema, field: FormField, session_id: str, submission_id: str, tenant: str | None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `storage` | `AbstractBlobStorage` |  |  |
| `audio` | `bytes` |  |  |
| `mime` | `str` |  |  |
| `form` | `FormSchema` |  |  |
| `field` | `FormField` |  |  |
| `session_id` | `str` |  |  |
| `submission_id` | `str` |  |  |
| `tenant` | `str \| None` |  |  |

Returns: `str`
