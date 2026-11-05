# parrot.knowledge.wiki.standup.collectors.ledger

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/standup/collectors/ledger.py)

Collect ledger items without making missing sources fatal.

## Alias `BriefItem`

Re-exported from [`parrot.knowledge.wiki.standup.models.BriefItem`](API-Reference-parrot.knowledge.wiki.standup.models).

## Alias `CollectContext`

Re-exported from [`parrot.knowledge.wiki.standup.collectors.CollectContext`](API-Reference-parrot.knowledge.wiki.standup.collectors).

## Alias `LedgerService`

Re-exported from [`parrot.knowledge.wiki.ledger.service.LedgerService`](API-Reference-parrot.knowledge.wiki.ledger.service).

## Function `collect`

Return normalized items and append source failures to ctx.diagnostics.

`collect(ctx: CollectContext) -> list[BriefItem]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `CollectContext` |  |  |

Returns: `list[BriefItem]`

## Alias `find_shared_root`

Re-exported from [`parrot.knowledge.wiki.project.find_shared_root`](API-Reference-parrot.knowledge.wiki.project).
