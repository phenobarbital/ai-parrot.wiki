# parrot.knowledge.wiki.decisions.review

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/decisions/review.py)

Attributed, revision-checked review transforms (FEAT-578 Module 5).

Pure: takes a record plus a request and returns the next revision. The CAS
write belongs to ``DecisionRepository.save``.

The invariant this module exists to protect (Q3 / AC11): accepting an
inferred candidate changes ``review_status`` and NOTHING else about its
provenance. It stays ``origin='inferred'`` with
``source_status='unknown'`` forever.

## Alias `ADR_INVALID_ARGUMENT`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_INVALID_ARGUMENT`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `ADR_REVISION_CONFLICT`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_REVISION_CONFLICT`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `CandidateEdit`

Re-exported from [`parrot.knowledge.wiki.decisions.models.CandidateEdit`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionError`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionError`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionLink`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionLink`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionRecord`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionRecord`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Attribute `IMMUTABLE_FIELDS`

## Alias `ReviewEvent`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ReviewEvent`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `ReviewRequest`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ReviewRequest`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Function `apply_review`

Validate and apply one attributed review action.

`apply_review(record: DecisionRecord, request: ReviewRequest) -> DecisionRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `DecisionRecord` |  | The record as just read, at ``request.expected_revision``. |
| `request` | `ReviewRequest` |  | The maintainer's action. ``actor`` is mandatory — attribution is not optional (spec §2 ``ReviewEvent``). |

Returns: `DecisionRecord` — The next revision, with one appended :class:`ReviewEvent`. Existing history is never edited or dropped (AC6).

Raises:

- `DecisionError` — ``ADR_REVISION_CONFLICT`` when stale,
``ADR_INVALID_ARGUMENT`` for a malformed action payload or a
``link`` whose target is not a documented record.

## Function `check_revision`

Refuse a review built against a superseded revision.

`check_revision(record: DecisionRecord, expected_revision: int) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `DecisionRecord` |  |  |
| `expected_revision` | `int` |  |  |

Raises:

- `DecisionError` — ``ADR_REVISION_CONFLICT``. There is no automatic
re-read or retry — the reviewer must look at what changed
(spec §2 "no automatic review overwrite/retry").

## Attribute `logger`

## Function `render_export`

Render a record as Markdown for ``adr export``.

Writing or committing this output is explicitly outside the feature
(spec §2); the command prints to stdout. The origin/status labels are
part of the rendering, so an exported candidate is still unmistakably a
candidate.

`render_export(record: DecisionRecord) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `DecisionRecord` |  |  |

Returns: `str`

## Alias `render_markdown`

Re-exported from [`parrot.knowledge.wiki.decisions.codec.render_markdown`](API-Reference-parrot.knowledge.wiki.decisions.codec).

## Alias `review_fingerprint`

Re-exported from [`parrot.knowledge.wiki.decisions.codec.review_fingerprint`](API-Reference-parrot.knowledge.wiki.decisions.codec).

## Function `validate_link_target`

Ensure a ``link`` action names an existing DOCUMENTED record.

`validate_link_target(target: DecisionRecord | None, target_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `DecisionRecord \| None` |  |  |
| `target_id` | `str` |  |  |

Raises:

- `DecisionError` — ``ADR_INVALID_ARGUMENT`` when the target is missing
or is itself inferred — spec §2: "Linking requires an existing
documented ADR record."
