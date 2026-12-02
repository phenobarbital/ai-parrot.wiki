# parrot.knowledge.wiki.standup.collectors.jira

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/wiki/standup/collectors/jira.py)

Collect jira items without making missing sources fatal.

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Alias `BriefItem`

Re-exported from [`parrot.knowledge.wiki.standup.models.BriefItem`](API-Reference-parrot.knowledge.wiki.standup.models).

## Alias `CollectContext`

Re-exported from [`parrot.knowledge.wiki.standup.collectors.CollectContext`](API-Reference-parrot.knowledge.wiki.standup.collectors).

## Alias `URGENT_STATUSES`

Re-exported from [`parrot.knowledge.wiki.entities.URGENT_STATUSES`](API-Reference-parrot.knowledge.wiki.entities).

## Alias `canonical_ticket_status`

Re-exported from [`parrot.knowledge.wiki.entities.canonical_ticket_status`](API-Reference-parrot.knowledge.wiki.entities).

## Function `collect`

Return normalized items and append source failures to ctx.diagnostics.

`collect(ctx: CollectContext) -> list[BriefItem]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `CollectContext` |  |  |

Returns: `list[BriefItem]`

## Alias `normalize_frontmatter`

Re-exported from [`parrot.knowledge.wiki.entities.normalize_frontmatter`](API-Reference-parrot.knowledge.wiki.entities).

## Alias `qualify_id`

Re-exported from [`parrot.knowledge.wiki.context.qualify_id`](API-Reference-parrot.knowledge.wiki.context).
