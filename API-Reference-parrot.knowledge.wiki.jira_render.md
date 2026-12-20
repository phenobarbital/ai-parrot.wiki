# parrot.knowledge.wiki.jira_render

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/jira_render.py)

Deterministic `JiraIssue` -> markdown renderer (FEAT-454, M3).

Pure function library: no network, no filesystem, no LLM, no clock
(``fetched_at`` is always a parameter). Mirrors the determinism contract of
:func:`parrot.knowledge.wiki.documents.render_frontmatter` — fixed key
order, sorted collections, ``None``/``[]`` omitted — so identical input
renders byte-identical output (G2), which is what makes a daily cron free
and diffable.

The sync marker (:data:`SYNC_MARKER`) is the highest-consequence path in
this module: everything below it, once written by a human, must survive
every future re-sync byte-for-byte (G4). See :func:`split_at_marker`'s
docstring for the exact preservation contract before touching it.

Relations are emitted as ``[[KEY]]`` wikilinks and ``#tags`` — this is how
G7 (a navigable graph) is delivered without this feature writing a single
edge itself: ``wikitoolkit build``'s ``scan_vault`` turns a resolved
wikilink into a ``references`` edge and a ``#tag`` into a first-class tag
page (`vault_scan.py:16-21`).

## Alias `ConceptType`

Re-exported from [`parrot.knowledge.okf.ConceptType`](API-Reference-parrot.knowledge.okf).

## Attribute `EXTRACTOR_VERSION`

Type: `int`

## Class `IssueFrontmatter`

Deterministic frontmatter projection of a :class:`JiraIssue`.

Field declaration order IS the emitted YAML key order — mirrored into
:data:`_ISSUE_FRONTMATTER_FIELD_ORDER` rather than relying on
``model_fields`` (an implementation detail whose reordering would
silently churn every document).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `ConceptType` | `ConceptType.ISSUE` |  |
| `key` | `str` |  |  |
| `title` | `str` |  |  |
| `status` | `str` |  |  |
| `resolution` | `str \| None` | `None` |  |
| `category` | `str` |  |  |
| `project` | `str` |  |  |
| `priority` | `str \| None` | `None` |  |
| `assignee` | `str \| None` | `None` |  |
| `assignee_id` | `str \| None` | `None` |  |
| `reporter` | `str \| None` | `None` |  |
| `reporter_id` | `str \| None` | `None` |  |
| `created_at` | `str \| None` | `None` |  |
| `updated_at` | `str \| None` | `None` |  |
| `resolved_at` | `str \| None` | `None` |  |
| `labels` | `list[str]` | `[]` |  |
| `components` | `list[str]` | `[]` |  |
| `epic` | `str \| None` | `None` |  |
| `parent` | `str \| None` | `None` |  |
| `subtasks` | `list[str]` | `[]` |  |
| `blocks` | `list[str]` | `[]` |  |
| `blocked_by` | `list[str]` | `[]` |  |
| `relates` | `list[str]` | `[]` |  |
| `duplicates` | `list[str]` | `[]` |  |
| `repo_pages` | `list[str]` | `[]` |  |
| `url` | `str` |  |  |
| `sync` | `IssueSyncStamp` |  |  |

## Class `IssueSyncStamp`

Sync bookkeeping embedded in a ticket document's frontmatter.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `fetched_at` | `str` |  |  |
| `extractor_version` | `int` |  |  |
| `unreachable_since` | `str \| None` | `None` |  |

## Alias `JiraIssue`

Re-exported from [`parrot.interfaces.jira.JiraIssue`](API-Reference-parrot.interfaces.jira).

## Alias `JiraPerson`

Re-exported from [`parrot.interfaces.jira.JiraPerson`](API-Reference-parrot.interfaces.jira).

## Attribute `SYNC_MARKER`

Type: `str`

## Function `group_slug`

Sanitize a project/component/label (or account id) into a filename slug.

Lowercases, replaces runs of non-alphanumeric characters with a single
``-``, and strips leading/trailing ``-``. On collision with the empty
string (an all-non-alphanumeric input), falls back to a short hash so
the result is never empty.

