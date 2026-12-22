# parrot.knowledge.wiki.standup.llm

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/standup/llm.py)

Bounded optional synthesis with deterministic fallback bullets.

## Alias `BriefItem`

Re-exported from [`parrot.knowledge.wiki.standup.models.BriefItem`](API-Reference-parrot.knowledge.wiki.standup.models).

## Alias `BriefProjection`

Re-exported from [`parrot.knowledge.wiki.standup.models.BriefProjection`](API-Reference-parrot.knowledge.wiki.standup.models).

## Attribute `MAX_BULLETS`

## Attribute `MAX_ITEMS`

## Alias `PageIndexLLMAdapter`

Re-exported from [`parrot.knowledge.pageindex.llm_adapter.PageIndexLLMAdapter`](API-Reference-parrot.knowledge.pageindex.llm_adapter).

## Alias `Period`

Re-exported from [`parrot.knowledge.wiki.standup.models.Period`](API-Reference-parrot.knowledge.wiki.standup.models).

## Function `fallback_bullets`

Return at most three deterministic ranked facts without a model.

`fallback_bullets(items: list[BriefItem], *, language: str) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `items` | `list[BriefItem]` |  |  |
| `language` | `str` |  |  |

Returns: `list[str]`

## Attribute `logger`

## Function `project_items`

Whitelist at most forty ranked items and truncate titles to 120 characters.

Only kind/title/status/project/age_days/urgent are exposed; bodies, URLs,
owners and identifiers never reach the model.

`project_items(items: list[BriefItem], *, period: Period, language: str) -> BriefProjection`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `items` | `list[BriefItem]` |  |  |
| `period` | `Period` |  |  |
| `language` | `str` |  |  |

Returns: `BriefProjection`

## Function `summarize`

Generate bounded factual bullets, returning None on failure or invalid output.

The outer timeout covers adapter retries. Exceptions are logged by type only so
credentials in provider errors cannot leak.

`summarize(projection: BriefProjection, *, language: str, adapter: PageIndexLLMAdapter, timeout_s: float = 20.0) -> list[str] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `projection` | `BriefProjection` |  |  |
| `language` | `str` |  |  |
| `adapter` | `PageIndexLLMAdapter` |  |  |
| `timeout_s` | `float` | `20.0` |  |

Returns: `list[str] | None`
