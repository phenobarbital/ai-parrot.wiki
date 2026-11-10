# parrot.handlers.studio.drafts._models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-server/src/parrot/handlers/studio/drafts/_models.py)

Request models of the draft pipeline.

## Class `ActivateDraftRequest`

``POST /astudio/drafts/{name}/activate`` payload.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `replace` | `bool` | `False` |  |
| `expected_version` | `int \| None` | `None` |  |
| `target_expected_version` | `int \| None` | `None` |  |

## Attribute `DRAFTS_SUBDIR`

## Class `SaveDraftRequest`

``POST /astudio/drafts`` payload.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `source` | `str \| None` | `None` |  |
| `bundle` | `StudioAgentBundle \| None` | `None` |  |
| `visibility` | `str` | `'private'` |  |
| `allowed_groups` | `list[str]` | `[]` |  |
| `expected_version` | `int \| None` | `None` |  |

## Alias `StudioAgentBundle`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAgentBundle`](API-Reference-parrot.handlers.studio.storage.models).