`group_slug(name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Raw name to slugify. |

Returns: `str` — A non-empty, filename-safe slug.

## Function `html_to_markdown`

Convert Jira `renderedFields` HTML into deterministic markdown.

A ``None``/empty input degrades to ``""`` — never raises. This is the
only HTML entry point this feature uses; no ADF parser is written
because both Jira REST API versions can be asked for
``expand=renderedFields``, which is HTML on both.

Any email-shaped substring in the converted text is redacted (G9 —
see :data:`_EMAIL_RE`'s module-level comment for why this exists in
addition to the parse-boundary's structured-user-object guard).

`html_to_markdown(html: str | None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `html` | `str \| None` |  | Rendered HTML from Jira, or ``None``. |

Returns: `str` — Deterministic markdown, or ``""``.

## Function `issue_filename`

Return the stable filename for an issue document.

`issue_filename(key: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  | Issue key, e.g. ``"NAV-9372"``. |

Returns: `str` — ``"NAV-9372.md"``.

## Attribute `logger`

## Function `person_slug`

Return a stable, filename-safe slug for a person note.

Derived from ``account_id`` **alone** — never the display name — so a
display-name change (or a re-fetch that renames someone) never orphans
the page. Jira account ids may contain characters like ``:`` that are
not filename-safe, so this sanitizes them the same way
:func:`group_slug` does.

`person_slug(person: JiraPerson) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `person` | `JiraPerson` |  | The person to slug. |

Returns: `str` — A filename-safe, stable slug.

## Function `render_group_note`

Render a project/component/label roll-up satellite note.

`render_group_note(kind: Literal['project', 'component', 'label'], name: str, issue_keys: list[str], *, existing: str | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['project', 'component', 'label']` |  | Which roll-up this is. |
| `name` | `str` |  | The project key, component name, or label. |
| `issue_keys` | `list[str]` |  | Ticket keys carrying this project/component/label. |
| `existing` | `str \| None` | `None` | The note's current on-disk content, if any (see :func:`render_issue_document` for the preservation contract). |

Returns: `str` — The full note text.

## Function `render_issue_document`

Render a full ticket document: frontmatter + body + human tail.

Pure: no filesystem, no network, no LLM, no clock — ``fetched_at`` is
always supplied by the caller. Takes no client/model config; the
`--enrich` LLM path (out of scope for v1) can only ever be a caller-side
concern layered on top of this function's output.

`render_issue_document(issue: JiraIssue, *, fetched_at: datetime, existing: str | None = None, repo_pages: list[str] | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issue` | `JiraIssue` |  | The parsed issue to render. |
| `fetched_at` | `datetime` |  | Timestamp to stamp into ``sync.fetched_at``. |
| `existing` | `str \| None` | `None` | The document's current on-disk content, if any. When it carries :data:`SYNC_MARKER`, everything from the marker onward is preserved byte-for-byte. When it has no marker, its entire content is treated as human content and moved below a freshly appended marker — nothing is ever lost. |
| `repo_pages` | `list[str] \| None` | `None` | Qualified repo-plane page ids to record as a frontmatter list and a plain-text section (never a wikilink — cross-namespace edges do not exist). |

Returns: `str` — The full document text.

## Function `render_person_note`

Render a person satellite note (assignee/reporter roll-up).

No email anywhere — G9. The filename this note is stored under must be
:func:`person_slug`'s output, driven by ``account_id`` alone.

`render_person_note(person: JiraPerson, issue_keys: list[str], *, existing: str | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `person` | `JiraPerson` |  | The person to render. |
| `issue_keys` | `list[str]` |  | Ticket keys this person is assignee/reporter on. |
| `existing` | `str \| None` | `None` | The note's current on-disk content, if any (see :func:`render_issue_document` for the preservation contract). |

Returns: `str` — The full note text.

## Function `split_at_marker`

Split a document at the first line-anchored :data:`SYNC_MARKER`.

Contract (G4 — the highest-consequence path in this feature):

- The **first** occurrence of ``SYNC_MARKER`` at the start of a line
  splits the document. Everything from that line onward (marker
  included) is the human tail, returned byte-for-byte — trailing
  whitespace and all.
- No marker at all: returns ``(text, "")``. The caller is responsible
  for treating the *whole* existing text as human content when
  appending a marker for the first time (see :func:`render_issue_document`).
- A **duplicated** marker: only the first splits. Any later marker is
  inert text inside the human tail — never "cleaned up".
- A marker **inside a fenced code block**: this is a deliberate, known
  false positive. Splitting on the first line-anchored occurrence is
  the one behaviour that can never *lose* content — the code fence
  simply ends up (preserved verbatim) in the human tail. Fence-aware
  parsing would trade this harmless mis-split for a real
  content-loss risk, so v1 does not attempt it.

`split_at_marker(text: str) -> tuple[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The full existing document text. |

Returns: `tuple[str, str]` — A ``(generated, human_tail)`` tuple. ``human_tail`` is ``""`` when no marker is present.
