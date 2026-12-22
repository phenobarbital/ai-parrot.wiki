# parrot.knowledge.wiki.standup.grouping

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/standup/grouping.py)

Deterministic project lookup, sections and activity ordering.

## Alias `BriefItem`

Re-exported from [`parrot.knowledge.wiki.standup.models.BriefItem`](API-Reference-parrot.knowledge.wiki.standup.models).

## Alias `BriefSection`

Re-exported from [`parrot.knowledge.wiki.standup.models.BriefSection`](API-Reference-parrot.knowledge.wiki.standup.models).

## Alias `CollectContext`

Re-exported from [`parrot.knowledge.wiki.standup.collectors.CollectContext`](API-Reference-parrot.knowledge.wiki.standup.collectors).

## Attribute `INTERNAL`

## Alias `ProjectSlice`

Re-exported from [`parrot.knowledge.wiki.standup.models.ProjectSlice`](API-Reference-parrot.knowledge.wiki.standup.models).

## Attribute `SECTION_ORDER`

## Function `group_items`

Return activity-sorted projects and Internal sections with stable item order.

`group_items(items: list[BriefItem], ctx: CollectContext) -> tuple[list[ProjectSlice], list[BriefSection]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `items` | `list[BriefItem]` |  |  |
| `ctx` | `CollectContext` |  |  |

Returns: `tuple[list[ProjectSlice], list[BriefSection]]`

## Attribute `logger`

## Function `resolve_project`

Resolve a project label using the precedence fixed by M5.

Precedence: project page id, project page title slug, configured
``project_map``, raw Jira project key, SDD feature slug, then ``Internal``.

`resolve_project(item: BriefItem, ctx: CollectContext) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `item` | `BriefItem` |  |  |
| `ctx` | `CollectContext` |  |  |

Returns: `str`
