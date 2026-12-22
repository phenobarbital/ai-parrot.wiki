# parrot.handlers.models.studio_drafts

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/handlers/models/studio_drafts.py)

``StudioDraft`` asyncdb model — lifecycle state/audit for generated
agent drafts (FEAT-467 TASK-2513).

Draft ``.py`` content lives on disk at ``AGENTS_DIR/_drafts/<name>.py``
(and, once activated, at ``AGENTS_DIR/<name>.py``); this table holds
ONLY the lifecycle state/audit trail (status, validation findings,
ownership) — never the source itself. Pattern:
``scheduler/models.py::ServiceSchedule``.

NOTE: deliberately NOT using ``from __future__ import annotations`` —
asyncdb's Model/datamodel Cython field processor introspects
``__annotations__`` directly (no ``typing.get_type_hints()``
resolution) and requires REAL type objects, not the postponed-
evaluation string literals the future import would produce; with it,
constructing ``StudioDraft(...)`` raises ``TypeError: Expected type,
got str`` inside ``datamodel.validation`` (confirmed empirically —
matches the working, future-import-free ``scheduler/models.py::
ServiceSchedule`` pattern).

BUGFIX (FEAT-467 TASK-2522): native PEP 604 ``X | None`` syntax is
``types.UnionType`` at class-definition time — NOT the same as
``typing.Optional[X]`` — and the same Cython field processor rejects it
too (``TypeError: Expected type, got types.UnionType``), independently
of the future-annotations issue above. This went undetected by
TASK-2513's own tests, which never constructed a real ``StudioDraft``
with ``base_class``/``activated_at`` set (hand-rolled fake only) — first
caught by TASK-2522's end-to-end integration test, the first caller to
construct this model for real. Use ``typing.Optional[X]`` for every
optional field on an asyncdb ``Model``, never ``X | None`` — and keep
the ``noqa: UP045`` guards below: ruff's autofix otherwise "modernizes"
``Optional[X]`` straight back into the broken ``X | None`` form.

## Class `StudioDraft`

Database model for Studio draft-agent lifecycle state (spec §2).

SQL Table Creation:
CREATE TABLE IF NOT EXISTS navigator.studio_drafts (
    draft_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name VARCHAR NOT NULL UNIQUE,
    file_path VARCHAR NOT NULL,
    status VARCHAR NOT NULL DEFAULT 'draft',
    validation_report JSONB DEFAULT '{}'::JSONB,
    base_class VARCHAR,
    owner_user_id VARCHAR NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    activated_at TIMESTAMP WITH TIME ZONE
);

CREATE INDEX idx_studio_drafts_status ON navigator.studio_drafts(status);
CREATE INDEX idx_studio_drafts_owner ON navigator.studio_drafts(owner_user_id);

``status`` values: ``draft`` | ``validated`` | ``failed`` | ``activated``
(spec §3 Module 5 — assigned by the drafts handler, never client-supplied).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `draft_id` | `uuid.UUID` |  |
| `name` | `str` |  |
| `file_path` | `str` |  |
| `status` | `str` |  |
| `validation_report` | `dict` |  |
| `base_class` | `Optional[str]` |  |
| `owner_user_id` | `str` |  |
| `created_at` | `datetime` |  |
| `updated_at` | `datetime` |  |
| `activated_at` | `Optional[datetime]` |  |

### Class `StudioDraft.Meta`
