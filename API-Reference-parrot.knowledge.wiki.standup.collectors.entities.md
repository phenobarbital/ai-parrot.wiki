# parrot.knowledge.wiki.standup.collectors.entities

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/standup/collectors/entities.py)

Collect entity items without making missing sources fatal.

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Alias `BriefItem`

Re-exported from [`parrot.knowledge.wiki.standup.models.BriefItem`](API-Reference-parrot.knowledge.wiki.standup.models).

## Alias `CollectContext`

Re-exported from [`parrot.knowledge.wiki.standup.collectors.CollectContext`](API-Reference-parrot.knowledge.wiki.standup.collectors).

## Alias `DOC_SUFFIXES`

Re-exported from [`parrot.knowledge.wiki.file_suffixes.DOC_SUFFIXES`](API-Reference-parrot.knowledge.wiki.file_suffixes).

## Alias `FederatedWikiStore`

Re-exported from [`parrot.knowledge.wiki.federation.FederatedWikiStore`](API-Reference-parrot.knowledge.wiki.federation).

## Alias `OPEN_STATUSES`

Re-exported from [`parrot.knowledge.wiki.entities.OPEN_STATUSES`](API-Reference-parrot.knowledge.wiki.entities).

## Alias `URGENT_STATUSES`

Re-exported from [`parrot.knowledge.wiki.entities.URGENT_STATUSES`](API-Reference-parrot.knowledge.wiki.entities).

## Function `collect`

Return normalized items and append source failures to ctx.diagnostics.

`collect(ctx: CollectContext) -> list[BriefItem]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `CollectContext` |  |  |

Returns: `list[BriefItem]`

## Alias `normalize_frontmatter`

Re-exported from [`parrot.knowledge.wiki.entities.normalize_frontmatter`](API-Reference-parrot.knowledge.wiki.entities).

## Alias `parse_leading_yaml`

Re-exported from [`parrot.knowledge.wiki.entities.parse_leading_yaml`](API-Reference-parrot.knowledge.wiki.entities).

## Alias `qualify_id`

Re-exported from [`parrot.knowledge.wiki.context.qualify_id`](API-Reference-parrot.knowledge.wiki.context).
