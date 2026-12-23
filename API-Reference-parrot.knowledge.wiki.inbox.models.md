# parrot.knowledge.wiki.inbox.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/inbox/models.py)

Validated classification, link and run-report contracts.

## Class `ArchiveResult`

Result of moving an original and optionally staging its deletion.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `Path` |  |  |
| `destination` | `Path` |  |  |
| `rejected` | `bool` |  |  |
| `staged_git` | `bool` |  |  |

## Class `InboxClassification`

Structured classification response from the model.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  |  |
| `title` | `str` |  |  |
| `summary` | `str` |  |  |
| `tags` | `list[str]` |  |  |
| `entities` | `list[str]` |  |  |
| `event_date` | `str \| None` | `None` |  |

## Class `InboxDocResult`

Outcome of processing one original.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `source_uri` | `str` |  |  |
| `status` | `Literal['admitted', 'archived_category', 'rejected', 'skipped', 'failed', 'dry_run']` |  |  |
| `decision` | `str \| None` | `None` |  |
| `composite` | `float \| None` | `None` |  |
| `decision_source` | `str \| None` | `None` |  |
| `kind` | `str \| None` | `None` |  |
| `category` | `str \| None` | `None` |  |
| `tags` | `list[str]` |  |  |
| `links` | `list[VerifiedLink]` |  |  |
| `doc_page_id` | `str \| None` | `None` |  |
| `markdown_path` | `str \| None` | `None` |  |
| `archived_to` | `str \| None` | `None` |  |
| `adr_candidate_id` | `str \| None` | `None` |  |
| `adr_candidate_reused` | `bool` | `False` |  |
| `fireflies_match` | `str \| None` | `None` |  |
| `verified` | `bool` | `False` |  |
| `error` | `str \| None` | `None` |  |

## Class `InboxRunReport`

Deterministic command result with per-document outcomes.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `inbox_dir` | `str` |  |  |
| `charter_version` | `str` |  |  |
| `charter_fingerprint` | `str` |  |  |
| `models` | `dict[str, str]` |  |  |
| `dry_run` | `bool` |  |  |
| `counts` | `dict[str, int]` |  |  |
| `documents` | `list[InboxDocResult]` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `failed` | `bool` | Whether any document failed. |

## Class `LinkCandidate`

Verified candidate with its retrieval origin.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `page_id` | `str` |  |  |
| `title` | `str` |  |  |
| `category` | `str` |  |  |
| `summary` | `str` |  |  |
| `origin` | `Literal['search', 'tag_fts', 'verbatim']` |  |  |

## Class `LinkChoice`

One relation proposed by the model.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `page_id` | `str` |  |  |
| `rel` | `Literal['references', 'relates_to', 'mentions', 'follows_up', 'supersedes']` |  |  |
| `why` | `str` |  |  |

## Class `LinkSelection`

Structured model selection from the candidate set.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `links` | `list[LinkChoice]` |  |  |

## Attribute `RELATIONS`

## Class `ResolvedClassification`

Taxonomy-validated classification used by writers.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  |  |
| `category` | `str` |  |  |
| `title` | `str` |  |  |
| `summary` | `str` |  |  |
| `tags` | `list[str]` |  |  |
| `entities` | `list[str]` |  |  |
| `event_date` | `str \| None` |  |  |
| `classification_source` | `Literal['model', 'fallback']` |  |  |

## Class `VerifiedLink`

A store-verified outgoing relation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `page_id` | `str` |  |  |
| `rel` | `str` |  |  |
| `why` | `str` |  |  |
| `title` | `str` |  |  |
