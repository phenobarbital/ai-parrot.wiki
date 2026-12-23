# parrot.knowledge.wiki.standup.collectors.decisions

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/standup/collectors/decisions.py)

Collect decisions items without making missing sources fatal.

## Alias `BriefItem`

Re-exported from [`parrot.knowledge.wiki.standup.models.BriefItem`](API-Reference-parrot.knowledge.wiki.standup.models).

## Alias `CollectContext`

Re-exported from [`parrot.knowledge.wiki.standup.collectors.CollectContext`](API-Reference-parrot.knowledge.wiki.standup.collectors).

## Alias `DecisionRepository`

Re-exported from [`parrot.knowledge.wiki.decisions.repository.DecisionRepository`](API-Reference-parrot.knowledge.wiki.decisions.repository).

## Function `collect`

Return normalized items and append source failures to ctx.diagnostics.

`collect(ctx: CollectContext) -> list[BriefItem]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `CollectContext` |  |  |

Returns: `list[BriefItem]`
