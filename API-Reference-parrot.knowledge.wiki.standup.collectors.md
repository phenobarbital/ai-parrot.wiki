# parrot.knowledge.wiki.standup.collectors

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/standup/collectors/__init__.py)

Shared context only; concrete source collectors are imported at execution.

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Class `CollectContext`

Explicit shared read context and per-run diagnostic accumulators.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `store` | `BaseWikiStore` |  |  |
| `cfg` | `StandupConfig` |  |  |
| `window` | `PeriodWindow` |  |  |
| `identity` | `StandupIdentity` |  |  |
| `team` | `bool` | `False` |  |
| `diagnostics` | `list[str]` |  |  |
| `unmapped_statuses` | `dict[str, int]` |  |  |

## Alias `PeriodWindow`

Re-exported from [`parrot.knowledge.wiki.standup.models.PeriodWindow`](API-Reference-parrot.knowledge.wiki.standup.models).

## Alias `StandupConfig`

Re-exported from [`parrot.knowledge.wiki.project.StandupConfig`](API-Reference-parrot.knowledge.wiki.project).

## Alias `StandupIdentity`

Re-exported from [`parrot.knowledge.wiki.standup.identity.StandupIdentity`](API-Reference-parrot.knowledge.wiki.standup.identity).
