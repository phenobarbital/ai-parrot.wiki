# parrot.knowledge.wiki.standup.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/wiki/standup/models.py)

Validated data passed between brief collection, rendering and persistence.

## Class `BriefDocument`

Complete brief with safe write receipts and source diagnostics.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `window` | `PeriodWindow` |  |  |
| `identity` | `StandupIdentity` |  |  |
| `team` | `bool` |  |  |
| `language` | `str` |  |  |
| `on_your_plate` | `list[str]` |  |  |
| `projects` | `list[ProjectSlice]` |  |  |
| `internal` | `list[BriefSection]` |  |  |
| `delta_new` | `list[BriefItem]` |  |  |
| `delta_closed` | `list[BriefItem]` |  |  |
| `previous_brief_id` | `str \| None` | `None` |  |
| `sources` | `list[str]` |  |  |
| `hygiene` | `HygieneReport` |  |  |
| `item_ids` | `list[str]` |  |  |
| `diagnostics` | `list[str]` |  |  |
| `written_page` | `bool` | `False` |  |
| `written_file` | `str \| None` | `None` |  |

## Class `BriefItem`

One qualified, attributable item from a native or attrs source.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `kind` | `EntityType` |  |  |
| `title` | `str` |  |  |
| `status` | `str \| None` | `None` |  |
| `status_raw` | `str \| None` | `None` |  |
| `project_hint` | `str \| None` | `None` |  |
| `date` | `CalendarDate \| None` | `None` |  |
| `due` | `CalendarDate \| None` | `None` |  |
| `owner` | `str \| None` | `None` |  |
| `urgent` | `bool` | `False` |  |
| `namespace` | `str \| None` | `None` |  |
| `url` | `str \| None` | `None` |  |
| `source` | `str` |  |  |
| `age_days` | `int \| None` | `None` |  |

## Class `BriefProjection`

Only bounded, whitelisted scalar facts sent to a model.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `period` | `Period` |  |  |
| `language` | `str` |  |  |
| `items` | `list[dict[str, str \| int \| bool \| None]]` |  |  |

### Method `BriefProjection.model_post_init`

Reject projection fields that could expose unbounded source content.

`model_post_init(__context: object) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `object` |  |  |

## Class `BriefSection`

A named ordered collection of brief items.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |
| `items` | `list[BriefItem]` |  |  |

## Alias `EntityType`

Re-exported from [`parrot.knowledge.wiki.entities.EntityType`](API-Reference-parrot.knowledge.wiki.entities).

## Class `HygieneReport`

Deterministic source health and optional synthesis outcome.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ledger_blockers` | `int` | `0` |  |
| `proposed_decisions_older_than` | `int` | `0` |  |
| `stale_tickets` | `int` | `0` |  |
| `unmapped_statuses` | `dict[str, int]` |  |  |
| `jira_watermark` | `str \| None` | `None` |  |
| `attrs_indexed` | `int \| None` | `None` |  |
| `last_lint` | `str \| None` | `None` |  |
| `llm` | `str` | `'skipped: no model'` |  |

## Attribute `Period`

## Class `PeriodWindow`

Inclusive period bounds plus meeting horizons and stable page identity.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `period` | `Period` |  |  |
| `anchor` | `CalendarDate` |  |  |
| `start` | `CalendarDate` |  |  |
| `end` | `CalendarDate` |  |  |
| `recent_start` | `CalendarDate` |  |  |
| `upcoming_end` | `CalendarDate` |  |  |
| `brief_id` | `str` |  |  |

## Class `ProjectSlice`

Project grouping with deterministic activity ordering.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `project` | `str` |  |  |
| `status` | `str \| None` | `None` |  |
| `sections` | `list[BriefSection]` |  |  |
| `activity` | `int` |  |  |

## Alias `StandupIdentity`

Re-exported from [`parrot.knowledge.wiki.standup.identity.StandupIdentity`](API-Reference-parrot.knowledge.wiki.standup.identity).
