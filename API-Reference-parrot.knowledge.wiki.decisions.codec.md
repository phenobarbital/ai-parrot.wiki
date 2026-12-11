# parrot.knowledge.wiki.decisions.codec

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/wiki/decisions/codec.py)

Reversible ``DecisionRecord`` <-> wiki page mapping (FEAT-578 Module 1).

Body grammar (spec §2 "Identity, storage, and concurrency")::

    <!-- parrot-adr:v1 -->
    {"schema_version":1,...}          # one canonical JSON line

    # [DOCUMENTED / ACCEPTED] Use pgvector for the primary store
    ...readable markdown...

Only the first two lines are ever parsed. The Markdown tail is a rendering
for humans and for the generic wiki search surface — never a source of truth.

## Alias `ADR_CATEGORY`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_CATEGORY`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `ADR_INVALID_ID`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_INVALID_ID`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `ADR_RECORD_TOO_LARGE`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_RECORD_TOO_LARGE`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `ADR_SCHEMA_UNSUPPORTED`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_SCHEMA_UNSUPPORTED`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionError`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionError`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionRecord`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionRecord`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Attribute `ENVELOPE_MARKER`

## Attribute `ENVELOPE_MARKER_V2`

## Alias `MAX_RECORD_BYTES`

Re-exported from [`parrot.knowledge.wiki.decisions.models.MAX_RECORD_BYTES`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Function `candidate_decision_id`

Stable id of a generated candidate: ``adr:candidate:<sha1(...)>``.

The same scope and evidence snapshot therefore yield the same id, which
is what lets a rerun return the existing (possibly reviewed) candidate
instead of overwriting it (spec §2, AC6).

`candidate_decision_id(scope_id: str, evidence_fingerprint: str, prompt_version: int, decision_text: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope_id` | `str` |  |  |
| `evidence_fingerprint` | `str` |  |  |
| `prompt_version` | `int` |  |  |
| `decision_text` | `str` |  |  |

Returns: `str`

## Function `canonical_json`

Serialize a record to the one-line canonical JSON form.

`canonical_json(record: DecisionRecord) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `DecisionRecord` |  |  |

Returns: `str`

## Function `content_fingerprint`

Fingerprint of the record's evidence and semantic content.

Excludes ``content_fingerprint`` itself, ``revision`` and
``review_history`` so that a pure review action does not look like a
content change (spec §2).

`content_fingerprint(record: DecisionRecord) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `DecisionRecord` |  |  |

Returns: `str`

## Function `decision_from_page`

Decode a managed ADR page.

`decision_from_page(page: dict[str, Any]) -> DecisionRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `page` | `dict[str, Any]` |  | A row as returned by ``BaseWikiStore.get_page`` (store.py:565), i.e. a plain dict that must include a non-empty ``body``. |

Returns: `DecisionRecord`

Raises:

- `DecisionError` — ``ADR_SCHEMA_UNSUPPORTED`` for a wrong category, a
missing/unknown envelope marker, unparseable JSON, or a payload
that fails ``DecisionRecord`` validation.

## Function `decision_to_page`

Render the canonical envelope and mandatory readable labels.

`decision_to_page(record: DecisionRecord) -> WikiPageRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `DecisionRecord` |  |  |

Returns: `WikiPageRecord`

Raises:

- `DecisionError` — ``ADR_RECORD_TOO_LARGE`` when the serialized body
exceeds ``MAX_RECORD_BYTES``. History is never truncated to fit.

## Function `documented_decision_id`

Stable id of an imported ADR: ``adr:doc:<sha1(normalized path)>``.

`documented_decision_id(rel_path: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rel_path` | `str` |  |  |

Returns: `str`

## Alias `estimate_tokens`

Re-exported from [`parrot.knowledge.wiki.store.estimate_tokens`](API-Reference-parrot.knowledge.wiki.store).

## Function `normalize_rel_path`

POSIX-normalize a repository-relative path for identity hashing.

`normalize_rel_path(rel_path: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rel_path` | `str` |  |  |

Returns: `str`

## Function `render_markdown`

Readable rendering appended after the envelope (and used by `adr export`).

`render_markdown(record: DecisionRecord) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `DecisionRecord` |  |  |

Returns: `str`

## Function `review_fingerprint`

Narrow digest for ``ReviewEvent.before_sha1`` / ``after_sha1``.

Covers title, context, decision, consequences, observations, hypotheses
and ``review_status`` only — deliberately not the audit history, which
would make the hash self-referential (spec §2 ``ReviewEvent``).

`review_fingerprint(record: DecisionRecord) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `DecisionRecord` |  |  |

Returns: `str`

## Function `spec_decision_id`

Return the stable id of a spec decision entry.

`spec_decision_id(document_id: str, entry_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `document_id` | `str` |  |  |
| `entry_id` | `str` |  |  |

Returns: `str`

Raises:

- `DecisionError` — If either identifier is outside the allowed charset.

## Function `status_labels`

Render the mandatory ``[ORIGIN / STATUS]`` prefix.

Documented records show their source status; inferred records show their
review status, so a generic wiki search can never present a candidate as
an unlabeled decision (spec §2, AC3, AC9).

`status_labels(record: DecisionRecord) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `DecisionRecord` |  |  |

Returns: `str`
