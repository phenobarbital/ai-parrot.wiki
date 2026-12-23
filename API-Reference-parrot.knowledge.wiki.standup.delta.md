# parrot.knowledge.wiki.standup.delta

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/standup/delta.py)

Stable new/absent item IDs against the previous same-period brief.

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Alias `PeriodWindow`

Re-exported from [`parrot.knowledge.wiki.standup.models.PeriodWindow`](API-Reference-parrot.knowledge.wiki.standup.models).

## Function `diff`

Return sorted new and absent IDs using the persisted items JSON attribute.

`diff(current_ids: Sequence[str], previous_page: Mapping[str, Any] | None) -> tuple[list[str], list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `current_ids` | `Sequence[str]` |  | IDs selected for the current brief. |
| `previous_page` | `Mapping[str, Any] \| None` |  | Previous brief page stub, if one exists. |

Returns: `tuple[list[str], list[str]]` — A ``(new_ids, absent_ids)`` tuple. An absent prior page has no delta.

## Attribute `logger`

## Function `previous_brief`

Select the most recent strictly earlier brief of the same period.

`previous_brief(store: BaseWikiStore, window: PeriodWindow) -> dict[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  | Store that supplies attribute-filtered page stubs. |
| `window` | `PeriodWindow` |  | Current period and stable brief identity. |

Returns: `dict[str, Any] | None` — The latest earlier same-cadence brief stub, or ``None`` on a first run.
