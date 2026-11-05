# parrot.knowledge.wiki.standup.collectors.jira

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/standup/collectors/jira.py)

Collect jira items without making missing sources fatal.

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](ref:parrot.knowledge.wiki.store).

## Alias `BriefItem`

Re-exported from [`parrot.knowledge.wiki.standup.models.BriefItem`](ref:parrot.knowledge.wiki.standup.models).

## Alias `CollectContext`

Re-exported from [`parrot.knowledge.wiki.standup.collectors.CollectContext`](ref:parrot.knowledge.wiki.standup.collectors).

## Alias `URGENT_STATUSES`

Re-exported from [`parrot.knowledge.wiki.entities.URGENT_STATUSES`](ref:parrot.knowledge.wiki.entities).

## Alias `canonical_ticket_status`

Re-exported from [`parrot.knowledge.wiki.entities.canonical_ticket_status`](ref:parrot.knowledge.wiki.entities).

## Function `collect`

Return normalized items and append source failures to ctx.diagnostics.

`collect(ctx: CollectContext) -> list[BriefItem]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `CollectContext` |  |  |

Returns: `list[BriefItem]`

## Alias `normalize_frontmatter`

Re-exported from [`parrot.knowledge.wiki.entities.normalize_frontmatter`](ref:parrot.knowledge.wiki.entities).

## Alias `qualify_id`

Re-exported from [`parrot.knowledge.wiki.context.qualify_id`](ref:parrot.knowledge.wiki.context).
