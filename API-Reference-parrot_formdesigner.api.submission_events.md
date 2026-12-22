# parrot_formdesigner.api.submission_events

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/parrot-formdesigner/src/parrot_formdesigner/api/submission_events.py)

Host post-submit hook for REST /data (FEAT-730).

## Attribute `SubmittedCallback`

## Class `SubmittedEvent`

Emitted after a successful REST /data store. Never on rejection or failure.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `submission_id` | `str` |  |  |
| `form_uid` | `uuid.UUID` |  |  |
| `form_id` | `str` |  |  |
| `form_version` | `str` |  |  |
| `tenant` | `str` |  |  |
| `is_public` | `bool` |  |  |
| `created_at` | `datetime` |  |  |
